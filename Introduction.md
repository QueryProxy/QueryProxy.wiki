QueryProxy is a **self-hosted database access control and query approval portal**.
It sits between your team and your databases so that developers can work with
production data without ever holding production credentials.

Instead of sharing passwords or opening ad-hoc tunnels, your team follows one flow:

1. **Submit** — a developer writes SQL in a guarded editor, against a connection
   a DBA granted them. Credentials stay in the encrypted vault.
2. **Guard** — the SQL is parsed and inspected before anything runs:
   `UPDATE`/`DELETE` without a `WHERE` is rejected, `SELECT` without a `LIMIT`
   gets one injected, and the statements that hand out server-level code
   execution or file access are blocked outright.
3. **Approve** — a DBA approves or rejects the request from the web queue or
   straight from Slack / Teams. Nobody can approve their own request.
4. **Execute** — a queue worker runs the query asynchronously, streams the
   result row-by-row, masks PII before it touches disk, and records every step
   in a tamper-evident audit log.

## How it works

The same flow as a diagram. Every arrow is an audited step; the queue and the
worker are what run approved queries, so the worker is not optional.

```text
Developer ──▶ Query Studio ──▶ SQL guards (AST) ──▶ pending request
                                                        │
                       Slack / Teams ◀── notification ──┤
                            │                           │
                            ▼                           ▼
                     Approve / Reject ──────▶ queue ──▶ worker
                     (HMAC-verified)                    │ cursor streaming
                                                        ▼
                                        masked NDJSON result on storage disk
                                                        │
                              viewer / CSV download ◀───┘   (all steps audited)
```

## What you get

- **Teams & roles** — Admin, DBA, Developer and Auditor roles; connections,
  requests and audit trails are isolated per team.
- **Connection vault** — [PostgreSQL](https://queryproxy.com/postgresql-access-control/),
  [MySQL and MariaDB](https://queryproxy.com/mysql-mariadb-access-control/),
  [SQL Server](https://queryproxy.com/sql-server-access-control/) and SQLite targets with
  AES-256-encrypted credentials.
- **SQL guards** — enforced by parsing, not pattern-matching. The idea behind
  them is explained in [database access control](https://queryproxy.com/what-is-database-access-control/);
  [how it compares](https://queryproxy.com/compare/) to other tools is covered separately.
- **ChatOps approvals** — interactive Slack buttons and a Teams action endpoint,
  both verified with timestamped, replay-protected HMAC-SHA256 signatures and a
  single-use action token per request; the signing secret can only be set by a
  system administrator.
- **Schema explorer in the Studio** — a side panel with the schemas, tables, views
  and columns of the selected connection, and an editor that completes their names.
  See [below](#the-schema-explorer).
- **Enterprise sign-in** — [OpenID Connect single sign-on](SSO-and-OIDC) with
  provider sign-out, and [SCIM provisioning](SCIM-provisioning) that creates and
  suspends users and syncs groups.
- **Secrets outside QueryProxy** — connection passwords can be
  [references to Vault, AWS Secrets Manager or Azure Key Vault](External-secrets).
- **Scripts and CI** — the [REST API](REST-API) and the
  [`qp` command-line client](CLI).
- **Dynamic data masking** — column-pattern and content-regex rules applied
  while results are written.
- **Two-factor authentication** — optional TOTP with recovery codes, an
  instance-wide requirement you can enforce per role, and single-use codes.
- **Tamper-evident audit log** — who asked, who approved, what ran, what it touched.

## The schema explorer

In Query Studio, **Schema** opens a panel beside the editor with the schemas,
tables, views and columns of the selected connection, with their types. Search
filters it, **Refresh** reads it again, and a click inserts a name into the
editor, quoted when the database needs it. A column covered by a masking rule
shows a lock. On narrow screens the panel opens as a drawer.

The editor completes table and column names from the same schema, in the SQL
dialect of the connection's driver (PostgreSQL, MySQL, MariaDB, SQL Server or
SQLite). **Format** (Ctrl/Cmd+Shift+F) reformats the statement.

The schema is read from the target database's catalog by fixed queries, in a
read-only session, without an approval, so only people who may use the
connection can see it. On MySQL and MariaDB the panel lists only the connection's
own database. A very large schema is cut at `QUERYPROXY_SCHEMA_MAX_COLUMNS`
columns and the panel says so. The result is cached; the settings are in
[Configuration](Configuration#schema-explorer).

## Architecture at a glance

QueryProxy is a single Laravel application plus a queue worker and a scheduler —
all three run inside one container, started by a single `docker run`. By default it needs **no external
services**: the application database is SQLite and the queue is database-backed.
When you outgrow the defaults, MySQL/PostgreSQL and Redis are configuration
changes, not migrations.

## License

QueryProxy is open source under the
[AGPL-3.0](https://github.com/QueryProxy/QueryProxy/blob/main/LICENSE) license.
If you run a modified copy as a network service, you must publish your
modifications under the same license.

Ready to try it? Continue with the [Quick start](Quick-start).
