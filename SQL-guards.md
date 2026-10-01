Every submission is parsed and inspected **before** it can enter the approval
queue. A request that violates a guard is rejected at submission with an
explicit message — it never reaches a DBA, let alone a database.

## The rules

### UPDATE / DELETE require a WHERE

```sql
DELETE FROM users;                    -- ✗ rejected
DELETE FROM users WHERE id = 42;      -- ✓ allowed (still needs approval)
```

This applies inside transactions too. There is no override — a full-table
write must be expressed explicitly (e.g. `WHERE 1 = 1`), so it can never happen
by accident.

### SELECT gets a LIMIT

- No `LIMIT`? The default (`1000`) is injected automatically, on its own line
  so a trailing line comment can never swallow it.
- `LIMIT` above the hard cap (`10000`)? It is clamped down.
- `LIMIT ALL` (PostgreSQL) counts as unlimited and is clamped.
- Offsets are preserved: `LIMIT 10, 20000` becomes `LIMIT 10, 10000`,
  `LIMIT 99999 OFFSET 4` becomes `LIMIT 10000 OFFSET 4`.
- `FETCH FIRST n ROWS ONLY` and T-SQL `TOP n` are clamped the same way.
- SQL Server targets get no injected `LIMIT` (it is not valid T-SQL). A `TOP n`
  is clamped to the hard cap, and a SELECT without one is bounded by the
  worker's row ceiling — the hard cap (`10000`), not the default — with the
  result marked as truncated.
- A `LIMIT` the guard cannot understand as a plain row count (arithmetic like
  `LIMIT 100*100000`, expressions, placeholders) is **rejected**, not left
  unclamped — a limit that can't be verified can't be enforced.
- Subquery LIMITs are left alone; only the outer query is guarded. Locking
  clauses are respected — the injected LIMIT lands *before* `FOR UPDATE`.

On top of this, the worker enforces an **absolute row ceiling** (the hard cap)
while streaming results, independent of the SQL — so even a query that dodges
the clause-level guard (dialect quirks, `SHOW`, `EXPLAIN`) can never return more
than the cap; the stored result is flagged as truncated.

Both numbers are configurable — see [Configuration](Configuration).
The prepared SQL (with the injected LIMIT) is shown to the developer before
submission and to the DBA at review; what you approve is exactly what runs.

### Multiple statements need an explicit transaction

```sql
UPDATE a SET x = 1 WHERE id = 1;
UPDATE b SET y = 2 WHERE id = 2;      -- ✗ rejected: two bare statements
```

```sql
BEGIN;
UPDATE a SET x = 1 WHERE id = 1;
UPDATE b SET y = 2 WHERE id = 2;
COMMIT;                               -- ✓ allowed, runs atomically
```

The worker wraps the statements in a real transaction: if any statement fails,
everything rolls back. `ROLLBACK` in a submission is rejected — rollback on
failure is automatic, not something to hand-write. Nested transactions are not
supported.

### Always blocked

These statements hand out server-level code execution or file access, and have
no everyday equivalent through a query portal. They are refused outright,
whatever the role:

- `DROP DATABASE` / `DROP SCHEMA`
- `GRANT`, `REVOKE`
- `CREATE USER` / `ALTER USER` / `DROP USER` (and `ROLE` / `LOGIN` variants)
- `CREATE FUNCTION … SONAME` — loadable UDFs (and the `CREATE AGGREGATE FUNCTION`
  form)
- `SHUTDOWN`
- Server-side file / program IO: `SELECT … INTO OUTFILE` / `INTO DUMPFILE`,
  `LOAD DATA`, PostgreSQL `COPY` (including `COPY … TO PROGRAM`), the
  `LOAD_FILE()` function, and PostgreSQL's file functions `pg_read_file()`,
  `pg_read_binary_file()`, `pg_ls_dir()`, `lo_import()` and `lo_export()` —
  schema-qualified calls (`pg_catalog.pg_read_file(…)`) included. Only the call
  form is caught; a column or alias with the same name is not blocked.

These checks run against a **comment-normalized** form of the statement, so
tricks like `DROP/**/DATABASE` or a leading `/* … */` comment cannot smuggle a
blocked statement past them.

