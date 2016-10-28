## Authentication and Authorization
HTTP triggered functions support API key based athentication, where the API key is passed in one of the following ways:
- **Query string**: The key is passed as a query string parameter named `code` (e.g. <code>https://&lt;yourapp&gt;.azurewebsites.net/api/&lt;funcname&gt;?<b>code=&lt;your api key&gt;</b></code>)
- **Request header**: Alternatively, you can pass your API key in a request header named `x-functions-key`