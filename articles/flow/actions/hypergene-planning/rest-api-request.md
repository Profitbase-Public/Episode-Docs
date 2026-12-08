# Hypergene Planning REST API Request

The **REST API Request** action allows you to interact with the Hypergene Planning REST API to read or write data. You can retrieve information such as dimensions, KPIs and tasks, or update KPI values and run tasks using HTTP methods (`GET`, `POST`).

![Hypergene Planning REST API](/images/flow/hypergene-planning-rest-api.png)

**Example** ![Example](/images/strz.jpg)

The example above shows how to read dimensions from Hypergene Planning and insert the result into an SQL Server table. The **REST API Request** action uses the _Get dimensions_ template, which returns a typed list. The list is converted to a `DataTable` using the [Convert](../built-in/convert.md) action, and then inserted using the [SQL Server Insert](../sql-server/insert-data.md) action.

<br/>

## Properties

| Name               | Required | Description                                                                                                                                                                           |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Title              | No       | The title or name of the request.                                                                                                                                                     |
| Connection         | Yes      | The [Hypergene Planning Connection](./connection.md) used to make an authenticated request to the Hypergene Planning REST API.                                                        |
| Dynamic connection | No       | Use this option if you need to use a connection created by the [Create Connection](./create-connection.md) action. Either **Connection** or **Dynamic connection** must be specified. |
| Configuration      | Yes      | Define the request as described below.                                                                                                                                                |
| Description        | No       | Additional notes or comments about the action or configuration.                                                                                                                       |

<br/>

## Returns

The return type is defined when configuring the action. Most templates return a strongly typed object (for example a list of dimensions or KPIs), which you can use directly — iterate it with a [For Each](../built-in/foreach.md) action, or convert a typed list to a `DataTable` with the [Convert](../built-in/convert.md) action. Templates for endpoints without a documented response schema return the raw JSON as a `string`.

To keep the HTTP status code and any errors together with the response, you can set the return type to [HttpResponse&lt;T&gt;](../../api-reference/built-in-types/http-response.md), for example `HttpResponse<string>`.

For raw JSON responses, store the response in a database or file storage, or use [Get JSON DataReader](../json/get-json-datareader.md) to flatten the JSON into a tabular format.

<br/>

## Execution ports

| Port     | Description                                                                                                                                                                                    |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Success  | Runs when the request completes without an error. When the response type is `HttpResponse<T>`, the HTTP status can still be unsuccessful — check `IsSuccess`, `StatusCode` and `ErrorContent`. |
| Error    | Runs when the request fails with an API error. The `apiException` variable exposes `Message`, `StatusCode`, `ResponseContent` and `InnerException`.                                            |
| Continue | Runs after the Success branch, or after a handled error. The response may be unset after a handled error.                                                                                      |

<br/>

## Configuration

### Defining a REST API Request

To define a request to the Hypergene Planning REST API, you can start from a template, or define it manually.
If you press the `New Request` button in the Configuration dialog, you can choose from a set of predefined request templates, organized in these groups:

| Group | Description                                                                                            |
| ----- | ------------------------------------------------------------------------------------------------------ |
| BI    | Read dimensions, dimension members and BI tables.                                                      |
| KPI   | Read KPIs, KPI groups, KPI facets, facet groups and value types, and update KPI values.                |
| Tasks | Read tasks and the task queue, add or remove tasks in the queue, and read the status of a queued task. |
| Other | Read the system status and the workflow task list.                                                     |

The template collection contains only a subset of the available APIs. If you cannot find a template for the request you want to make, define the request manually. Templates that return a known structure use a typed response; for endpoints without a documented response schema, the raw string is returned.

1. **Method**: Choose the appropriate HTTP method for your request:

   - `GET`: Retrieve data (e.g., get dimensions or KPIs).
   - `POST`: Create or update data, or perform an action (e.g., update KPI values or add a task to the queue).

2. **URI**: Specify the endpoint, relative to `https://{Customer URI}/hypergene/hg2/api`. The URI starts with the API version. For example:

   - `v1/bi/dimensions`: To read dimensions.
   - `v1/kpi/kpis`: To read KPIs.

3. **Headers**:

   - Authentication is automatically set up from the connection settings. The `Authorization` header from the connection always takes precedence over a header with the same name in the request.

4. **Parameters**: Add query or body parameters as required by the endpoint. Query parameters with an empty value are not sent.

5. **Response Type**: Use the default `HttpResponse<string>` to work with raw JSON data. For large datasets, this approach is recommended to reduce memory usage and improve performance.

<br/>

## Error handling

If the response type is [HttpResponse&lt;T&gt;](../../api-reference/built-in-types/http-response.md), the response object includes an `IsSuccess` property. If `IsSuccess` is false, the response object contains an `ErrorContent` property, which relays error messages from the API call.

For other response types, an unsuccessful HTTP status raises an error. The action also raises an error for invalid connection settings, or if the request URL exceeds 8100 characters — in that case, split multi-value parameters (such as KPI IDs) into smaller requests. These errors can terminate the Flow unless the `Error` port is connected or the action is wrapped in a [Try-Catch](../built-in/try-catch.md) block.

Cancellation and network or timeout failures are not routed to the `Error` port.

<br/>

## API Limits

If the API returns `429 Too Many Requests` for a `GET` request, the action delays and retries the request (up to three attempts in total). If the retry limit is reached, an error is returned.