`DROP TABLE`, `TRUNCATE` and `ALTER` are **not** blocked outright — they run as
approval-gated writes, but are flagged as **DDL / destructive** so a DBA sees
exactly what they're approving.

Database administration belongs in your infrastructure tooling, not in a query
portal.

### Judged by the dangerous part, not the keyword

Three statements are refused only for what is inside them, because their syntax
also covers ordinary DBA work that the guard must not take away.

**`CREATE EXTENSION`** is judged by the extension name. Untrusted procedural
languages run as the database superuser by definition and are refused:
`plpythonu`, `plpython2u`, `plpython3u`, `plperlu`, `pltclu`, `plsh`, `plr`,
`plluau`, `plrubyu`, `plphpu`, `pljavau` — plus anything matching PostgreSQL's
`pl…u` naming convention for an untrusted language, so a binding nobody has
listed yet (`plpython4u`) is refused on sight. Everything else installs
normally: `pg_stat_statements`, `pgcrypto`, `uuid-ossp`, `postgis`, `plv8`,
`plpgsql`. A `CREATE EXTENSION` whose name cannot be read is refused.

**`DO`** is judged by its `LANGUAGE` clause. No clause means PostgreSQL's
default `plpgsql`, which passes, as does any explicitly trusted language; an
untrusted one is refused, in either spelling of the clause. The **body** is then
scanned against the always-blocked list above, so
`DO $$ BEGIN DROP DATABASE prod; END $$` does not get through.

**`SET`** is judged by the variable name, and only in its persistent scopes —
`GLOBAL`, `PERSIST` and `PERSIST_ONLY`, in both the keyword form
(`SET GLOBAL x = …`) and the variable form (`SET @@GLOBAL.x = …`). A
`SESSION` / `LOCAL` write is never guarded. Refused are the variables that name a
file path, load code into the server process or switch a protection off:
`general_log`, `general_log_file`, `slow_query_log`, `slow_query_log_file`,
`log_error`, `init_file`, `init_connect`, `plugin_dir`, `plugin_load`,
`plugin_load_add`, `secure_file_priv`, `local_infile`. Names are matched
exactly (case-insensitively, no wildcards), so `max_connections`, `wait_timeout`, `sql_mode` and `time_zone` pass.

Both lists can be **extended** for your installation with
`QUERYPROXY_EXTRA_UNTRUSTED_LANGUAGES` and
`QUERYPROXY_EXTRA_DANGEROUS_VARIABLES` — see
[Configuration](Configuration). They can only add: the built-in entries
are the floor, and configuration cannot shorten them.

### What the denylist is not

This list is **structurally incomplete, and always will be.** It enumerates
dangerous syntax that is known today across several dialects; a spelling it does
not name — a vendor extension, a function alias, a future server feature —
passes it. Every entry above exists because someone found a way around an
earlier rule, and that process does not end.

So treat it as one layer of defence in depth, never as the authorization
boundary. **What actually authorizes a statement is the DBA approval**: a human
who can see the prepared SQL and decide whether it should run at all. The
denylist only removes the most obviously abusive requests before they ever reach
that person. (A new gap is still a valid security report; see the
[security policy](https://github.com/QueryProxy/QueryProxy/blob/main/SECURITY.md).)

That goes double for the `DO` body scan. It reads SQL written out in plain text;
it cannot read SQL the block assembles at run time, so
`EXECUTE format('DR' || 'OP DATABASE prod')` and `EXECUTE a_variable` pass it —
and no static scan of a procedural body can do otherwise. A `DO` block in
trusted `plpgsql` is still arbitrary server-side code. What the rule buys is the
removal of the direct superuser-code-execution paths and of the plainly written
forbidden statement; it is the last net under an approval that should not have
been given, not a bound on what an approved block may do.

## Dialects and the conservative fallback

The parser is MySQL-dialect-first. Statements it cannot fully parse (PostgreSQL
casts like `::jsonb`, driver-specific operators) are still guarded
**best-effort by keyword**: an unparseable `UPDATE` without `WHERE` is still
rejected, an unparseable `SELECT` still gets a LIMIT appended — and anything
unclassifiable is treated as a **write**, which means full approval scrutiny.
When in doubt, QueryProxy errs on the strict side.
