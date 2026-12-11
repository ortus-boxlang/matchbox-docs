---
title: Database information
description: bx:dbInfo reads the tables, columns, indexes, keys, procedures and versions of a datasource.
icon: phosphor-duotone:magnifying-glass-plus
---

`bx:dbInfo` returns metadata as a query, with the columns of JDBC's `DatabaseMetaData` that BoxLang returns, so a script reads the same names on every database.

```boxlang
bx:dbInfo type="tables" name="tables" datasource="main" pattern="user_%";
bx:dbInfo type="columns" name="columns" table="users" datasource="main";
for ( column in columns ) {
    println( column.COLUMN_NAME & " " & column.TYPE_NAME & ( column.IS_PRIMARYKEY ? " (primary key)" : "" ) );
}
```

| Attribute | Meaning |
| --- | --- |
| `type` | `tables`, `columns`, `index`, `foreignkeys`, `dbnames`, `procedures` or `version`, in any letter case. |
| `name` | The variable that receives the query. |
| `datasource` | The datasource. The default is `default`. |
| `table` | The table, for `columns`, `foreignkeys` and `index`. For `columns` it may be a pattern with `%` and `_`. |
| `pattern` | Filters table names (`tables`) or procedure names (`procedures`), with `%` and `_`, ignoring case. |
| `filter` | A table type for `tables`: `TABLE`, `VIEW`, `SYSTEM TABLE` or `GLOBAL TEMPORARY`, in capitals. |
| `dbname` | The database. |

## Result columns

- **`tables`**: `TABLE_CAT`, `TABLE_SCHEM`, `TABLE_NAME`, `TABLE_TYPE`, `REMARKS`, `TYPE_CAT`, `TYPE_SCHEM`, `TYPE_NAME`, `SELF_REFERENCING_COL_NAME`, `REF_GENERATION`.
- **`columns`**: the JDBC columns (`COLUMN_NAME`, `DATA_TYPE`, `TYPE_NAME`, `COLUMN_SIZE`, `DECIMAL_DIGITS`, `NULLABLE`, `COLUMN_DEF`, `ORDINAL_POSITION`, `IS_NULLABLE`, `IS_AUTOINCREMENT` and the rest) and `IS_PRIMARYKEY`, `IS_FOREIGNKEY`, `REFERENCED_PRIMARYKEY` and `REFERENCED_PRIMARYKEY_TABLE` (`N/A` when not a key).
- **`index`**: `NON_UNIQUE`, `INDEX_NAME`, `TYPE`, `ORDINAL_POSITION`, `COLUMN_NAME`, `ASC_OR_DESC`, `CARDINALITY`, `PAGES` and the catalog columns, one row for each column of each index.
- **`foreignkeys`**: `PKTABLE_NAME`, `PKCOLUMN_NAME`, `FKTABLE_NAME`, `FKCOLUMN_NAME`, `KEY_SEQ`, `UPDATE_RULE`, `DELETE_RULE`, `FK_NAME`, `PK_NAME`, `DEFERRABILITY`. As in BoxLang these are the keys of other tables that point at `table`.
- **`dbnames`**: `DBNAME` and `type` (`CATALOG` or `SCHEMA`).
- **`procedures`**: `PROCEDURE_CAT`, `PROCEDURE_SCHEM`, `PROCEDURE_NAME`, `REMARKS`, `PROCEDURE_TYPE` and three undefined columns.
- **`version`**: `DATABASE_PRODUCTNAME`, `DATABASE_VERSION`, `DRIVER_NAME`, `DRIVER_VERSION`, `JDBC_MAJOR_VERSION`, `JDBC_MINOR_VERSION`. The driver is MatchBox's own, not a JDBC driver, so its name and version are MatchBox's.

## Errors

| Case | Exception |
| --- | --- |
| `type` missing or not one of the seven | `BoxValidationException` |
| `table` missing for `columns`, `foreignkeys` or `index` | `BoxValidationException` |
| `filter` not one of the four table types | `BoxValidationException` |
| A table that does not exist | `database` |
| A datasource that is not registered | `database` |

## Databases

SQLite returns what BoxLang's `bx-sqlite` module returns, row for row, including its habits: a column without a declared size reports 2000000000, and `foreignkeys` lists the keys that point at the table, not the ones it declares. PostgreSQL, MySQL, MariaDB and SQL Server read `information_schema` and their own catalogs into the same columns. `bx:dbInfo` has no `storedProc` companion: `bx:storedProc` is not in MatchBox.
