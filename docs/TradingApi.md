# fireblocks.TradingApi

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_order**](TradingApi.md#create_order) | **POST** /trading/orders | Create an order
[**create_quote**](TradingApi.md#create_quote) | **POST** /trading/quotes | Create a quote
[**fetch_all_offers**](TradingApi.md#fetch_all_offers) | **POST** /trading/offers | Get all offers
[**fetch_rates**](TradingApi.md#fetch_rates) | **POST** /trading/rates | Get rates
[**get_order**](TradingApi.md#get_order) | **GET** /trading/orders/{orderId} | Get order details
[**get_order_requirements**](TradingApi.md#get_order_requirements) | **GET** /trading/orders/{orderId}/requirement | Get order requirement details for an order
[**get_orders**](TradingApi.md#get_orders) | **GET** /trading/orders | Get orders
[**get_trading_pairs**](TradingApi.md#get_trading_pairs) | **GET** /trading/pairs | Get trading pairs
[**get_trading_provider_by_id**](TradingApi.md#get_trading_provider_by_id) | **GET** /trading/providers/{providerId} | Get trading provider by ID
[**get_trading_providers**](TradingApi.md#get_trading_providers) | **GET** /trading/providers | Get providers
[**submit_order_requirements**](TradingApi.md#submit_order_requirements) | **POST** /trading/orders/{orderId}/requirement/data | Submit a response to an order requirement
[**upload_order_requirement_file**](TradingApi.md#upload_order_requirement_file) | **POST** /trading/orders/{orderId}/requirement/file | Upload a file for an order requirement


# **create_order**
> OrderDetails create_order(create_order_request, idempotency_key=idempotency_key)

Create an order

Create an order to buy or sell an asset. If no source is given, an external source will be use.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Editor.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.create_order_request import CreateOrderRequest
from fireblocks.models.order_details import OrderDetails
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    create_order_request = fireblocks.CreateOrderRequest() # CreateOrderRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Create an order
        api_response = fireblocks.trading.create_order(create_order_request, idempotency_key=idempotency_key).result()
        print("The response of TradingApi->create_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->create_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_order_request** | [**CreateOrderRequest**](CreateOrderRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**OrderDetails**](OrderDetails.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Order creation response |  * X-Request-ID -  <br>  |
**400** | Bad request: invalid input parameters, malformed request body, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_quote**
> QuotesResponse create_quote(create_quote, idempotency_key=idempotency_key)

Create a quote

Generate a time-limited quote for asset conversion, providing exchange rate and amount calculations.

If `side` is omitted it defaults to `SELL`. Use `side: BOTH` to get quotes for each side the provider supports in a single call; providers that support only one side return that side only. Every returned quote carries a concrete `BUY` or `SELL` side, never `BOTH`.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Editor.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.create_quote import CreateQuote
from fireblocks.models.quotes_response import QuotesResponse
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    create_quote = fireblocks.CreateQuote() # CreateQuote | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Create a quote
        api_response = fireblocks.trading.create_quote(create_quote, idempotency_key=idempotency_key).result()
        print("The response of TradingApi->create_quote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->create_quote: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_quote** | [**CreateQuote**](CreateQuote.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**QuotesResponse**](QuotesResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Quote created |  * X-Request-ID -  <br>  |
**400** | Bad request: invalid input parameters, malformed request body, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_all_offers**
> OffersResponse fetch_all_offers(create_offers_request, idempotency_key=idempotency_key)

Get all offers

Retrieve all available offers across the workspace for a given asset pair.
Always operates in open scope — no provider or account selection required.
Returns a mix of indicative rates and committed quotes as applicable per provider.

If `side` is omitted it defaults to `SELL`. Use `side: BOTH` to get offers for each side the provider supports in a single call; providers that support only one side return that side only. Every returned offer carries a concrete `BUY` or `SELL` side, never `BOTH`.

If no slippageBps is provided, it defaults to 50 bps (0.5%).
Slippage and settlement configuration do not affect the returned rate.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Editor.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.create_offers_request import CreateOffersRequest
from fireblocks.models.offers_response import OffersResponse
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    create_offers_request = fireblocks.CreateOffersRequest() # CreateOffersRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Get all offers
        api_response = fireblocks.trading.fetch_all_offers(create_offers_request, idempotency_key=idempotency_key).result()
        print("The response of TradingApi->fetch_all_offers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->fetch_all_offers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_offers_request** | [**CreateOffersRequest**](CreateOffersRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**OffersResponse**](OffersResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Offers response |  * X-Request-ID -  <br>  |
**400** | Bad request: invalid input parameters, malformed request body, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_rates**
> RatesResponse fetch_rates(rates_request, idempotency_key=idempotency_key)

Get rates

Retrieve indicative exchange rate from specified providers for a given asset pair.
Rates are non-executable price signals intended for discovery and display purposes.

If `side` is omitted it defaults to `SELL`. Use `side: BOTH` to get rates for each side the provider supports in a single call; providers that support only one side return that side only. Every returned rate carries a concrete `BUY` or `SELL` side, never `BOTH`.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.rates_request import RatesRequest
from fireblocks.models.rates_response import RatesResponse
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    rates_request = fireblocks.RatesRequest() # RatesRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Get rates
        api_response = fireblocks.trading.fetch_rates(rates_request, idempotency_key=idempotency_key).result()
        print("The response of TradingApi->fetch_rates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->fetch_rates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rates_request** | [**RatesRequest**](RatesRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**RatesResponse**](RatesResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Rate response |  * X-Request-ID -  <br>  |
**400** | Bad request: invalid input parameters, malformed request body, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_order**
> OrderDetails get_order(order_id)

Get order details

Retrieve detailed information about a specific order by its ID.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.order_details import OrderDetails
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    order_id = 'order_id_example' # str | The ID of the order to fetch.

    try:
        # Get order details
        api_response = fireblocks.trading.get_order(order_id).result()
        print("The response of TradingApi->get_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->get_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| The ID of the order to fetch. | 

### Return type

[**OrderDetails**](OrderDetails.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Order response |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**404** | Not found: requested resource does not exist (e.g., order). |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_order_requirements**
> OrderRequirementDetails get_order_requirements(order_id)

Get order requirement details for an order

Fetch order requirement details for an order that is in `AWAITING_INFORMATION` status.

The response includes `requirementId` and `dueBy` metadata, a
`requiredData` JSON Schema (Draft-7) describing the shape of the `data` object expected on
`POST /trading/orders/{orderId}/requirement/data`, and `requiredFiles` descriptors for any files the
provider requires (uploaded via `POST /trading/orders/{orderId}/requirement/file`).

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.order_requirement_details import OrderRequirementDetails
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    order_id = 'order_id_example' # str | The ID of the order for which the order requirement is issued.

    try:
        # Get order requirement details for an order
        api_response = fireblocks.trading.get_order_requirements(order_id).result()
        print("The response of TradingApi->get_order_requirements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->get_order_requirements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| The ID of the order for which the order requirement is issued. | 

### Return type

[**OrderRequirementDetails**](OrderRequirementDetails.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Order requirement details |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**404** | Not found: the order does not exist. |  * X-Request-ID -  <br>  |
**409** | Conflict: the order exists but does not have an active order requirement (e.g., the order is not in &#x60;AWAITING_INFORMATION&#x60;). |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_orders**
> GetOrdersResponse get_orders(page_size, page_cursor=page_cursor, order=order, account_id=account_id, provider_id=provider_id, statuses=statuses, start_time=start_time, end_time=end_time, asset_conversion_type=asset_conversion_type)

Get orders

Retrieve a paginated list of orders with optional filtering by account, provider, status, and time range.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.get_orders_response import GetOrdersResponse
from fireblocks.models.order_status import OrderStatus
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    page_size = 56 # int | pageSize for pagination.
    page_cursor = 'page_cursor_example' # str |  (optional)
    order = DESC # str | ASC / DESC ordering (default DESC) (optional) (default to DESC)
    account_id = ['account_id_example'] # List[str] | Filter by accountId. (optional)
    provider_id = ['provider_id_example'] # List[str] | Filter by providerId. (optional)
    statuses = [fireblocks.OrderStatus()] # List[OrderStatus] | Filter by order status. (optional)
    start_time = 56 # int |  (optional)
    end_time = 56 # int |  (optional)
    asset_conversion_type = 'asset_conversion_type_example' # str |  (optional)

    try:
        # Get orders
        api_response = fireblocks.trading.get_orders(page_size, page_cursor=page_cursor, order=order, account_id=account_id, provider_id=provider_id, statuses=statuses, start_time=start_time, end_time=end_time, asset_conversion_type=asset_conversion_type).result()
        print("The response of TradingApi->get_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->get_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| pageSize for pagination. | 
 **page_cursor** | **str**|  | [optional] 
 **order** | **str**| ASC / DESC ordering (default DESC) | [optional] [default to DESC]
 **account_id** | [**List[str]**](str.md)| Filter by accountId. | [optional] 
 **provider_id** | [**List[str]**](str.md)| Filter by providerId. | [optional] 
 **statuses** | [**List[OrderStatus]**](OrderStatus.md)| Filter by order status. | [optional] 
 **start_time** | **int**|  | [optional] 
 **end_time** | **int**|  | [optional] 
 **asset_conversion_type** | **str**|  | [optional] 

### Return type

[**GetOrdersResponse**](GetOrdersResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Orders response |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trading_pairs**
> TradingPairsListPage get_trading_pairs(base_asset=base_asset, quote_asset=quote_asset, base_chain=base_chain, quote_chain=quote_chain, base_symbol=base_symbol, quote_symbol=quote_symbol, base_rail=base_rail, quote_rail=quote_rail, side=side, trade_class=trade_class, provider_id=provider_id, account_id=account_id, prefunded=prefunded, min=min, max=max, aggregate_by=aggregate_by, page_size=page_size, page_cursor=page_cursor)

Get trading pairs

Retrieve the base/quote trading pairs supported by the tenant's trading providers. All filters are optional and combined with AND.

A provider can return several rows for one pair, one per side and per connected account, each with its own `tradeClass`. Rows may use the wildcard `*` asset ID or the `BOTH` side and are returned unexpanded (see the `baseAsset`, `side` and `baseChain` filters for how they match).

**Examples**
  - Which providers support ETH/USDC: `?baseAsset=ETH&quoteAsset=USDC`. Add `providerId` to check one provider; an empty `data` array means it does not support the pair.
  - All pairs of one account: `?providerId=ACME&accountId=<ACCOUNT_ID>`. Page through large results with `pageSize` and `pageCursor`.
  - Everything you can buy with euro: `?baseAsset=EUR&tradeClass=ON_RAMP`.
  - Symbol pairs for OTC across all accounts: `?tradeClass=OTC&aggregateBy=PROVIDER&aggregateBy=BASE_ASSET&aggregateBy=QUOTE_ASSET`.
  - Accounts supporting a symbol pair: `?tradeClass=OTC&baseSymbol=BTC&quoteSymbol=USD`.

**Aggregation:** `aggregateBy` collapses rows into one entry per distinct pair. On an aggregated field the response value is `~` ("some") when the group spans more than one distinct value, and the real value when it spans exactly one. `~` is output-only and is never a valid filter value.

**Endpoint Permission:** Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).


### Example


```python
from fireblocks.models.trade_class import TradeClass
from fireblocks.models.trading_pair_aggregation import TradingPairAggregation
from fireblocks.models.trading_pair_side import TradingPairSide
from fireblocks.models.trading_pairs_list_page import TradingPairsListPage
from fireblocks.models.transfer_rail import TransferRail
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    base_asset = 'base_asset_example' # str | Filter by base asset ID. Also matches `*` rows on the chain of this asset. (optional)
    quote_asset = 'quote_asset_example' # str | Filter by quote asset ID. Also matches `*` rows on the chain of this asset. (optional)
    base_chain = 'base_chain_example' # str | Filter by base asset blockchain `legacyId` (e.g. `ETH`, `BASECHAIN_ETH`, `SOL`). Matches both concrete-asset rows and `*` rows on that chain. (optional)
    quote_chain = 'quote_chain_example' # str | Filter by quote asset blockchain `legacyId` (e.g. `ETH`, `BASECHAIN_ETH`, `SOL`). Matches both concrete-asset rows and `*` rows on that chain. (optional)
    base_symbol = 'base_symbol_example' # str | Filter by base asset display symbol (exact match, case-sensitive). `~` and `*` are not valid filter values. (optional)
    quote_symbol = 'quote_symbol_example' # str | Filter by quote asset display symbol (exact match, case-sensitive). `~` and `*` are not valid filter values. (optional)
    base_rail = fireblocks.TransferRail() # TransferRail | Filter by base asset transfer rail. (optional)
    quote_rail = fireblocks.TransferRail() # TransferRail | Filter by quote asset transfer rail. (optional)
    side = fireblocks.TradingPairSide() # TradingPairSide | Filter by trading side. `BUY` or `SELL` also matches rows whose side is `BOTH`; `BOTH` matches rows of any side. (optional)
    trade_class = fireblocks.TradeClass() # TradeClass | Filter by trade class. (optional)
    provider_id = ['provider_id_example'] # List[str] | Filter by provider ID. Repeat the parameter to match any of several providers, up to 50. (optional)
    account_id = ['account_id_example'] # List[str] | Filter by connected account ID. Repeat the parameter to match any of several accounts, up to 50. (optional)
    prefunded = True # bool | Filter by whether the pair requires prefunding. (optional)
    min = 'min_example' # str | An order-size filter, not a bound on the result. Only returns pairs whose own `min` field (the smallest base-asset amount the pair accepts) is at most this value, i.e. pairs that can serve an order of this size. For example, `min=10` returns pairs with a `min` of 10 or less. (optional)
    max = 'max_example' # str | An order-size filter, not a bound on the result. Only returns pairs whose own `max` field (the largest base-asset amount the pair accepts) is at least this value. For example, `max=1000` returns pairs with a `max` of 1000 or more. (optional)
    aggregate_by = [fireblocks.TradingPairAggregation()] # List[TradingPairAggregation] | Collapse results into one entry per distinct pair along the given dimensions. Repeat the parameter to combine dimensions. See `TradingPairAggregation`. The returned cursor is bound to the aggregation mode; a cursor used with a different `aggregateBy` is rejected. (optional)
    page_size = 100 # int | Page size for pagination. (optional) (default to 100)
    page_cursor = 'page_cursor_example' # str | Page cursor for pagination. (optional)

    try:
        # Get trading pairs
        api_response = fireblocks.trading.get_trading_pairs(base_asset=base_asset, quote_asset=quote_asset, base_chain=base_chain, quote_chain=quote_chain, base_symbol=base_symbol, quote_symbol=quote_symbol, base_rail=base_rail, quote_rail=quote_rail, side=side, trade_class=trade_class, provider_id=provider_id, account_id=account_id, prefunded=prefunded, min=min, max=max, aggregate_by=aggregate_by, page_size=page_size, page_cursor=page_cursor).result()
        print("The response of TradingApi->get_trading_pairs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->get_trading_pairs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **base_asset** | **str**| Filter by base asset ID. Also matches &#x60;*&#x60; rows on the chain of this asset. | [optional] 
 **quote_asset** | **str**| Filter by quote asset ID. Also matches &#x60;*&#x60; rows on the chain of this asset. | [optional] 
 **base_chain** | **str**| Filter by base asset blockchain &#x60;legacyId&#x60; (e.g. &#x60;ETH&#x60;, &#x60;BASECHAIN_ETH&#x60;, &#x60;SOL&#x60;). Matches both concrete-asset rows and &#x60;*&#x60; rows on that chain. | [optional] 
 **quote_chain** | **str**| Filter by quote asset blockchain &#x60;legacyId&#x60; (e.g. &#x60;ETH&#x60;, &#x60;BASECHAIN_ETH&#x60;, &#x60;SOL&#x60;). Matches both concrete-asset rows and &#x60;*&#x60; rows on that chain. | [optional] 
 **base_symbol** | **str**| Filter by base asset display symbol (exact match, case-sensitive). &#x60;~&#x60; and &#x60;*&#x60; are not valid filter values. | [optional] 
 **quote_symbol** | **str**| Filter by quote asset display symbol (exact match, case-sensitive). &#x60;~&#x60; and &#x60;*&#x60; are not valid filter values. | [optional] 
 **base_rail** | [**TransferRail**](.md)| Filter by base asset transfer rail. | [optional] 
 **quote_rail** | [**TransferRail**](.md)| Filter by quote asset transfer rail. | [optional] 
 **side** | [**TradingPairSide**](.md)| Filter by trading side. &#x60;BUY&#x60; or &#x60;SELL&#x60; also matches rows whose side is &#x60;BOTH&#x60;; &#x60;BOTH&#x60; matches rows of any side. | [optional] 
 **trade_class** | [**TradeClass**](.md)| Filter by trade class. | [optional] 
 **provider_id** | [**List[str]**](str.md)| Filter by provider ID. Repeat the parameter to match any of several providers, up to 50. | [optional] 
 **account_id** | [**List[str]**](str.md)| Filter by connected account ID. Repeat the parameter to match any of several accounts, up to 50. | [optional] 
 **prefunded** | **bool**| Filter by whether the pair requires prefunding. | [optional] 
 **min** | **str**| An order-size filter, not a bound on the result. Only returns pairs whose own &#x60;min&#x60; field (the smallest base-asset amount the pair accepts) is at most this value, i.e. pairs that can serve an order of this size. For example, &#x60;min&#x3D;10&#x60; returns pairs with a &#x60;min&#x60; of 10 or less. | [optional] 
 **max** | **str**| An order-size filter, not a bound on the result. Only returns pairs whose own &#x60;max&#x60; field (the largest base-asset amount the pair accepts) is at least this value. For example, &#x60;max&#x3D;1000&#x60; returns pairs with a &#x60;max&#x60; of 1000 or more. | [optional] 
 **aggregate_by** | [**List[TradingPairAggregation]**](TradingPairAggregation.md)| Collapse results into one entry per distinct pair along the given dimensions. Repeat the parameter to combine dimensions. See &#x60;TradingPairAggregation&#x60;. The returned cursor is bound to the aggregation mode; a cursor used with a different &#x60;aggregateBy&#x60; is rejected. | [optional] 
 **page_size** | **int**| Page size for pagination. | [optional] [default to 100]
 **page_cursor** | **str**| Page cursor for pagination. | [optional] 

### Return type

[**TradingPairsListPage**](TradingPairsListPage.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Trading pairs response |  * X-Request-ID -  <br>  |
**400** | Bad request: invalid input parameters, malformed request body, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trading_provider_by_id**
> TradingProvider get_trading_provider_by_id(provider_id)

Get trading provider by ID

Retrieve a single provider by ID.

**Endpoint Permission:** Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).


### Example


```python
from fireblocks.models.trading_provider import TradingProvider
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    provider_id = 'provider_id_example' # str | The unique identifier of the provider.

    try:
        # Get trading provider by ID
        api_response = fireblocks.trading.get_trading_provider_by_id(provider_id).result()
        print("The response of TradingApi->get_trading_provider_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->get_trading_provider_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider_id** | **str**| The unique identifier of the provider. | 

### Return type

[**TradingProvider**](TradingProvider.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Single provider details. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden - insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**404** | Provider not found. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded - slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trading_providers**
> ProvidersListResponse get_trading_providers(page_size=page_size, page_cursor=page_cursor)

Get providers

Retrieve a list of all available external providers supporting trading activities through the platform.

**Endpoint Permission:** Owner, Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).


### Example


```python
from fireblocks.models.providers_list_response import ProvidersListResponse
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    page_size = 20 # int | Page size for pagination. (optional) (default to 20)
    page_cursor = 'page_cursor_example' # str | Page cursor for pagination. (optional)

    try:
        # Get providers
        api_response = fireblocks.trading.get_trading_providers(page_size=page_size, page_cursor=page_cursor).result()
        print("The response of TradingApi->get_trading_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TradingApi->get_trading_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| Page size for pagination. | [optional] [default to 20]
 **page_cursor** | **str**| Page cursor for pagination. | [optional] 

### Return type

[**ProvidersListResponse**](ProvidersListResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Providers response |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_order_requirements**
> submit_order_requirements(order_id, submit_order_requirement_request, idempotency_key=idempotency_key)

Submit a response to an order requirement

Submit the user's textual response to an order requirement on an order that is in `AWAITING_INFORMATION` status.

The request body carries `data` — a free-form object conforming to the `requiredData` JSON Schema
returned by the GET endpoint. Any required files are uploaded separately via
`POST /trading/orders/{orderId}/requirement/file`.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Editor.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.models.submit_order_requirement_request import SubmitOrderRequirementRequest
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    order_id = 'order_id_example' # str | The ID of the order to submit the order requirement response for.
    submit_order_requirement_request = fireblocks.SubmitOrderRequirementRequest() # SubmitOrderRequirementRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Submit a response to an order requirement
        fireblocks.trading.submit_order_requirements(order_id, submit_order_requirement_request, idempotency_key=idempotency_key).result()
    except Exception as e:
        print("Exception when calling TradingApi->submit_order_requirements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| The ID of the order to submit the order requirement response for. | 
 **submit_order_requirement_request** | [**SubmitOrderRequirementRequest**](SubmitOrderRequirementRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Order requirement submission accepted for processing. |  * X-Request-ID -  <br>  |
**400** | Bad request: invalid input parameters, malformed request body, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**404** | Not found: the order does not exist. |  * X-Request-ID -  <br>  |
**409** | Conflict: the order exists but does not have an active order requirement (e.g., the order is not in &#x60;AWAITING_INFORMATION&#x60;). |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_order_requirement_file**
> upload_order_requirement_file(order_id, file_key, file, idempotency_key=idempotency_key)

Upload a file for an order requirement

Upload a single file (multipart/form-data) in response to an order requirement on an order that is in
`AWAITING_INFORMATION` status. Call this endpoint once per required file.

Send `fileKey` (matching a `fileKey` from `requiredFiles` on the GET response) and the binary `file`. Its type
must be one of the supported file formats. Fireblocks encrypts each file and uploads it individually to the
underlying provider. The textual response is submitted separately via
`POST /trading/orders/{orderId}/requirement/data`.

Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Editor.

For detailed information about error codes and troubleshooting, please refer to our [API Error Codes documentation](https://developers.fireblocks.com/reference/api-error-codes).

### Example


```python
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.exceptions import ApiException
from fireblocks.base_path import BasePath

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)


# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    order_id = 'order_id_example' # str | The ID of the order to upload the order requirement file for.
    file_key = 'file_key_example' # str | Identifier of the required file this upload satisfies. Must match a `fileKey` from `requiredFiles` on the GET response.
    file = None # bytearray | The binary file content. The file's type must be one of the supported OrderRequirementAllowedFileType values; the file name and type are derived from the uploaded part.
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Upload a file for an order requirement
        fireblocks.trading.upload_order_requirement_file(order_id, file_key, file, idempotency_key=idempotency_key).result()
    except Exception as e:
        print("Exception when calling TradingApi->upload_order_requirement_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| The ID of the order to upload the order requirement file for. | 
 **file_key** | **str**| Identifier of the required file this upload satisfies. Must match a &#x60;fileKey&#x60; from &#x60;requiredFiles&#x60; on the GET response. | 
 **file** | **bytearray**| The binary file content. The file&#39;s type must be one of the supported OrderRequirementAllowedFileType values; the file name and type are derived from the uploaded part. | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | File accepted for processing. |  * X-Request-ID -  <br>  |
**400** | Bad request: unsupported file type, missing fileKey, malformed request, or validation failure. |  * X-Request-ID -  <br>  |
**401** | Unauthorized. Missing / invalid JWT token in Authorization header. |  * X-Request-ID -  <br>  |
**403** | Forbidden: insufficient permissions, disabled feature, or restricted access. |  * X-Request-ID -  <br>  |
**404** | Not found: the order does not exist. |  * X-Request-ID -  <br>  |
**409** | Conflict: the order exists but does not have an active order requirement (e.g., the order is not in &#x60;AWAITING_INFORMATION&#x60;). |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**5XX** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

