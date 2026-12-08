# Hypergene Planning connection

To use Hypergene Planning actions in **Hypergene Flow**, you need to select an **existing connection** or create a new one.

<br/>

The connection authorizes Flow to call the Hypergene Planning REST API of a customer environment on your behalf. Requests are sent to `https://{Customer URI}/hypergene/hg2/api`, with the API key in the `Authorization` header. The API key is only ever sent to the host specified by the connection.

<br/>

## Connection properties

| Name            | Required | Description                                                                                                                                                  |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Connection Name | Yes      | A user-defined name for this connection.                                                                                                                     |
| Customer URI    | Yes      | The host name of the customer environment. Enter the host name only — no scheme (`https://`) and no path. |
| API key         | Yes      | The API key issued for the customer environment. Enter it with or without the `Bearer` prefix; it is sent as entered.                                        |

![Hypergene Planning Connection](/images/flow/hypergene-planning-connection.png)

<br/>

Both properties support workspace variables, so the same flow can run against different customer environments. The API key is stored as a protected secret.

Select **Test connection** to verify that the connection settings are complete and valid before saving.

<br/>

> [!NOTE]
> A [Dynamic Connection](./create-connection.md) can be used to override the default connection during flow execution.  
> This is useful when connecting to different customer environments programmatically or pulling credentials from external sources at runtime.

<br/>

## Related documentation

- [Create dynamic Hypergene Planning connection](./create-connection.md)
- [REST API Request](./rest-api-request.md)
- [REST API Request with paging](./paged-rest-api-request.md)
