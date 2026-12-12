# Hypergene Planning REST API Request with paging

Use the Hypergene Planning REST API to retrieve paginated data.

The **REST API request with paging** action retrieves large, paginated datasets, such as BI table facts and KPI values. Pagination is managed automatically: the action fetches one page at a time and runs the **loop body** once for each complete response page, allowing you to focus on processing the data. Paged requests always use the `GET` method.

![Hypergene Planning REST API Paging](/images/flow/hypergene-planning-rest-api-paging.png)

**Example** ![Example](/images/strz.jpg)

In the example above, a **paginated REST API Request** is used to retrieve the facts of a BI table and insert them into an SQL Server table. The _Get table facts_ template returns each page as raw JSON. For each page, the JSON is converted using the [Get JSON DataReader](../json/get-json-datareader.md) action, and then inserted using the [SQL Server Insert](../sql-server/insert-data.md) action. The `Error` port logs any failure.

<br/>

## Properties

| Name                     | Required | Description                                                                                                                                                                                   |
| ------------------------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Title                    | No       | The title or name of the request.                                                                                                                                                             |
| Connection               | Yes      | The [Hypergene Planning Connection](./connection.md) used to make an authenticated request to the Hypergene Planning REST API.                                                                |
| Dynamic connection       | No       | Use this option if you need to use a connection created by the [Create Connection](./create-connection.md) action. Either **Connection** or **Dynamic connection** must be specified.         |
| Configuration            | Yes      | Specifies the `GET` request, including the URI, parameters and return type.                                                                                                                   |
| Start page               | No       | The first page to read (zero-based). Defaults to 0. Used for page-number paging only.                                                                                                         |
| Items per page           | No       | The number of items to retrieve per page. Defaults to 10000.                                                                                                                                  |
| Max page count           | No       | The maximum number of pages to fetch. Defaults to 1000.                                                                                                                                       |
| Page parameter name      | No       | The query parameter that carries the page number. Defaults to `page`.                                                                                                                         |
| Page size parameter name | No       | The query parameter that carries the page size. Defaults to `page_size`. The page and page size parameter names must be different.                                                            |
| Items property name      | No       | The response property that holds the items of a page. When empty, the response must be a JSON array, or an object with one of the properties `values`, `items`, `data`, `results` or `value`. |
| Description              | No       | Additional notes or comments about the action or configuration.                                                                                                                               |

<br/>

## Returns

The page variable (default name `page`) holds the complete response page in the configured type, and is only available inside the loop body. The type can be a custom data type set by the template (the _Get KPI values_ template returns a typed page with a `Values` list), or the raw JSON response (`string`, used by the _Get table facts_ template).

For typed pages, use the object directly — for example, convert `page.Values` to a `DataTable` with the [Convert](../built-in/convert.md) action. For raw JSON pages, we recommend dumping the page into a data store and using data transformation tools to convert it into a usable format. If the pages are relatively small, consider using [Get JSON DataReader](../json/get-json-datareader.md) to flatten the JSON into a tabular format, so you can process it as rows and columns, such as by inserting it directly into a SQL Server table.

<br/>

## Execution ports

| Port          | Description                                                                                                                                                                                                                               |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| For each page | Runs once for each response page, not once per item. All work using the page variable must run inside this branch.                                                                                                                        |
| Error         | Runs when fetching a page fails with an API error. The `apiException` variable exposes `Message`, `StatusCode`, `ResponseContent` and `InnerException`. Paging stops. Errors thrown by actions inside the loop body are not handled here. |
| Continue      | Runs once after paging completes, or after a handled error. The page variable is not available here.                                                                                                                                      |

<br/>

## How paging works

The paging scheme is detected from each response:

- **Next page URL**: if the response is a JSON object with a `next_page_url` property, the action follows that URL until it is null.
- **Page number**: otherwise, the action requests the pages in sequence using the page and page size query parameters, starting at **Start page**.

Paging stops when the response is empty or has no items, when a page contains fewer items than **Items per page** (page-number paging), or when **Max page count** is reached. The page and page size query parameters are set by the action — any value of the same name in the URI or query parameters is replaced.

<br/>

## Configuration

To define a request, you can start from a template, or define it manually.
If you press the `New Request` button in the Configuration dialog, you can choose from a set of predefined request templates for paged endpoints — **Get table facts** and **Get KPI values**. If you cannot find a template for the request you want to make, define the request manually.

1. **Method**: Always `GET`.

2. **URI**: Specify the collection endpoint, relative to `https://{Customer URI}/hypergene/hg2/api`, starting with the API version. For example:

   - `v1/bi/tables/{id}/facts`: To read the facts of a BI table.
   - `v1/kpi/values`: To read KPI values.

3. **Headers**:

   - Authentication is automatically set up from the connection settings.

4. **Parameters**: Add query parameters such as filters or column selections. Query parameters with an empty value are not sent.

5. **Response Type**: Use the default `string` to work with raw JSON data. For large datasets, this approach is recommended to reduce memory usage and improve performance.

<br/>

## Error handling

HTTP failures raise an error regardless of the response type, and stop paging without emitting a failed page. The action also raises an error if the paging options are invalid, if the response is not valid JSON, or if no items array can be found in the response (specify **Items property name** in that case).

These errors can terminate the Flow unless the `Error` port is connected or the action is wrapped in a [Try-Catch](../built-in/try-catch.md) block. Cancellation and network or timeout failures are not routed to the `Error` port.

<br/>

## API Limits

If the API returns `429 Too Many Requests`, the action delays and retries the request (up to three attempts in total). If the retry limit is reached, an error is returned.

<br/>

## Workflow Example

1. **Configure the Action**:

   - Select the **Get KPI values** template, or define the endpoint manually.
   - Add the required query parameters, such as `kpi`, `org`, `from` and `to`.

2. **Handle each page**:

   - Inside the loop body, store the page in a data store, or convert it for further processing.

3. **Handle errors**:
   - Connect the `Error` port to log or react to failures.
