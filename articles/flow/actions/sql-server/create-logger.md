# Create logger

The **Create logger** action returns a native [Microsoft.Extensions.Logging.ILogger](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=net-11.0).
This action is primarily intended for internal use.
External libraries only need the standard .NET logging abstractions and do not require a reference to a Flow assembly.


## Properties

| Name            | Required | Description                                       |
|-----------------|----------|---------------------------------------------------|
| **Title** | No | A descriptive title for the action. |
| **Connection** | Yes | The [SQL Server Connection](./connection.md) for the database that contains the log table. |
| **Dynamic connection** | No | Uses a connection created at runtime by [Create SQL Server Connection](./create-connection.md). Enable this when the target database varies between runs. |
| **Table name** | Yes | The name of the table to write logs to. It can be schema-qualified, for example `dbo.CalculationLog`. |
| **Enable logging** | No | Enabled by default. Set to false to use a dummy logger without writing log entries. |
| **Logger name** | Yes | The name of the variable that receives the returned logger. |
| **Global** | - | Makes the logger variable available globally. Enabled by default. |
| **Command timeout** | No | Maximum execution time, in seconds. The action fails with a timeout error if the limit is exceeded. Default is 120 seconds. |
| **Disabled** | No | When enabled, skips the action during Flow execution and uses a dummy logger if **Global** is enabled. |
| **Description** | No | Additional notes or comments about the action or its configuration. |


## Returns

Returns a native [Microsoft.Extensions.Logging.ILogger](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=net-11.0). If **Global** is enabled, the logger is also available through the variable specified in **Logger name**.

## Usage

```C#
public double Calculate(double a, double b, ILogger logger)
{
	var result = a * b;
	logger.LogInformation("Formula a * b, a={A}, b={B}, result={Result}", a, b, result);
	return result;
}
```

## Log table

The action creates the table before returning the logger if the table does not already exist. It does not modify an existing table.

| Column   | SQL type | Value   |
|----------|----------|---------|
| JobId | nvarchar(36) | ID of the job captured when the logger is created |
| FlowId | nvarchar(36) | ID of the flow captured when the logger is created |
| Data | nvarchar(max) | Formatted message, followed by exception details if present |
| Type | int | Native `LogLevel`: Trace = 0, Debug = 1, Information = 2, Warning = 3, Error = 4, Critical = 5 |
| LogTimestamp | datetimeoffset | UTC timestamp of the logging call |

>[!NOTE]
> - This action is primarily intended for internal use, such as in the InVision and Financial Engine extensions.
> - The SQL Server connection requires permission to create a missing table and insert log entries.
> - If **Enable logging** is set to false or **Disabled** is enabled, the SQL Server logger is replaced by a dummy logger that performs no logging.
> - Log entries are buffered and might not appear immediately in the log table.

