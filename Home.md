# DataLinkDuckDB Plugin for Unreal Engine 5

A comprehensive DuckDB database integration plugin for Unreal Engine 5, providing both C++ and Blueprint access to DuckDB's powerful analytical database capabilities.

## Features

- **Full DuckDB Integration**: Complete access to DuckDB's SQL capabilities
- **Blueprint Support**: Easy-to-use Blueprint nodes for database operations
- **Memory & File Databases**: Support for both in-memory and persistent databases
- **CSV Import/Export**: Built-in CSV file handling
- **Transaction Support**: Begin, commit, and rollback transactions
- **Cross-Platform**: Windows, Linux, and macOS support
- **Type Safety**: Proper type conversion between UE5 and DuckDB types

## Installation

1. Copy the `DataLinkDuckDB` folder to your project's `Plugins` directory
2. Add DuckDB libraries to `Source/ThirdParty/duckdb/`:
   - Windows: Place `duckdb.lib` and `duckdb.dll` in `lib/Win64/`
   - Linux: Place `libduckdb.so` in `lib/linux/amd64/`
   - macOS: Place `libduckdb.dylib` in `lib/macOS/`
   - Headers: Place DuckDB headers in `include/`
3. Regenerate project files
4. Build your project

## Quick Start

### Blueprint Usage

1. **Create Database Connection**:
   ```cpp
   // In Blueprint, use "Create Duck DB Connection" node
   UDuckDBWrapper* DB = UDuckDBBlueprintLibrary::CreateDuckDBConnection(":memory:");
   ```

2. **Create a Table**:
   ```cpp
   // Define columns
   TMap<FString, FString> Columns;
   Columns.Add("id", "INTEGER");
   Columns.Add("name", "VARCHAR(100)");
   Columns.Add("score", "FLOAT");
   
   FString ErrorMessage;
   bool Success = DB->CreateTable("players", Columns, ErrorMessage);
   ```

3. **Insert Data**:
   ```cpp
   TMap<FString, FString> Values;
   Values.Add("id", "1");
   Values.Add("name", "Alice");
   Values.Add("score", "95.5");
   
   FString ErrorMessage;
   bool Success = DB->InsertRow("players", Values, ErrorMessage);
   ```

4. **Query Data**:
   ```cpp
   FDuckDBResult Result = DB->SelectFromTable("players", "score > 90");
   
   if (Result.bSuccess)
   {
       for (const FDuckDBRow& Row : Result.Rows)
       {
           FString Name = Row.Columns["name"];
           FString Score = Row.Columns["score"];
           // Process data...
       }
   }
   ```

### C++ Usage

```cpp
#include "DuckDBWrapper.h"
#include "DuckDBBlueprintLibrary.h"

// Create connection
UDuckDBWrapper* Database = UDuckDBBlueprintLibrary::CreateDuckDBConnection("MyDatabase.db");

// Execute custom SQL
FDuckDBResult Result = Database->ExecuteQuery("SELECT COUNT(*) FROM my_table WHERE active = true");

// Use helper functions
TArray<FString> Names = UDuckDBBlueprintLibrary::GetColumnFromResult(Result, "name");
```

## API Reference

### UDuckDBWrapper

#### Connection Management
- `OpenDatabase(DatabasePath)` - Open database connection
- `CloseDatabase()` - Close database connection
- `IsConnected()` - Check connection status

#### Query Execution
- `ExecuteQuery(Query)` - Execute SELECT queries, returns FDuckDBResult
- `ExecuteNonQuery(Query, ErrorMessage)` - Execute INSERT/UPDATE/DELETE queries

#### Table Operations
- `CreateTable(TableName, Columns, ErrorMessage)` - Create new table
- `DropTable(TableName, ErrorMessage)` - Drop existing table
- `GetTableNames()` - Get list of all tables

#### Data Manipulation
- `InsertRow(TableName, Values, ErrorMessage)` - Insert single row
- `SelectFromTable(TableName, WhereClause)` - Select data from table

#### Transactions
- `BeginTransaction()` - Start transaction
- `CommitTransaction()` - Commit transaction
- `RollbackTransaction()` - Rollback transaction

#### CSV Operations
- `ImportCSV(TableName, CSVFilePath, ErrorMessage)` - Import CSV file
- `ExportCSV(TableName, CSVFilePath, ErrorMessage)` - Export to CSV file

### UDuckDBBlueprintLibrary

#### Factory Functions
- `CreateDuckDBConnection(DatabasePath)` - Create database wrapper instance

