---
title: Datasources
description: The database drivers MatchBox has built in, their settings, and how to define a datasource.
icon: phosphor-duotone:plugs-connected
---

A datasource is a named database connection. Define it once, then pass its name in the `datasource` option of `queryExecute()`.

## Drivers

| `driver` | Database | Default port | Notes |
| --- | --- | --- | --- |
| `sqlite` | SQLite | none | `database` is a file, `:memory:` (private) or `memory:name` (shared by every connection). |
| `postgresql` | PostgreSQL | 5432 | |
| `mysql` | MySQL | 3306 | `protocol` (`loadbalance`, `replication`) is refused: client side balancing needs the JDBC driver. |
| `mariadb` | MariaDB | 3306 | `protocol` (`failover`, `loadbalance`, `replication`, `sequential`) is refused, as above. |
| `mssql` | Microsoft SQL Server | 1433 | `instanceName` selects a named instance, and the port is then optional. `trustServerCertificate` defaults to `true`. |

## Settings

`driver`, `host` (default `localhost`), `port`, `database` (required), `username`, `password` and `maxConnections` (default 10). They match the database modules of BoxLang (`bx-sqlite`, `bx-postgresql`, `bx-mysql`, `bx-mariadb`, `bx-mssql`): same names, defaults and error messages, so one definition works on both runtimes. `custom` URL parameters are ignored because there is no JDBC URL. Any other key is passed to the driver.

## Defining a datasource

At run time:

```boxlang
datasourceRegister( "main", { driver: "sqlite", database: "app.db" } );
```

In an `Application.bx`, registered when the application starts and removed when it ends:

```boxlang
class {
    this.name = "myapp";
    this.datasources = {
        main: { driver: "sqlite", database: "app.db" }
    };
}
```

In `matchbox.toml` or `boxlang.json` (see [configuration](../configuration.md)):

```toml
[datasources.main]
driver = "sqlite"
database = "app.db"
```

`datasourceUnregister( name )` removes one.

## Connecting as another user

The `username` and `password` options of a call connect that call as another user. MatchBox opens a driver for those credentials on first use, with a single connection, and keeps it for later calls with the same credentials. Cached results are kept apart per user. SQLite has no users, so it ignores both options, as BoxLang's SQLite driver does.

```boxlang
queryExecute( "SELECT * FROM audit_log", [], { datasource: "main", username: "auditor", password: "secret" } );
```
