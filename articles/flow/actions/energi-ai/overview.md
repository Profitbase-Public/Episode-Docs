# Energi.AI overview

Flow includes built-in support for [Energi.AI](https://energi.ai/) through its v3 REST API. You can push energy usage data from a database, data platform, Excel file, or any other source supported by Flow into Energi.AI as data points — for example, reading electricity consumption from a SQL Server table and uploading it so emissions are calculated without manual entry. You can also read data out of Energi.AI, such as the companies you have access to, portfolios and their member companies, and emissions summaries for a company or portfolio.

To use the Energi.AI actions, you first need an [Energi.AI connection](./connection.md). Flow sends the API key with every request; you do not need to manage authentication headers yourself.

<br/>

## Explore

#### Setting up the connection
Set up a static [Energi.AI connection](./connection.md) by selecting the Energi.AI environment (**Staging** or **Production**) and entering an API key. Or use [Create Energi.AI connection](./create-connection.md) to build one at runtime — useful when API keys are stored in your own database and need to be selected based on flow parameters, for example when working with multiple Energi.AI accounts from the same flow.

<br/>

#### Calling the Energi.AI API
[REST API Request](./rest-api-request.md) calls any Energi.AI v3 endpoint and returns a single response — both for reading data (`GET`) and for writing it (`POST`, `PUT`, `PATCH`, `DELETE`). You can start from built-in request templates for common endpoints, such as getting accessible companies, uploading data points, or getting emissions summaries, or define the request manually. The action handles `429 Too Many Requests` rate limits automatically for `GET` requests by delaying and retrying, and exposes **Success** and **Error** ports so you can handle a failed call in the Flow itself.
