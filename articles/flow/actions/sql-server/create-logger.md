# Create logger

The **Create logger** action returns a native [Microsoft.Extensions.Logging.ILogger](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=net-11.0). External libraries only need the standard .NET logging abstractions and do not require a Flow assembly.


## Properties

| Name            | Required | Description                                       |
|-----------------|----------|---------------------------------------------------|
| **Title**       | No | A descriptive title for the action. |
| **Connection**  | Yes | The [SQL Server Connection](./connection.md) to the database containing the table. |
| **Dynamic connection** | No | When enabled, uses a connection created at runtime by [Create SQL Server Connection](./create-connection.md). Use this when the target database varies between runs. |
| **Table name**   | Yes | The name of the table to write logs to. It can be schema-qualified, for example `dbo.CalculationLog`. |
| **Disable logging** | No | Alternative to **Disabled**, which can be bound to a Flow argument or variable. |
| **Logger name** | Yes | The name of the variable that holds the returned logger. |
| **Global** | - | Indicates whether the logger variable is global. This is enabled by default. |
| **Command timeout** | No | Maximum execution time in seconds. The action fails with a timeout error if exceeded. Default is 120 seconds. |
| **Disabled** | No | When checked, the action is skipped during Flow execution. |
| **Description** | No | Additional notes or comments about the action or configuration. |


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

The action creates the table if it does not exist before returning the logger. It does not change an existing table.

| Column   | SQL type | Value   |
|----------|----------|---------|
| JobId | nvarchar(36) | Job ID captured when the logger is created |
| FlowId | nvarchar(36) | Flow ID captured when the logger is created |
| Data | nvarchar(max) | Formatted message, followed by exception details if present |
| Type | int | Native `LogLevel`: Trace = 0, Debug = 1, Information = 2, Warning = 3, Error = 4, Critical = 5 |
| LogTimestamp | datetimeoffset | UTC timestamp of the logging call |

>[!NOTE]
> - This action is primarily intended for internal use, such as by InVision and the Financial Engine extensions.
> - The SQL user needs permission to create a missing table and insert log entries.
> - When 'Disable logging' or 'Disable' is set, the SQL Server logger is replaced by a dummy logger doing nothing.
> - Log entries are buffered and might not appear immediately in the SQL log table.

