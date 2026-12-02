# Energi.AI REST API Request

The **REST API Request** action allows you to interact with the [Energi.AI v3 REST API](https://api.stage.energi.ai/docs#/) to read or write data. You can retrieve information such as the companies you have access to, portfolios and their member companies, or emissions summaries, upload energy usage data as data points, or call other Energi.AI endpoints using HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).

The action sends a single request and returns a single response.

![Flow where Energi.AI REST API Request gets the accessible companies, and a second REST API Request gets the emissions summary for each company](/images/flow/energi-ai-rest-api-request.png)

**Example** ![Example](/images/strz.jpg)  
This flow gets the emissions summary for every company an API key has access to. **Create Energi.AI Connection** ([Create Energi.AI connection](./create-connection.md)) builds a connection from `environment` and `apiKey` and returns it as `connection`. **Energi.AI REST API Request** uses `connection` as its `dynamicConnection`, is created from the **Get accessible companies** template, and calls the `v3/company` endpoint at its `URI`. It returns the companies as `companies`. On **Success**, [For each](../built-in/foreach.md) iterates the companies in `items` and exposes the current company as `item`. For each company, **Get Energi.AI emissions summary** is created from the **Get company emissions summary** template. It uses the same `connection`, replaces `{companyId}` in its `URI` with the id of `item`, and returns the typed response as `summary`. Use this pattern when you need to fan out a request per parent record — here, one emissions summary per company.

<br/>

## Properties

| Name             | Required | Description                                             |
|------------------|----------|---------------------------------------------------------|
| Title  | No | The title or name of the request. |
| Connection | Yes | The [Energi.AI connection](./connection.md) used to make an authenticated request to the Energi.AI REST API. |
| Dynamic connection | No | Use this option if you need to use a connection created by the [Create Energi.AI connection](./create-connection.md) action. When this property is defined, Flow uses the `Dynamic connection` at runtime and `Connection` only at design time. |
| Configuration | Yes | Define configuration as described below. |
| Description | No | Additional notes or comments about the action or configuration. |

<br/>

## Returns

When you define a request manually, the default response type is [HttpResponse&lt;string&gt;](../../api-reference/built-in-types/http-response.md), which gives you:
- The raw JSON response body.
- Additional details such as the HTTP status code and any errors.

When you start from a template, the response type is set to an `HttpResponse<T>` with a typed Energi.AI response object, so you can access the fields in the response directly. Check `IsSuccess` before accessing `Content`. All fields in the typed response objects are nullable, so a field that is missing from the API response is `null` instead of causing an error. Check for `null` before you use a field, for example before you iterate a list such as `Periods`.

For further processing of larger responses, store the raw JSON response in a database or file storage, and use data transformation tools to convert it into the required format. For smaller responses, use the [Get JSON DataReader](../json/get-json-datareader.md) action to flatten the JSON to a tabular format.

<br/>

## Configuration

### Defining a REST API Request

To define a request to the Energi.AI REST API, you can start from a template, or define it manually.
If you press the `New Request` button in the Configuration dialog, you can choose from a set of predefined request templates. The templates are grouped as follows:

| Group | Templates |
|-------|-----------|
| Companies | Get accessible companies |
| Data points | Upload data points (maximum 500 records) |
| Emissions | Get company emissions summary |
| Portfolios | Get portfolios and member companies, Get portfolio emissions summary |

The emissions summary templates include the query parameters `from` and `to` (year and month, for example `2025-01`), `granularity` (for example `MONTH`), and `emissionsUnit` (for example `kg`), with example values you can change or replace with variables.

The **Upload data points** template sends a `POST` request with an example body. Each request can contain at most 500 data points, so split larger data sets into batches of 500 or fewer records, for example by using a loop.

If you cannot find a template for the request you want to make, refer to the [Energi.AI API documentation](https://api.stage.energi.ai/docs#/) and define the request manually. Which endpoints you can call depends on the scopes granted to your API key.

1. **Method**: Choose the appropriate HTTP method for your request.
   - `GET`: Retrieve data from Energi.AI (e.g., get companies or emissions summaries).
   - `POST`: Create new records (e.g., upload data points).
   - `PUT` / `PATCH`: Update existing records.
   - `DELETE`: Remove records.

2. **URI**: Specify the endpoint for your request, relative to the Energi.AI API address of the selected environment. The URI must start with `v3/`. For example:
   - `v3/company`: To read the companies the API key has access to.
   - `v3/company/{companyId}/emissions/summary`: To read the emissions summary for a company.

   Templates that contain placeholders such as `{companyId}` or `{portfolioId}` must have the placeholder replaced with a real value (or a variable) before the action runs. Requests to other hosts, or to paths outside `v3/`, are rejected.

3. **Headers**:
   - Authentication is automatically set up from the connection settings. You cannot override the `Authorization` or `Host` headers.
   - `Accept: application/json` is added automatically unless you set the header yourself.

4. **Parameters**: Add query parameters as required by the endpoint. Use variables or fixed values based on your workflow to customize the request.

5. **Body**: For `POST`, `PUT`, and `PATCH` requests, define the JSON payload sent to the API.

6. **Response Type**: Use the default `HttpResponse<string>` to work with raw JSON data, or keep the typed response selected by a template.

<br/>

## Execution outputs

| Port | Description |
|------|-------------|
| Success | Runs when the request completes without throwing. When the response type is [HttpResponse&lt;T&gt;](../../api-reference/built-in-types/http-response.md), this includes unsuccessful HTTP responses, so check `IsSuccess` before processing the content. |
| Error | Runs when the action raises an error, such as a missing API key, an invalid environment or URI, or an unsuccessful HTTP response with a response type other than `HttpResponse<T>`. The error details are available through the `apiException` variable (`Message`, `StatusCode`, `ResponseContent`, `InnerException`). |
| Continue | Runs after the Success or Error port has completed. |

<br/>

## Error handling

If the response from the Energi.AI request is of type [HttpResponse&lt;T&gt;](../../api-reference/built-in-types/http-response.md), the response object includes an `IsSuccess` property. If `IsSuccess` is false, the response object will contain an `ErrorContent` property, which relays error messages from the API call.

For other response types, and for configuration errors such as a missing API key or a URI that does not start with `v3/`, the action raises an error that could terminate the Flow unless the **Error** port is connected or the action is wrapped in a [Try-Catch](../built-in/try-catch.md) block. Cancellation and network failures are not handled by the **Error** port; use a [Try-Catch](../built-in/try-catch.md) block if you need to handle them.

<br/>

## API Limits

Energi.AI enforces rate limits to maintain stable server performance. If you exceed these limits, the API returns a `429 Too Many Requests` error.
For `GET` requests, the action handles this by waiting and retrying the request up to three times. The wait time follows the `Retry-After` header from the API when present, and is never longer than 30 seconds. If the request still fails, the `429` response is returned or an error is raised, as described in [Error handling](#error-handling). Requests using other methods are not retried.