#### Data Type Helpers
- `GetIntegerColumnType()` - Returns "INTEGER"
- `GetVarcharColumnType(Length)` - Returns "VARCHAR(Length)"
- `GetFloatColumnType()` - Returns "FLOAT"
- `GetBooleanColumnType()` - Returns "BOOLEAN"
- `GetDateColumnType()` - Returns "DATE"
- `GetTimestampColumnType()` - Returns "TIMESTAMP"

#### Query Builders
- `BuildSelectQuery(TableName, Columns, WhereClause)` - Build SELECT query
- `BuildInsertQuery(TableName, Values)` - Build INSERT query
- `BuildUpdateQuery(TableName, Values, WhereClause)` - Build UPDATE query
- `BuildDeleteQuery(TableName, WhereClause)` - Build DELETE query

#### Result Processing
- `GetColumnFromResult(Result, ColumnName)` - Extract column values
- `GetValueFromRow(Row, ColumnName)` - Get value from specific row
- `GetRowCount(Result)` - Get number of rows in result
- `HasColumn(Result, ColumnName)` - Check if column exists

#### Utility Functions
- `GetProjectDatabasePath(DatabaseName)` - Get project database path
- `GetSavedDatabasePath(DatabaseName)` - Get saved database path
- `IsValidTableName(TableName)` - Validate table name
- `IsValidColumnName(ColumnName)` - Validate column name
- `SanitizeString(Input)` - Sanitize string for SQL safety

## Data Types

### FDuckDBResult
```cpp
USTRUCT(BlueprintType)
struct FDuckDBResult
{
    TArray<FDuckDBRow> Rows;        // Query result rows
    TArray<FString> ColumnNames;    // Column names
    bool bSuccess;                  // Success status
    FString ErrorMessage;           // Error message if failed
};
```

### FDuckDBRow
```cpp
USTRUCT(BlueprintType)
struct FDuckDBRow
{
    TMap<FString, FString> Columns; // Column name -> value mapping
};
```

## Testing

The plugin includes `ADuckDBTestActor` for testing functionality:

1. Add the test actor to your level
2. Set `bRunTestsOnBeginPlay` to true
3. Configure `DatabasePath` (use ":memory:" for in-memory database)
4. Play the level to run automated tests

## Examples

### Game Statistics Database
```cpp
// Create player stats table
TMap<FString, FString> StatsColumns;
StatsColumns.Add("player_id", "INTEGER");
StatsColumns.Add("level", "INTEGER");
StatsColumns.Add("experience", "BIGINT");
StatsColumns.Add("last_login", "TIMESTAMP");

Database->CreateTable("player_stats", StatsColumns, ErrorMessage);

// Insert player data
TMap<FString, FString> PlayerData;
PlayerData.Add("player_id", "12345");
PlayerData.Add("level", "25");
PlayerData.Add("experience", "150000");
PlayerData.Add("last_login", "2024-01-15 10:30:00");

Database->InsertRow("player_stats", PlayerData, ErrorMessage);

// Query top players
FDuckDBResult TopPlayers = Database->ExecuteQuery(
    "SELECT player_id, level, experience FROM player_stats ORDER BY experience DESC LIMIT 10"
);
```

### Analytics and Reporting
```cpp
// Complex analytics query
FString AnalyticsQuery = R"(
    SELECT 
        DATE_TRUNC('day', last_login) as login_date,
        COUNT(*) as daily_active_users,
        AVG(level) as avg_level
    FROM player_stats 
    WHERE last_login >= '2024-01-01'
    GROUP BY DATE_TRUNC('day', last_login)
    ORDER BY login_date
)";

FDuckDBResult Analytics = Database->ExecuteQuery(AnalyticsQuery);
```

## Performance Tips

1. **Use Transactions**: Wrap multiple operations in transactions for better performance
2. **Prepared Statements**: For repeated queries, consider using parameterized queries
3. **Indexing**: Create indexes on frequently queried columns
4. **Batch Operations**: Insert multiple rows in single transactions
5. **Memory Management**: Use in-memory databases for temporary data

## Troubleshooting

### Common Issues

1. **Library Not Found**: Ensure DuckDB libraries are in the correct platform-specific directories
2. **Connection Failed**: Check file permissions and path validity
3. **Query Errors**: Use `ExecuteNonQuery` error messages for debugging
4. **Memory Issues**: Close connections when no longer needed

### Debug Logging

Enable detailed logging by setting log level:
```cpp
UE_LOG(LogDataLinkDuckDB, Log, TEXT("Your debug message"));
```