# DataLinkDuckDB Plugin User Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Getting Started](#getting-started)
4. [C++ Usage](#c-usage)
5. [Blueprint Usage](#blueprint-usage)
6. [Database Operations](#database-operations)
7. [Advanced Features](#advanced-features)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)
10. [API Reference](#api-reference)

## Introduction

The DataLinkDuckDB plugin integrates DuckDB, a high-performance analytical database, into Unreal Engine 5. DuckDB is perfect for:
- Game analytics and player statistics
- Leaderboards and scoring systems
- Procedural content management
- Data processing and analysis
- CSV data import/export

### Key Features
- **High Performance**: Optimized for analytical queries
- **In-Memory & File Databases**: Flexible storage options
- **SQL Support**: Full SQL query capabilities
- **Blueprint Integration**: Visual scripting support
- **Cross-Platform**: Windows, Linux, macOS support
- **Transaction Support**: ACID compliance
- **CSV Import/Export**: Easy data exchange

## Installation

### Prerequisites
- Unreal Engine 5.3 or later
- Visual Studio 2019/2022 (Windows)
- Xcode (macOS)
- GCC/Clang (Linux)

### Installation Steps
1. Copy the `DataLinkDuckDB` folder to your project's `Plugins` directory
2. Regenerate project files
3. Build your project
4. Enable the plugin in the Unreal Editor under Edit → Plugins → Database

## Getting Started

### Quick Start Example (C++)

```cpp
#include "DuckDBWrapper.h"
#include "DuckDBBlueprintLibrary.h"

void AMyActor::BeginPlay()
{
    Super::BeginPlay();
    
    // Create an in-memory database
    UDuckDBWrapper* Database = UDuckDBBlueprintLibrary::CreateDuckDBConnection(TEXT(":memory:"));
    
    if (Database && Database->IsConnected())
    {
        // Create a simple table
        TMap<FString, FString> Columns;
        Columns.Add(TEXT("id"), TEXT("INTEGER"));
        Columns.Add(TEXT("name"), TEXT("VARCHAR"));
        Columns.Add(TEXT("score"), TEXT("INTEGER"));
        
        FString ErrorMessage;
        if (Database->CreateTable(TEXT("players"), Columns, ErrorMessage))
        {
            UE_LOG(LogTemp, Log, TEXT("Table created successfully"));
            
            // Insert some data
            TMap<FString, FString> Values;
            Values.Add(TEXT("id"), TEXT("1"));
            Values.Add(TEXT("name"), TEXT("Player1"));
            Values.Add(TEXT("score"), TEXT("100"));
            
            Database->InsertRow(TEXT("players"), Values, ErrorMessage);
            
            // Query the data
            FDuckDBResult Result = Database->SelectFromTable(TEXT("players"));
            if (Result.bSuccess)
            {
                UE_LOG(LogTemp, Log, TEXT("Found %d rows"), Result.Rows.Num());
            }
        }
    }
}
```

### Quick Start Example (Blueprint)

1. In your Blueprint, add a **Create DuckDB Connection** node
2. Set the database path to `:memory:` for in-memory database
3. Use **Create Table** node to create your table structure
4. Use **Insert Row** and **Select From Table** nodes for data operations

## C++ Usage

### Including Headers

```cpp
#include "DuckDBWrapper.h"
#include "DuckDBBlueprintLibrary.h"
```

### Creating Database Connections

```cpp
// In-memory database (fastest, data lost on shutdown)
UDuckDBWrapper* MemoryDB = UDuckDBBlueprintLibrary::CreateDuckDBConnection(TEXT(":memory:"));

// File database (persistent)
UDuckDBWrapper* FileDB = UDuckDBBlueprintLibrary::CreateDuckDBConnection(TEXT("C:/MyGame/gamedata.db"));

// Always check if connection is successful
if (FileDB && FileDB->IsConnected())
{
    // Database is ready to use
}
```

### Table Management

```cpp
// Create table
TMap<FString, FString> Columns;
Columns.Add(TEXT("player_id"), TEXT("INTEGER PRIMARY KEY"));
Columns.Add(TEXT("player_name"), TEXT("VARCHAR(50)"));
Columns.Add(TEXT("level"), TEXT("INTEGER"));
Columns.Add(TEXT("experience"), TEXT("BIGINT"));
Columns.Add(TEXT("last_login"), TEXT("TIMESTAMP"));

FString ErrorMessage;
bool bSuccess = Database->CreateTable(TEXT("player_stats"), Columns, ErrorMessage);

// Drop table
Database->DropTable(TEXT("old_table"), ErrorMessage);

// List all tables
TArray<FString> TableNames = Database->GetTableNames();
```

### Data Operations

```cpp
// Insert data
TMap<FString, FString> PlayerData;
PlayerData.Add(TEXT("player_id"), TEXT("1001"));
PlayerData.Add(TEXT("player_name"), TEXT("John Doe"));
PlayerData.Add(TEXT("level"), TEXT("25"));
PlayerData.Add(TEXT("experience"), TEXT("125000"));

FString ErrorMessage;
bool bInserted = Database->InsertRow(TEXT("player_stats"), PlayerData, ErrorMessage);

// Select data
FDuckDBResult Result = Database->SelectFromTable(TEXT("player_stats"), TEXT("level > 20"));

if (Result.bSuccess)
{
    for (const FDuckDBRow& Row : Result.Rows)
    {
        FString PlayerName = UDuckDBBlueprintLibrary::GetValueFromRow(Row, TEXT("player_name"));
        FString Level = UDuckDBBlueprintLibrary::GetValueFromRow(Row, TEXT("level"));
        
        UE_LOG(LogTemp, Log, TEXT("Player: %s, Level: %s"), *PlayerName, *Level);
    }
}

// Custom SQL queries
FDuckDBResult CustomResult = Database->ExecuteQuery(TEXT("SELECT AVG(level) as avg_level FROM player_stats"));
```

## Blueprint Usage

### Basic Nodes

#### Database Connection
- **Create DuckDB Connection**: Creates a new database connection
  - Input: Database Path (String)
  - Output: DuckDB Wrapper (Object Reference)

#### Table Operations
- **Create Table**: Creates a new table
  - Inputs: Database, Table Name, Columns (Map)
  - Output: Success (Boolean), Error Message (String)

- **Drop Table**: Removes a table
  - Inputs: Database, Table Name
  - Output: Success (Boolean), Error Message (String)

- **Get Table Names**: Lists all tables
  - Input: Database
  - Output: Table Names (Array of Strings)

#### Data Operations
- **Insert Row**: Adds a new row
  - Inputs: Database, Table Name, Values (Map)
  - Output: Success (Boolean), Error Message (String)

- **Select From Table**: Queries table data
  - Inputs: Database, Table Name, Where Clause (Optional)
  - Output: Result (DuckDB Result Structure)

- **Execute Query**: Runs custom SQL
  - Inputs: Database, SQL Query
  - Output: Result (DuckDB Result Structure)

### Blueprint Example: Player Leaderboard

```
1. Create DuckDB Connection (Path: ":memory:")
2. Create Table:
   - Table Name: "leaderboard"
   - Columns: {"player_name": "VARCHAR", "score": "INTEGER", "timestamp": "TIMESTAMP"}
3. Insert Row (repeat for each player):
   - Values: {"player_name": "Player1", "score": "1500", "timestamp": "2024-01-01 12:00:00"}
4. Execute Query: "SELECT * FROM leaderboard ORDER BY score DESC LIMIT 10"
5. Process results to display top 10 players
```

## Database Operations

### Supported Data Types

| DuckDB Type | Description | Example |
|-------------|-------------|---------|
| INTEGER | 32-bit integer | 42 |
| BIGINT | 64-bit integer | 9223372036854775807 |
| DOUBLE | Double precision float | 3.14159 |
| VARCHAR | Variable-length string | 'Hello World' |
| BOOLEAN | True/false value | TRUE |
| DATE | Date value | '2024-01-01' |
| TIMESTAMP | Date and time | '2024-01-01 12:30:45' |

### SQL Examples

```sql
-- Create table with constraints
CREATE TABLE game_sessions (
    session_id INTEGER PRIMARY KEY,
    player_id INTEGER NOT NULL,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    score INTEGER DEFAULT 0
);

-- Complex queries
SELECT 
    player_id,
    COUNT(*) as session_count,
    AVG(score) as avg_score,
    MAX(score) as best_score
FROM game_sessions 
WHERE start_time >= '2024-01-01'
GROUP BY player_id
ORDER BY avg_score DESC;

-- Window functions
SELECT 
    player_id,
    score,
    RANK() OVER (ORDER BY score DESC) as rank
FROM game_sessions;
```

### Transactions

```cpp
// Begin transaction
Database->BeginTransaction();

try 
{
    // Perform multiple operations
    Database->InsertRow(TEXT("table1"), Data1, ErrorMessage);
    Database->InsertRow(TEXT("table2"), Data2, ErrorMessage);
    
    // Commit if all successful
    Database->CommitTransaction();
}
catch (...)
{
    // Rollback on error
    Database->RollbackTransaction();
}
```

## Advanced Features

### CSV Import/Export

```cpp
// Import CSV file to create a new table
FString ErrorMessage;
bool bImported = Database->ImportCSV(TEXT("player_data"), TEXT("C:/Data/players.csv"), ErrorMessage);

// Export table to CSV file
bool bExported = Database->ExportCSV(TEXT("player_data"), TEXT("C:/Export/players.csv"), ErrorMessage);
```

### Performance Optimization

```cpp
// Use transactions for bulk inserts
Database->BeginTransaction();

for (int32 i = 0; i < 10000; i++)
{
    TMap<FString, FString> Data;
    Data.Add(TEXT("id"), FString::FromInt(i));
    Data.Add(TEXT("value"), FString::Printf(TEXT("Value_%d"), i));
    
    Database->InsertRow(TEXT("bulk_data"), Data, ErrorMessage);
}

Database->CommitTransaction();
```

### Memory Management

```cpp
// For large datasets, consider using file-based databases
UDuckDBWrapper* LargeDB = UDuckDBBlueprintLibrary::CreateDuckDBConnection(TEXT("C:/GameData/large_dataset.db"));

// Close connections when done
if (LargeDB)
{
    LargeDB->CloseDatabase();
}
```

## Best Practices

### 1. Database Design
- Use appropriate data types for your data
- Create indexes for frequently queried columns
- Normalize your data structure when appropriate
- Use primary keys for unique identification

### 2. Performance
- Use transactions for bulk operations
- Prefer batch operations over individual inserts
- Use prepared statements for repeated queries
- Consider using in-memory databases for temporary data

### 3. Error Handling
```cpp
FString ErrorMessage;
if (!Database->CreateTable(TEXT("my_table"), Columns, ErrorMessage))
{
    UE_LOG(LogTemp, Error, TEXT("Failed to create table: %s"), *ErrorMessage);
    return;
}
```

### 4. Resource Management
- Always check if database connections are successful
- Close databases when no longer needed
- Use appropriate database types (memory vs file)

### 5. Security
- Validate input data before inserting
- Use parameterized queries when possible
- Sanitize user input to prevent SQL injection

## Troubleshooting

### Common Issues

#### 1. Plugin Not Loading
**Problem**: Plugin fails to load or initialize
**Solution**: 
- Check that DuckDB libraries are in the correct ThirdParty folder
- Verify plugin is enabled in Project Settings
- Rebuild the project

#### 2. Database Connection Failed
**Problem**: Cannot connect to database
**Solution**:
- Check file path permissions for file databases
- Ensure directory exists for file databases
- Use `:memory:` for testing

#### 3. Query Execution Errors
**Problem**: SQL queries fail to execute
**Solution**:
- Check SQL syntax
- Verify table and column names
- Review error messages in logs

#### 4. Performance Issues
**Problem**: Slow query performance
**Solution**:
- Use transactions for bulk operations
- Create appropriate indexes
- Optimize query structure
- Consider using in-memory database for temporary data

### Debug Logging

Enable detailed logging by adding to your project's DefaultEngine.ini:

```ini
[Core.Log]
LogTemp=Verbose
```

## API Reference

### UDuckDBWrapper Class

#### Connection Methods
- `bool OpenDatabase(const FString& DatabasePath)`
- `void CloseDatabase()`
- `bool IsConnected() const`

#### Query Methods
- `FDuckDBResult ExecuteQuery(const FString& Query)`
- `bool ExecuteNonQuery(const FString& Query, FString& OutErrorMessage)`

#### Table Methods
- `bool CreateTable(const FString& TableName, const TMap<FString, FString>& Columns, FString& OutErrorMessage)`
- `bool DropTable(const FString& TableName, FString& OutErrorMessage)`
- `TArray<FString> GetTableNames()`

#### Data Methods
- `bool InsertRow(const FString& TableName, const TMap<FString, FString>& Values, FString& OutErrorMessage)`
- `FDuckDBResult SelectFromTable(const FString& TableName, const FString& WhereClause = TEXT(""))`

#### Transaction Methods
- `bool BeginTransaction()`
- `bool CommitTransaction()`
- `bool RollbackTransaction()`

#### CSV Methods
- `bool ImportCSV(const FString& TableName, const FString& CSVFilePath, FString& OutErrorMessage)`
- `bool ExportCSV(const FString& TableName, const FString& CSVFilePath, FString& OutErrorMessage)`

### UDuckDBBlueprintLibrary Class

#### Utility Methods
- `static UDuckDBWrapper* CreateDuckDBConnection(const FString& DatabasePath)`
- `static FString GetValueFromRow(const FDuckDBRow& Row, const FString& ColumnName)`
- `static bool IsResultValid(const FDuckDBResult& Result)`
- `static int32 GetRowCount(const FDuckDBResult& Result)`
- `static TArray<FString> GetColumnNames(const FDuckDBResult& Result)`

### Data Structures

#### FDuckDBResult
```cpp
USTRUCT(BlueprintType)
struct FDuckDBResult
{
    UPROPERTY(BlueprintReadOnly)
    bool bSuccess;
    
    UPROPERTY(BlueprintReadOnly)
    FString ErrorMessage;
    
    UPROPERTY(BlueprintReadOnly)
    TArray<FString> ColumnNames;
    
    UPROPERTY(BlueprintReadOnly)
    TArray<FDuckDBRow> Rows;
};
```

#### FDuckDBRow
```cpp
USTRUCT(BlueprintType)
struct FDuckDBRow
{
    UPROPERTY(BlueprintReadOnly)
    TMap<FString, FString> Columns;
};
```

---
