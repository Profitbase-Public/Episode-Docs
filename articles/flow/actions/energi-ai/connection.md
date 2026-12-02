# Connecting to Energi.AI

When adding an Energi.AI connection, select an **existing connection** or create a new one.

Energi.AI uses API key authentication. Flow sends the API key as a bearer token in the `Authorization` header of every request, so you do not need to add authentication headers yourself.

<!-- TODO (phase 2): add screenshot of the Energi.AI connection editor -->

<br/>

## Connection properties

| Name                 | Required | Description    |
|----------------------|----------|----------------|
| Name                 | Yes | Name of the connection object. |
| Energi.AI environment | Yes | The Energi.AI environment to connect to: **Staging** (`https://api.stage.energi.ai`, the default) or **Production** (`https://api.energi.ai`). You can also enter a workspace variable, for example to use Staging in development and Production in the production environment. The value must resolve to one of these two addresses. |
| API key              | Yes | The Energi.AI API key. The key must not contain whitespace. |

Use the **Test connection** button to verify that the API key works. The test calls the company list endpoint (`v3/company`), so the API key must have the `company:read` scope and access to at least one company.

<br/>

## Creating an API key

You create API keys in Energi.AI. See the [Energi.AI API documentation](https://api.stage.energi.ai/docs#/) for how to get an API key and which scopes it needs. Make sure the key has the scopes required by the endpoints you plan to call, for example read access to companies and emissions, or write access to data points.

Staging and production are separate environments, so an API key created for one does not work for the other.

<br/>

## Edit an Energi.AI connection

To edit an existing Energi.AI connection, go to `Resources` -> `Workspace Objects` in the Designer application top bar, and locate the connection.  
Read more about Workspace Objects [here](../../workspaces/workspace-objects.md).

<br/>

> [!NOTE]
> A [Dynamic Connection](./create-connection.md) can replace the default connection described here.
