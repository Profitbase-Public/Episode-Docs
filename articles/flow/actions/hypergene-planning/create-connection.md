# Create Hypergene Planning connection

This action creates a connection for Hypergene Planning and is intended for dynamically connecting to different customer environments based on parameters or conditions during the execution of a Flow.

A _Dynamic Connection_ overrides the _Connection_ during Flow execution.

If you store the customer URI and API key outside Flow (for example in your own Azure SQL or PostgreSQL database), use this action to _dynamically_ create a connection. The connection returned from the action must then be used as the input to the `Dynamic connection` property of a Hypergene Planning request action.

![Create Hypergene Planning connection](/images/flow/hypergene-planning-create-connection.png)

**Example** ![Example](/images/strz.jpg)

In the example above, the customer URI and API key are read from your own database. The **Create Hypergene Planning connection** action uses them to create a connection, which is then passed to the `Dynamic connection` property of a [REST API Request](./rest-api-request.md) action. The request is sent to the customer environment selected at runtime.

<br/>

## Properties

| Name         | Required | Description                                                                                                      |
| ------------ | -------- | ---------------------------------------------------------------------------------------------------------------- |
| Title        | No       | The title or name of the action.                                                                                 |
| Customer URI | Yes      | The host name of the customer environment. No scheme or path.                                                    |
| API key      | Yes      | The API key for the customer environment, with or without the `Bearer` prefix.                                   |
| Description  | No       | Additional notes or comments about the action.                                                                   |

<br/>

## Returns

A Hypergene Planning connection (`connection`), to be used as the `Dynamic connection` input of the [REST API Request](./rest-api-request.md) and [REST API Request with paging](./paged-rest-api-request.md) actions.
