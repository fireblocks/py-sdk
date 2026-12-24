# fireblocks.InvestApi

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_invest_eligibility**](InvestApi.md#get_invest_eligibility) | **GET** /invest/eligibility | Get list of invest eligibility verdicts
[**get_invest_position**](InvestApi.md#get_invest_position) | **GET** /invest/positions/{positionId} | Get an invest position
[**get_invest_positions**](InvestApi.md#get_invest_positions) | **GET** /invest/positions | Get list of invest positions
[**get_invest_product**](InvestApi.md#get_invest_product) | **GET** /invest/products/{productId} | Get an invest product
[**get_invest_product_nav**](InvestApi.md#get_invest_product_nav) | **GET** /invest/products/{productId}/nav | Get the latest net asset value of an invest product
[**get_invest_products**](InvestApi.md#get_invest_products) | **GET** /invest/products | Get list of invest products
[**get_invest_providers**](InvestApi.md#get_invest_providers) | **GET** /invest/providers | Get list of invest providers


# **get_invest_eligibility**
> InvestGetEligibilityResponse get_invest_eligibility(page_cursor=page_cursor, page_size=page_size, product_id=product_id, vault_address=vault_address, base_asset_id=base_asset_id, granularity=granularity)

Get list of invest eligibility verdicts

Returns the cached verdicts on whether the workspace, or a vault account, can hold a product. The verdicts are not refreshed by this call.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_eligibility_granularity import InvestEligibilityGranularity
from fireblocks.models.invest_get_eligibility_response import InvestGetEligibilityResponse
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
    page_cursor = 'page_cursor_example' # str | Opaque cursor from `next` or `prev` in a previous response. Keep the same filters when paging. (optional)
    page_size = 100 # int | Maximum number of verdicts to return per page. (optional) (default to 100)
    product_id = 'product_id_example' # str | Only verdicts for this product. (optional)
    vault_address = 'vault_address_example' # str | Only verdicts for this vault address. (optional)
    base_asset_id = 'base_asset_id_example' # str | Only verdicts checked on this chain. (optional)
    granularity = fireblocks.InvestEligibilityGranularity() # InvestEligibilityGranularity | Only verdicts of this granularity. (optional)

    try:
        # Get list of invest eligibility verdicts
        api_response = fireblocks.invest.get_invest_eligibility(page_cursor=page_cursor, page_size=page_size, product_id=product_id, vault_address=vault_address, base_asset_id=base_asset_id, granularity=granularity).result()
        print("The response of InvestApi->get_invest_eligibility:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_eligibility: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_cursor** | **str**| Opaque cursor from &#x60;next&#x60; or &#x60;prev&#x60; in a previous response. Keep the same filters when paging. | [optional] 
 **page_size** | **int**| Maximum number of verdicts to return per page. | [optional] [default to 100]
 **product_id** | **str**| Only verdicts for this product. | [optional] 
 **vault_address** | **str**| Only verdicts for this vault address. | [optional] 
 **base_asset_id** | **str**| Only verdicts checked on this chain. | [optional] 
 **granularity** | [**InvestEligibilityGranularity**](.md)| Only verdicts of this granularity. | [optional] 

### Return type

[**InvestGetEligibilityResponse**](InvestGetEligibilityResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invest_position**
> InvestPosition get_invest_position(position_id, as_of=as_of)

Get an invest position

Returns one position.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_position import InvestPosition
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
    position_id = 'position_id_example' # str | Identifier of the position.
    as_of = '2013-10-20T19:20:30+01:00' # datetime | ISO 8601 time. Describes the position as it stood at that time instead of now. (optional)

    try:
        # Get an invest position
        api_response = fireblocks.invest.get_invest_position(position_id, as_of=as_of).result()
        print("The response of InvestApi->get_invest_position:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_position: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **position_id** | **str**| Identifier of the position. | 
 **as_of** | **datetime**| ISO 8601 time. Describes the position as it stood at that time instead of now. | [optional] 

### Return type

[**InvestPosition**](InvestPosition.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: &#x60;asOf&#x60; is not a valid ISO 8601 time. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**404** | Not found: the position does not exist. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invest_positions**
> InvestGetPositionsResponse get_invest_positions(page_cursor=page_cursor, page_size=page_size, product_id=product_id, as_of=as_of, search=search, has_activity=has_activity, sort_by=sort_by, order=order)

Get list of invest positions

Returns the positions the workspace holds in invest products, with balance, value, cost basis and the orders behind each position.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_get_positions_response import InvestGetPositionsResponse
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
    page_cursor = 'page_cursor_example' # str | Cursor for the next or previous page of results. Send the `next` or `prev` value of the previous response, with the same filters and sort. (optional)
    page_size = 25 # int | Number of items per page. (optional) (default to 25)
    product_id = 'product_id_example' # str | Only positions in this product. (optional)
    as_of = '2013-10-20T19:20:30+01:00' # datetime | ISO 8601 time. The balance, cost basis, realized profit and yield are rebuilt as they stood at that time, and `currentValue` uses the net asset value published at or before it. (optional)
    search = 'search_example' # str | Case-insensitive text matched against the product name and the vault account name. (optional)
    has_activity = True # bool | When true, only positions with an order, a non-zero balance, or a non-zero unreconciled quantity. (optional)
    sort_by = 'lastActivityAt' # str | Field to sort by. Positions with no value for the field sort last in both directions. `heldSettled` ranks positions that hold a non-zero balance and are SETTLED or FAILED above all others when `order` is DESC (below them when ASC). (optional) (default to 'lastActivityAt')
    order = 'DESC' # str | Sort order. (optional) (default to 'DESC')

    try:
        # Get list of invest positions
        api_response = fireblocks.invest.get_invest_positions(page_cursor=page_cursor, page_size=page_size, product_id=product_id, as_of=as_of, search=search, has_activity=has_activity, sort_by=sort_by, order=order).result()
        print("The response of InvestApi->get_invest_positions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_positions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_cursor** | **str**| Cursor for the next or previous page of results. Send the &#x60;next&#x60; or &#x60;prev&#x60; value of the previous response, with the same filters and sort. | [optional] 
 **page_size** | **int**| Number of items per page. | [optional] [default to 25]
 **product_id** | **str**| Only positions in this product. | [optional] 
 **as_of** | **datetime**| ISO 8601 time. The balance, cost basis, realized profit and yield are rebuilt as they stood at that time, and &#x60;currentValue&#x60; uses the net asset value published at or before it. | [optional] 
 **search** | **str**| Case-insensitive text matched against the product name and the vault account name. | [optional] 
 **has_activity** | **bool**| When true, only positions with an order, a non-zero balance, or a non-zero unreconciled quantity. | [optional] 
 **sort_by** | **str**| Field to sort by. Positions with no value for the field sort last in both directions. &#x60;heldSettled&#x60; ranks positions that hold a non-zero balance and are SETTLED or FAILED above all others when &#x60;order&#x60; is DESC (below them when ASC). | [optional] [default to &#39;lastActivityAt&#39;]
 **order** | **str**| Sort order. | [optional] [default to &#39;DESC&#39;]

### Return type

[**InvestGetPositionsResponse**](InvestGetPositionsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter or cursor is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invest_product**
> InvestProduct get_invest_product(product_id, purchase_type=purchase_type)

Get an invest product

Returns one product, including its regulatory disclosures.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_product import InvestProduct
from fireblocks.models.invest_purchase_type import InvestPurchaseType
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
    product_id = 'product_id_example' # str | Identifier of the product.
    purchase_type = fireblocks.InvestPurchaseType() # InvestPurchaseType | Selects the order ticket disclosures for this purchase type. Send SECONDARY for the instant trade order tickets. (optional)

    try:
        # Get an invest product
        api_response = fireblocks.invest.get_invest_product(product_id, purchase_type=purchase_type).result()
        print("The response of InvestApi->get_invest_product:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_product: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **product_id** | **str**| Identifier of the product. | 
 **purchase_type** | [**InvestPurchaseType**](.md)| Selects the order ticket disclosures for this purchase type. Send SECONDARY for the instant trade order tickets. | [optional] 

### Return type

[**InvestProduct**](InvestProduct.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: the &#x60;purchaseType&#x60; query parameter is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**404** | Not found: the product does not exist, or is not offered to the workspace. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invest_product_nav**
> InvestProductPerformance get_invest_product_nav(product_id)

Get the latest net asset value of an invest product

Returns the latest net asset value and performance snapshot of a product.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_product_performance import InvestProductPerformance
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
    product_id = 'product_id_example' # str | Identifier of the product.

    try:
        # Get the latest net asset value of an invest product
        api_response = fireblocks.invest.get_invest_product_nav(product_id).result()
        print("The response of InvestApi->get_invest_product_nav:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_product_nav: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **product_id** | **str**| Identifier of the product. | 

### Return type

[**InvestProductPerformance**](InvestProductPerformance.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: no query parameters are accepted. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**404** | Not found: the product does not exist, is not offered to the workspace, or has no snapshot yet. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invest_products**
> InvestGetProductsResponse get_invest_products(page_cursor=page_cursor, page_size=page_size, provider_id=provider_id, asset_class=asset_class, base_asset_id=base_asset_id, payment_asset_id=payment_asset_id, eligibility_state=eligibility_state, minimum_investment_range=minimum_investment_range, eligible_only=eligible_only, sort_by=sort_by, order=order)

Get list of invest products

Returns the tokenized product catalogue, including yield, performance, trading pairs and the workspace's eligibility. Products not offered in the workspace's country of incorporation are excluded. Products with trading pairs only on networks the workspace cannot use are also excluded, except that a testnet-only workspace can still see mainnet products and their trading pairs. These products cannot be traded by the workspace and return `eligibilityState: MAINNET_ONLY` and `customerEligible: false`.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_asset_class import InvestAssetClass
from fireblocks.models.invest_eligibility_state import InvestEligibilityState
from fireblocks.models.invest_get_products_response import InvestGetProductsResponse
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
    page_cursor = 'page_cursor_example' # str | Cursor for the next or previous page of results. Send the `next` or `prev` value of the previous response, with the same filters and sort. (optional)
    page_size = 25 # int | Number of items per page. (optional) (default to 25)
    provider_id = ['provider_id_example'] # List[str] | Only products issued by these providers. Repeat the parameter to match several values. (optional)
    asset_class = [fireblocks.InvestAssetClass()] # List[InvestAssetClass] | Only products of these asset classes. Repeat the parameter to match several values. (optional)
    base_asset_id = ['base_asset_id_example'] # List[str] | Only products with an enabled BUY trading pair on these chains. Repeat the parameter to match several values. (optional)
    payment_asset_id = ['payment_asset_id_example'] # List[str] | Only products with an enabled BUY trading pair that is paid in these assets. Repeat the parameter to match several values. (optional)
    eligibility_state = [fireblocks.InvestEligibilityState()] # List[InvestEligibilityState] | Only products in these eligibility states. Repeat the parameter to match several values. (optional)
    minimum_investment_range = ['minimum_investment_range_example'] # List[str] | Only products whose minimum investment falls in these buckets. UNDER_10K is below 10,000 USD, FROM_10K up to 100,000, FROM_100K up to 1,000,000, and FROM_1M is 1,000,000 or more. Repeat the parameter to match several values. (optional)
    eligible_only = True # bool | When true, only products the workspace is eligible for. (optional)
    sort_by = 'name' # str | Field to sort by. Products with no value for the field sort last in both directions. (optional) (default to 'name')
    order = 'ASC' # str | Sort order. If omitted, products are sorted in ascending order. (optional) (default to 'ASC')

    try:
        # Get list of invest products
        api_response = fireblocks.invest.get_invest_products(page_cursor=page_cursor, page_size=page_size, provider_id=provider_id, asset_class=asset_class, base_asset_id=base_asset_id, payment_asset_id=payment_asset_id, eligibility_state=eligibility_state, minimum_investment_range=minimum_investment_range, eligible_only=eligible_only, sort_by=sort_by, order=order).result()
        print("The response of InvestApi->get_invest_products:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_products: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_cursor** | **str**| Cursor for the next or previous page of results. Send the &#x60;next&#x60; or &#x60;prev&#x60; value of the previous response, with the same filters and sort. | [optional] 
 **page_size** | **int**| Number of items per page. | [optional] [default to 25]
 **provider_id** | [**List[str]**](str.md)| Only products issued by these providers. Repeat the parameter to match several values. | [optional] 
 **asset_class** | [**List[InvestAssetClass]**](InvestAssetClass.md)| Only products of these asset classes. Repeat the parameter to match several values. | [optional] 
 **base_asset_id** | [**List[str]**](str.md)| Only products with an enabled BUY trading pair on these chains. Repeat the parameter to match several values. | [optional] 
 **payment_asset_id** | [**List[str]**](str.md)| Only products with an enabled BUY trading pair that is paid in these assets. Repeat the parameter to match several values. | [optional] 
 **eligibility_state** | [**List[InvestEligibilityState]**](InvestEligibilityState.md)| Only products in these eligibility states. Repeat the parameter to match several values. | [optional] 
 **minimum_investment_range** | [**List[str]**](str.md)| Only products whose minimum investment falls in these buckets. UNDER_10K is below 10,000 USD, FROM_10K up to 100,000, FROM_100K up to 1,000,000, and FROM_1M is 1,000,000 or more. Repeat the parameter to match several values. | [optional] 
 **eligible_only** | **bool**| When true, only products the workspace is eligible for. | [optional] 
 **sort_by** | **str**| Field to sort by. Products with no value for the field sort last in both directions. | [optional] [default to &#39;name&#39;]
 **order** | **str**| Sort order. If omitted, products are sorted in ascending order. | [optional] [default to &#39;ASC&#39;]

### Return type

[**InvestGetProductsResponse**](InvestGetProductsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter or cursor is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invest_providers**
> InvestGetProvidersResponse get_invest_providers(page_cursor=page_cursor, page_size=page_size)

Get list of invest providers

Returns the providers whose tokenized products are offered through Invest, with their onboarding and legal details.

The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149.


### Example


```python
from fireblocks.models.invest_get_providers_response import InvestGetProvidersResponse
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
    page_cursor = 'page_cursor_example' # str | Cursor for the next page of results. Send the `next` value from the previous response. (optional)
    page_size = 25 # int | Number of items per page. (optional) (default to 25)

    try:
        # Get list of invest providers
        api_response = fireblocks.invest.get_invest_providers(page_cursor=page_cursor, page_size=page_size).result()
        print("The response of InvestApi->get_invest_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestApi->get_invest_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_cursor** | **str**| Cursor for the next page of results. Send the &#x60;next&#x60; value from the previous response. | [optional] 
 **page_size** | **int**| Number of items per page. | [optional] [default to 25]

### Return type

[**InvestGetProvidersResponse**](InvestGetProvidersResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter or cursor is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

