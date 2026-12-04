# DuckDB data types

DuckDB data types define the kind of value stored in a table column and influence how DuckDB validates, displays, compares, and processes that value. DuckDB provides numeric, text, temporal, binary, and nested types, as well as types for identifiers and semi-structured data.

## Popular data types

| Data type | Example value | Typical use |
|---|---|---|
| `INTEGER` | `42` | 32-bit whole numbers |
| `BIGINT` | `9223372036854775807` | 64-bit whole numbers |
| `DOUBLE` | `3.14159` | Floating-point decimal numbers |
| `DECIMAL(p, s)` | `1234.56` | Exact fixed-point numbers, such as prices or measurements |
| `BOOLEAN` | `TRUE` | True or false values |
| `VARCHAR` | `'Public Health Scotland'` | Variable-length text |
| `DATE` | `2026-12-03` | Calendar dates without a time |
| `TIME` | `14:30:00` | Times without a date |
| `TIMESTAMP` | `2026-12-03 14:30:00` | Combined date and time |
| `INTERVAL` | `INTERVAL 1 MONTH` | Durations or calendar periods |
| `UUID` | `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11` | Universally unique identifiers |
| `JSON` | `'{"active": true}'` | JSON documents stored in a column |
| `BLOB` | `'\x48\x69'::BLOB` | Raw binary data |
| `LIST` | `[10, 20, 30]` | Ordered arrays of values, including values of mixed lengths |
| `STRUCT` | `{'name': 'Alice', 'age': 30}` | Named fields grouped together |

Aliases such as `INT` for `INTEGER` and `FLOAT` for `REAL` are also available, but the native names make schemas easier to read and are generally preferred.

## Create a table

The following example creates a table using several of the most commonly used data types:

```sql
CREATE TYPE record_status AS ENUM ('active', 'inactive', 'pending');

CREATE TABLE example_records (
    id BIGINT,
    name VARCHAR,
    is_active BOOLEAN,
    score DOUBLE,
    amount DECIMAL(12, 2),
    recorded_on DATE,
    recorded_at TIMESTAMP,
    tags VARCHAR[],
    status record_status
);
```

DuckDB can infer the data type of columns from values in a query or import, and it reports conversion errors when a value cannot be represented safely. Use `DESCRIBE FROM example_records;` to inspect the resulting column types.

`ENUM` provides similar functionality to an R factor by restricting a column to a predefined set of categorical values. DuckDB also provides list and `MAP` types, but `ENUM` is the closest match when the allowed categories and their order are fixed.

## Reference

- [Official DuckDB data types documentation](https://duckdb.org/docs/stable/sql/data_types/overview)