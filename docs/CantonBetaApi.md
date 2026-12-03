# fireblocks.CantonBetaApi

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_canton_active_contracts**](CantonBetaApi.md#get_canton_active_contracts) | **POST** /operations/canton/active_contracts | Get active Canton contracts


# **get_canton_active_contracts**
> ActiveContractsResponse get_canton_active_contracts(active_contracts_request, idempotency_key=idempotency_key)

Get active Canton contracts

Reads the active contracts of a vault account's Canton wallet. The body mirrors Canton's `POST /v2/state/active-contracts` `eventFormat`, see https://cantonfoundation.mintlify.app/reference/json-api-reference/post-v2stateactive-contracts

- `filtersByParty` must hold exactly one key, and it must be the vault account's own Canton party. Get it from the vault's Canton deposit address. `filtersForAnyParty`, `activeAtOffset` and paging are not supported.
- `cumulative` holds 1 to 20 filters.
- Template and interface ids are in package-name form, `#package-name:Module:Entity`.
- The read is at the current ledger end. No ledger offset, `hasMore` or page token is returned.
- At most 1000 contracts, about 3 MiB in total, are returned. There is no paging yet. When more than 1000 contracts match, or the matching contracts are larger than about 3 MiB in total, the answer is 400: narrow the filter.
- A filter that names a template or interface id the ledger does not know is a 400: check the ids.
- `createArgument` is free-form and depends on the template.

### Example


```python
from fireblocks.models.active_contracts_request import ActiveContractsRequest
from fireblocks.models.active_contracts_response import ActiveContractsResponse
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
    active_contracts_request = fireblocks.ActiveContractsRequest() # ActiveContractsRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Get active Canton contracts
        api_response = fireblocks.canton_beta.get_canton_active_contracts(active_contracts_request, idempotency_key=idempotency_key).result()
        print("The response of CantonBetaApi->get_canton_active_contracts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CantonBetaApi->get_canton_active_contracts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **active_contracts_request** | [**ActiveContractsRequest**](ActiveContractsRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**ActiveContractsResponse**](ActiveContractsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The active contracts at the current ledger end. |  * X-Request-ID -  <br>  |
**400** | The request was rejected. This happens when the body is invalid, the filter names a party other than the vault account&#39;s own, a filter names a template or interface id the ledger does not know, more than 1000 contracts match, or the matching contracts are larger than about 3 MiB in total. There is no paging yet: narrow the filter, or check the template and interface ids. |  * X-Request-ID -  <br>  |
**403** | Canton is not enabled for this workspace and the response has no body. The upstream Canton call service also answers 403 when generic calls are not enabled for the workspace. |  * X-Request-ID -  <br>  |
**404** | No Canton wallet for this vault account and blockchainId. |  * X-Request-ID -  <br>  |
**503** | The active contracts could not be read right now, because the Canton node or the upstream Canton service is unavailable. Retry later. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

