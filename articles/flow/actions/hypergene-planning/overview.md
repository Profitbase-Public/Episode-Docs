# Hypergene Planning overview

Flow includes built-in support for the Hypergene Planning REST API, letting you read data from a Hypergene Planning customer environment — dimensions and members, KPIs and KPI values, BI table facts, tasks and system status — as well as update KPI values and run tasks through the task queue.

To use any Hypergene Planning action, you first need a [Hypergene Planning connection](./connection.md) configured with the **Customer URI** and an **API key**. The same connection is reused across actions, or you can build one dynamically with [Create Hypergene Planning connection](./create-connection.md) when credentials live outside Flow.

<br/>

## Explore

#### Setting up the connection
Set up a static [Hypergene Planning connection](./connection.md) with the customer host name and API key, or use [Create Hypergene Planning connection](./create-connection.md) to build one at runtime — useful when credentials are stored in your own database and need to be selected based on flow parameters.

<br/>

#### Calling the Hypergene Planning API
Two actions cover the Hypergene Planning REST API, depending on whether the endpoint returns paginated data. [REST API Request](./rest-api-request.md) calls any Hypergene Planning endpoint — both for reading data (`GET`) and modifying it (`POST`). [REST API Request with paging](./paged-rest-api-request.md) handles paginated `GET` endpoints such as table facts and KPI values, fetching one page at a time with configurable **Start page** (default 0), **Items per page** (default 10000), and **Max page count** (default 1000). Both actions support starting from built-in request templates or defining requests manually, and both handle `429 Too Many Requests` rate limits automatically by delaying and retrying. For large data sets, the recommended pattern is to dump the raw JSON response into a data store and transform it afterwards.
