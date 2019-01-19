## Here's how to make a request!
Follow this simple step by step of how to make a request for cryptocurrency server. In this example, we'll check the Bitfinex' server status.

***

 _Note: assumming T = Generic Type_

_Note: assumming the following order: `VariableType VariableName`_

The basis function of any request is `Task<CallResult<T>> ExecuteRequest<T>`, located in `BaseExchange.RestClient` at `RestClient.cs`.

This function returns a `CallResult<T>`(`BaseExchange.Objects` at `CallResult.cs`), wich contains:

* `T Data`: corresponds to the data returned by the `ExecuteRequest`, in other words, the data who you requested and that server responded;

* `Error Error`: corresponds to an error, and will appears only when an error is returned by the server;

* `bool Success`: corresponds to the success/failure of the request, and only will be true if `Error = false`;

This function parameters are:

* `Uri uri`: here, you input the link to the server's api who you want to request data;
* `string method (default val is "GET")`: here, you input the request's method (`GET` or `SET`), though obviously, we'll mantain as `GET`;
* `Dictionary<string, object> parameters (default val is null)`: here, you input the request parameters;