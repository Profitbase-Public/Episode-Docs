# Get SQL Report data

Reads a dataset from a saved [InVision SQL Report](../../../../invision/docs/sqlreports.md) and returns it as a .NET [DataTable](https://learn.microsoft.com/en-us/dotnet/api/system.data.datatable). The action calls the InVision API, so it runs the dataset's query exactly as defined in the report, including its [directives](../../../../invision/docs/directives.md) and macros.

![Get SQL Report Data](../../../../../images/flow/invision-get-sql-report-data.png)

**Example** ![Example](../../../../../images/strz.jpg)  
This flow reads the `Yearly sales` dataset from an InVision SQL Report, passing the `@Year` parameter. It then [creates an Excel file](../../excel/create-excel-file-as-stream.md) from the returned DataTable and [uploads](../../azure-blob-storage/upload-blob.md) it to blob storage.

> [!WARNING]
> The action authenticates with an API key, not as a user. Queries and macros in the dataset that depend on the current user (for example, filtering rows by the signed-in user) get no user identity when called from a Flow. Test the dataset through this action before relying on it in production.

<br/>

## Properties

| Property                 | Type                                | Required | Default               | Description                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | ----------------------------------- | -------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title**                | string                              | No       | `Get SQL Report Data` | A descriptive label for the action displayed in the Flow editor.                                                                                                                                                                                                                                                                                                           |
| **Connection**           | Connection reference                | Yes      | —                     | The [InVision connection](../invision-connection.md) used to call InVision. The report must exist in the Solution defined by the connection.                                                                                                                                                                                                                               |
| **SQL Report**           | string                              | Yes      | —                     | The InVision SQL Report to read from. Select a report from the list, or enter a report ID or a variable.                                                                                                                                                                                                                                                                   |
| **Dataset name**         | string                              | Yes      | —                     | The name of the dataset in the report. The dataset list is only available when **SQL Report** is a fixed value selected at design time. When **SQL Report** is a variable, enter the name manually. Changing the selected report clears this property. Names are case-sensitive; if no exact match is found, a case-insensitive match is used only when it is unambiguous. |
| **Language code**        | string                              | No       | —                     | Language passed to the dataset's query and macros, for example `en` or `nb-NO`. Only affects reports whose queries or macros are language-aware. Leave empty if the report does not use language. See [Language code](#language-code).                                                                                                                                     |
| **Parameters**           | Parameter list / dynamic parameters | No       | —                     | Values passed to the dataset's SQL query. See [Parameters](#parameters).                                                                                                                                                                                                                                                                                                   |
| **Result variable name** | string                              | Yes      | —                     | The name of the variable that stores the returned DataTable. Must be a valid C# variable name.                                                                                                                                                                                                                                                                             |
| **Disabled**             | boolean                             | No       | `false`               | When enabled, the action is skipped during Flow execution and the result variable is an empty DataTable.                                                                                                                                                                                                                                                                   |
| **Description**          | string                              | No       | —                     | Free-text notes about this action. Visible only in the editor.                                                                                                                                                                                                                                                                                                             |

<br/>

## Parameters

Parameters supply values for the `@`-prefixed parameters used in the dataset's SQL query. Open the **Parameters** dialog to define them in one of two ways:

- **Parameters** tab — add one row per parameter, with a name and a value. The `@` prefix is added automatically if you leave it out. Use this when the parameters are known when you build the Flow.
- **Dynamic parameters** tab — supply a dictionary of parameter names and values built at runtime, for example by a [Function](../../built-in/function.md) action. Use this when the set of parameters varies between runs.

If both are defined, they are combined. When the same name appears in both, the value from the **Parameters** tab is used.

<br/>

## Language code

The language code is sent to InVision together with the parameters and is made available to the dataset's directives and macros. It is only meaningful for reports that use it, which is why the property is optional.

InVision validates the value before running the query:

- Any two-character value is accepted (for example `en`, `nb`).
- Longer values must be a valid culture name (for example `nb-NO`, `en-US`).
- A value that fails validation makes the request fail with an HTTP 400 error, and the Flow fails with it.

<br/>

## Returns

Returns a .NET [DataTable](https://learn.microsoft.com/en-us/dotnet/api/system.data.datatable) containing the rows and columns of the dataset. Unlike the [Execute SQL Script returning DataPackage](../sql-script/execute-sql-script-returning-datapackage.md) action, no conversion step is needed. The DataTable can be passed directly to actions that export to [Excel](../../excel/create-excel-file-as-stream.md) or [CSV](../../csv/create-csv-file-as-stream.md), or to a [Function](../../built-in/function.md) for custom logic.

The whole dataset is loaded into memory. For very large datasets, filter with parameters or use a streaming alternative such as a SQL Script.

<br/>

## Error handling

| Condition                                                                                     | Behavior                                                                                                                                                                                             |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The connection has no **Solution Id**                                                         | The action fails with `Solution Id is not defined for the connection.` Set the Solution Id on the [InVision connection](../invision-connection.md).                                                  |
| The report does not exist in the connection's Solution                                        | The action fails with `The SQL Report '<report>' was not found in the solution '<solution>' specified by the connection.` Check that the connection points to the Solution that contains the report. |
| The dataset name does not exist in the report, or matches more than one dataset ignoring case | The action fails with an HTTP 404 (Not Found) error. Check **Dataset name**.                                                                                                                         |
| The **Language code** is not a valid language ID                                              | The action fails with an HTTP 400 (Bad Request) error.                                                                                                                                               |
| The dataset query fails, or the API key is rejected                                           | The action fails with the HTTP status code returned by InVision.                                                                                                                                     |
| Execution takes longer than 5 minutes                                                         | The request times out and the action fails. Reduce the data with parameters, or run the work in InVision.                                                                                            |

To handle these errors inside a Flow, wrap the action in a [Try-Catch](../../built-in/try-catch.md) action.

<br/>

## When to use this action

Use **Get SQL Report data** when the data you need is already defined as a dataset in an InVision SQL Report, and you want a Flow to produce exactly what the report shows, for example to email, export, or archive it. The report's query, directives, and macros stay in InVision and keep a single definition.

Use [Execute SQL Script returning DataPackage](../sql-script/execute-sql-script-returning-datapackage.md) instead when the logic is a standalone SQL Script rather than a report dataset.

<br/>

## Related

- [InVision connection](../invision-connection.md) — how to set up the connection and Solution Id this action requires.
- [SQL Reports](../../../../invision/docs/sqlreports.md) — how reports, datasets, and Data Queries are defined in InVision.
- [Create Excel file as stream](../../excel/create-excel-file-as-stream.md) — typical next step for exporting the DataTable.
- [Create CSV file as stream](../../csv/create-csv-file-as-stream.md) — export the DataTable as CSV.
- [Execute SQL Script returning DataPackage](../sql-script/execute-sql-script-returning-datapackage.md) — alternative when the data comes from a SQL Script.
