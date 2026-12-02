# Create Energi.AI connection

This action creates a connection for Energi.AI and is intended for dynamically connecting to different Energi.AI accounts or environments based on parameters or conditions during the execution of a Flow.

If you store the API keys outside Flow (for example, in your own Azure SQL or PostgreSQL database), use this action to *dynamically* create a connection. The connection returned from the action can be used as the input to the `Dynamic connection` property of the [REST API Request](./rest-api-request.md) action. When set, the `Dynamic connection` overrides the action's `Connection` during Flow execution.

The action only creates the connection configuration. It does not call the Energi.AI API, so an invalid API key is first reported when the connection is used by a [REST API Request](./rest-api-request.md).

<br/>

<!-- TODO (phase 2): add screenshot of the Create Energi.AI connection action -->

<br/>

## Properties

| Name                     | Required | Description                                                     |
|--------------------------|----------|-----------------------------------------------------------------|
| Title                    | No | The title of the action. |
| Energi.AI environment    | Yes | The Energi.AI environment to connect to: **Staging** (`https://api.stage.energi.ai`, the default) or **Production** (`https://api.energi.ai`). Select an environment from the list, or enter a variable that resolves to one of these two addresses. |
| API key                  | Yes | The Energi.AI API key. The key must not contain whitespace. Use a secret workspace variable, or a value read from a secure source earlier in the Flow. |
| Connection variable name | Yes | The name of the variable you can use to reference the connection in other actions — for example, as the **Dynamic connection** of the [REST API Request](./rest-api-request.md) action. |
| Description              | No | Additional notes or comments about the action or configuration. |

The connection is returned on the **connection** output port. The connection contains the API key, so do not log it or write it to a data store.

<br/>

## Creating an API key

You create API keys in Energi.AI. See the [Energi.AI API documentation](https://api.stage.energi.ai/docs#/) for how to get an API key and which scopes it needs. Staging and production are separate environments, so an API key created for one does not work for the other.
