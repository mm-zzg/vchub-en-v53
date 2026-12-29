# Supported Data Types

SQL Query in each database only support the following data types.

## **SQLite**

| **Data Type** | **Description**                                                       |
|---------------|-----------------------------------------------------------------------|
| INTEGER       | Integer type                                                          |
| NUMERIC       | A general type that can be an integer, floating-point number, or date |
| REAL          | Floating-point number type                                            |
| TEXT          | Text data type                                                        |

## **MySQL**

| **Data Type**      | **Description**                      |
|--------------------|--------------------------------------|
| BIGINT             | Large integer type                   |
| BIGINT UNSIGNED    | Unsigned large integer type          |
| BIT                | Bit type                             |
| BOOL               | Boolean type                         |
| CHAR               | Fixed-length character type          |
| DATE               | Date type                            |
| DATETIME           | Date time type                       |
| DECIMAL            | Exact decimal type                   |
| DOUBLE             | Double precision floating-point type |
| DOUBLE PRECISION   | Double precision floating-point type |
| ENUM               | Enumeration type                     |
| FLOAT              | Single precision floating-point type |
| INT                | Integer type                         |
| INT UNSIGNED       | Unsigned integer type                |
| INTEGER            | Integer type                         |
| INTEGER UNSIGNED   | Unsigned integer type                |
| LONG VARCHAR       | Long text type                       |
| LONGTEXT           | Long text type                       |
| MEDIUMINT          | Medium range integer type            |
| MEDIUMINT UNSIGNED | Unsigned medium range integer type   |
| MEDIUMTEXT         | Medium-length text type              |
| NUMERIC            | Exact decimal type                   |
| REAL               | Single precision floating-point type |
| SET                | Set type                             |
| SMALLINT           | Small integer type                   |
| SMALLINT UNSIGNED  | Unsigned small integer type          |
| TEXT               | Variable-length text type            |
| TIME               | Time type                            |
| TIMESTAMP          | Timestamp type                       |
| TINYINT            | Tiny integer type                    |
| TINYINT UNSIGNED   | Unsigned tiny integer type           |
| TINYTEXT           | Short text type                      |
| VARCHAR            | Variable-length string type          |
| YEAR               | Year type                            |
| JSON               | JSON data type                       |

## **SQL Server**

| **Data Type**    | **Description**                         |
|------------------|-----------------------------------------|
| bigint           | Large integer type                      |
| bit              | Bit type                                |
| char             | Fixed-length character type             |
| date             | Date type                               |
| datetime         | Date time type                          |
| datetime2        | Precise date time type                  |
| datetimeoffset   | Date time type with time zone awareness |
| decimal          | Exact decimal type                      |
| float            | Double precision floating-point type    |
| int              | Integer type                            |
| money            | Currency type                           |
| nchar            | Fixed-length Unicode character type     |
| ntext            | Large Unicode text type                 |
| numeric          | Exact decimal type                      |
| nvarchar         | Variable-length Unicode character type  |
| real             | Single precision floating-point type    |
| smalldatetime    | Date time type (with smaller range)     |
| smallint         | Small integer type                      |
| smallmoney       | Small range currency type               |
| sql_variant      | Generic data type                       |
| sysname          | System object name type                 |
| text             | Large ASCII text type                   |
| time             | Time type                               |
| tinyint          | Tiny integer type                       |
| uniqueidentifier | Globally unique identifier (GUID)       |
| varchar          | Variable-length ASCII character type    |
| xml              | XML type                                |

## **PostgreSQL**

| **Data Type**                                 | **Description**                                   |
|-----------------------------------------------|---------------------------------------------------|
| bigint                                        | Large integer type                                |
| bigserial                                     | Auto-incrementing large integer type              |
| boolean                                       | Boolean type                                      |
| character [ (***n*** ) ]                      | Fixed-length character type                       |
| character varying [ (***n*** ) ]              | Variable-length character type                    |
| date                                          | Date type                                         |
| double precision                              | Double precision floating-point type              |
| integer                                       | Integer type                                      |
| json                                          | JSON type                                         |
| jsonb                                         | Binary JSON type                                  |
| numeric [ (p, s) ]                            | Exact decimal type                                |
| real                                          | Single precision floating-point type              |
| smallint                                      | Small integer type                                |
| smallserial                                   | Auto-incrementing small integer type              |
| serial                                        | Auto-incrementing integer type                    |
| text                                          | Text type                                         |
| time [ (***p*** ) ] [ without time zone ]     | Time type, without time zone information          |
| timestamp [ (***p*** ) ] [ without time zone] | Date and time type, without time zone information |
| timestamp [ (***p*** ) ] with time zone       | Date and time type, with time zone information    |
| uuid                                          | Universally Unique Identifier (UUID) type         |
| xml                                           | XML type                                          |

## **InfluxDB**

supports all data types.

## **ClickHouse**

| **Data Type** | **Description** |
|---------------|-----------------|
| Bool | Boolean value |
| Int8 | Signed 8-bit integer |
| Int16 | Signed 16-bit integer |
| Int32 | Signed 32-bit integer |
| Int64 | Signed 64-bit integer |
| Int128 | Signed 128-bit integer |
| Int256 | Signed 256-bit integer |
| UInt8 | Unsigned 8-bit integer |
| UInt16 | Unsigned 16-bit integer |
| UInt32 | Unsigned 32-bit integer |
| UInt64 | Unsigned 64-bit integer |
| UInt128 | Unsigned 128-bit integer |
| UInt256 | Unsigned 256-bit integer |
| Float32 | 32-bit floating-point number |
| Float64 | 64-bit floating-point number |
| BFloat16 | 16-bit brain floating-point number |
| Decimal(P, S) | Fixed-point decimal with precision P and scale S |
| Decimal32(S) | 32-bit fixed-point decimal |
| Decimal64(S) | 64-bit fixed-point decimal |
| Decimal128(S) | 128-bit fixed-point decimal |
| Decimal256(S) | 256-bit fixed-point decimal |
| String | Variable-length string type |
| FixedString(N) | Fixed-length string type |
| Date | Date type |
| Date32 | Extended-range date type |
| DateTime([timezone]) | Date and time with optional time zone |
| DateTime32([timezone]) | Alias normalized to DateTime by ClickHouse |
| DateTime64(precision, [timezone]) | Date and time with fractional-second precision and optional time zone |
| Time | Time type |
| Time64(precision) | Time with fractional-second precision |
| UUID | Universally unique identifier type |
| IPv4 | IPv4 address type |
| IPv6 | IPv6 address type |
| Enum8 | 8-bit enumeration type |
| Enum16 | 16-bit enumeration type |
| Tuple(T1, T2, ...) | Tuple containing values of multiple types |
| Nullable(T) | Nullable wrapper for a type |
| LowCardinality(T) | Dictionary-encoded wrapper for a type |
| JSON | Semi-structured JSON type |
| Dynamic | Type that can hold values of different types |
| Point | Point geometry |
| SimpleAggregateFunction(function, type) | Simplified aggregate function state type |