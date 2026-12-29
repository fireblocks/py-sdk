# fireblocks.TransferOrchestratorApi

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_bulk_transfer**](TransferOrchestratorApi.md#cancel_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/cancel | Cancel a bulk transfer
[**create_bulk_transfer**](TransferOrchestratorApi.md#create_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers | Create a bulk transfer
[**delete_bulk_transfer**](TransferOrchestratorApi.md#delete_bulk_transfer) | **DELETE** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Delete a draft bulk transfer
[**delete_invalid_transfer_request**](TransferOrchestratorApi.md#delete_invalid_transfer_request) | **DELETE** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Delete an invalid transfer request
[**delete_transfer_request**](TransferOrchestratorApi.md#delete_transfer_request) | **DELETE** /transfer_orchestrator/transfer_requests/{transferRequestId} | Delete a transfer request from a draft bulk transfer
[**get_bulk_transfer**](TransferOrchestratorApi.md#get_bulk_transfer) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Get a bulk transfer
[**get_bulk_transfer_assets**](TransferOrchestratorApi.md#get_bulk_transfer_assets) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/assets | List the assets of a bulk transfer
[**get_bulk_transfer_batches**](TransferOrchestratorApi.md#get_bulk_transfer_batches) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/batches | List the batches of a bulk transfer
[**get_bulk_transfer_requests**](TransferOrchestratorApi.md#get_bulk_transfer_requests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/transfer_requests | List the transfer requests of a bulk transfer
[**get_bulk_transfers**](TransferOrchestratorApi.md#get_bulk_transfers) | **GET** /transfer_orchestrator/bulk_transfers | List bulk transfers
[**get_invalid_bulk_transfer_requests**](TransferOrchestratorApi.md#get_invalid_bulk_transfer_requests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/invalid_transfer_requests | List invalid transfer requests of a bulk transfer
[**submit_bulk_transfer**](TransferOrchestratorApi.md#submit_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/submit | Submit a bulk transfer
[**update_bulk_transfer**](TransferOrchestratorApi.md#update_bulk_transfer) | **PATCH** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Change the source of a draft bulk transfer
[**update_invalid_transfer_request**](TransferOrchestratorApi.md#update_invalid_transfer_request) | **PATCH** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Fix an invalid transfer request
[**update_transfer_request**](TransferOrchestratorApi.md#update_transfer_request) | **PATCH** /transfer_orchestrator/transfer_requests/{transferRequestId} | Update a transfer request
[**validate_bulk_transfer**](TransferOrchestratorApi.md#validate_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/validate | Validate a bulk transfer


# **cancel_bulk_transfer**
> BulkTransfer cancel_bulk_transfer(bulk_transfer_id, idempotency_key=idempotency_key)

Cancel a bulk transfer

Cancels a bulk transfer. Transfer requests not yet sent are canceled; batches already sent run to their final outcome. Returns 202 with the bulk transfer in phase CANCELING while sent batches are still in flight, otherwise 200 with it TERMINAL. Canceling a bulk transfer that is already canceling or terminal returns its current state. Poll the get endpoint for the final status.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```python
from fireblocks.models.bulk_transfer import BulkTransfer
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer to cancel.
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Cancel a bulk transfer
        api_response = fireblocks.transfer_orchestrator.cancel_bulk_transfer(bulk_transfer_id, idempotency_key=idempotency_key).result()
        print("The response of TransferOrchestratorApi->cancel_bulk_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->cancel_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer to cancel. | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**BulkTransfer**](BulkTransfer.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The bulk transfer, already terminal |  * X-Request-ID -  <br>  |
**202** | The bulk transfer, still canceling |  * Location -  <br>  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_bulk_transfer**
> BulkTransfer create_bulk_transfer(create_bulk_transfer_request, idempotency_key=idempotency_key)

Create a bulk transfer

Creates a bulk transfer from a declaration and its transfer request rows, sent in one JSON body. The bulk transfer is created as a draft; poll Get a bulk transfer for its validation result. Nonfatal row errors are retained as invalid rows in the draft. If row validation or the source prevents creation, or the request is invalid (including a missing, invalid or unsupported `schemaVersion`), the endpoint returns HTTP 400 and nothing is created. Reusing a `clientRequestId` with the same content returns the existing bulk transfer; reusing it with different content returns HTTP 409.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```python
from fireblocks.models.bulk_transfer import BulkTransfer
from fireblocks.models.create_bulk_transfer_request import CreateBulkTransferRequest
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
    create_bulk_transfer_request = fireblocks.CreateBulkTransferRequest() # CreateBulkTransferRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Create a bulk transfer
        api_response = fireblocks.transfer_orchestrator.create_bulk_transfer(create_bulk_transfer_request, idempotency_key=idempotency_key).result()
        print("The response of TransferOrchestratorApi->create_bulk_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->create_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_bulk_transfer_request** | [**CreateBulkTransferRequest**](CreateBulkTransferRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**BulkTransfer**](BulkTransfer.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created bulk transfer |  * X-Request-ID -  <br>  |
**400** | Invalid request, unsupported row format version, or row or source validation failure that prevents creation. No bulk transfer is created. |  * X-Request-ID -  <br>  |
**409** | The &#x60;clientRequestId&#x60; was already used with different content. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_bulk_transfer**
> delete_bulk_transfer(bulk_transfer_id)

Delete a draft bulk transfer

Permanently deletes a bulk transfer in the DRAFT phase, together with its transfer requests. A bulk transfer past DRAFT cannot be deleted; cancel it instead. Deleting an already deleted bulk transfer returns 404.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.

    try:
        # Delete a draft bulk transfer
        fireblocks.transfer_orchestrator.delete_bulk_transfer(bulk_transfer_id).result()
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->delete_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The bulk transfer was deleted |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_invalid_transfer_request**
> delete_invalid_transfer_request(transfer_request_id, expected_version=expected_version)

Delete an invalid transfer request

Removes one transfer request that failed validation from a draft bulk transfer. Invalid transfer requests never block validate or submit; deleting them is cleanup.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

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
    transfer_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the invalid transfer request, as returned by the invalid transfer requests list.
    expected_version = 56 # int | The version of the invalid transfer request, as returned by the invalid transfer requests list. When sent and it does not match, the request fails with VERSION_MISMATCH. (optional)

    try:
        # Delete an invalid transfer request
        fireblocks.transfer_orchestrator.delete_invalid_transfer_request(transfer_request_id, expected_version=expected_version).result()
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->delete_invalid_transfer_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transfer_request_id** | **UUID**| The ID of the invalid transfer request, as returned by the invalid transfer requests list. | 
 **expected_version** | **int**| The version of the invalid transfer request, as returned by the invalid transfer requests list. When sent and it does not match, the request fails with VERSION_MISMATCH. | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The invalid transfer request was removed |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_transfer_request**
> delete_transfer_request(transfer_request_id, expected_version=expected_version)

Delete a transfer request from a draft bulk transfer

Removes one valid transfer request from a bulk transfer in the DRAFT phase. The draft's validation result is cleared, so validate the bulk transfer again before submitting it.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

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
    transfer_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the transfer request to delete.
    expected_version = 56 # int | The transfer request's current version. When provided, the delete fails with 409 if the transfer request has changed since. (optional)

    try:
        # Delete a transfer request from a draft bulk transfer
        fireblocks.transfer_orchestrator.delete_transfer_request(transfer_request_id, expected_version=expected_version).result()
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->delete_transfer_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transfer_request_id** | **UUID**| The ID of the transfer request to delete. | 
 **expected_version** | **int**| The transfer request&#39;s current version. When provided, the delete fails with 409 if the transfer request has changed since. | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The transfer request was deleted. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bulk_transfer**
> BulkTransfer get_bulk_transfer(bulk_transfer_id)

Get a bulk transfer

Returns the current state of a bulk transfer: its live phase and status, counts, totals and latest validation run.
Endpoint Permissions: any workspace role.

### Example


```python
from fireblocks.models.bulk_transfer import BulkTransfer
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.

    try:
        # Get a bulk transfer
        api_response = fireblocks.transfer_orchestrator.get_bulk_transfer(bulk_transfer_id).result()
        print("The response of TransferOrchestratorApi->get_bulk_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->get_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 

### Return type

[**BulkTransfer**](BulkTransfer.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The bulk transfer |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bulk_transfer_assets**
> ListBulkTransferAssetsResponse get_bulk_transfer_assets(bulk_transfer_id, page_size=page_size, page_cursor=page_cursor)

List the assets of a bulk transfer

Returns the per-asset totals of a bulk transfer's valid transfer requests, ordered by USD value descending, then by asset ID. Assets without a USD value come last.
Endpoint Permissions: any workspace role.

### Example


```python
from fireblocks.models.list_bulk_transfer_assets_response import ListBulkTransferAssetsResponse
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    page_size = 100 # int | Number of results per page. Maximum 100. Defaults to 100. (optional) (default to 100)
    page_cursor = 'page_cursor_example' # str | Cursor returned from the previous response (the `next` field) to fetch the next page. (optional)

    try:
        # List the assets of a bulk transfer
        api_response = fireblocks.transfer_orchestrator.get_bulk_transfer_assets(bulk_transfer_id, page_size=page_size, page_cursor=page_cursor).result()
        print("The response of TransferOrchestratorApi->get_bulk_transfer_assets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->get_bulk_transfer_assets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **page_size** | **int**| Number of results per page. Maximum 100. Defaults to 100. | [optional] [default to 100]
 **page_cursor** | **str**| Cursor returned from the previous response (the &#x60;next&#x60; field) to fetch the next page. | [optional] 

### Return type

[**ListBulkTransferAssetsResponse**](ListBulkTransferAssetsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of the bulk transfer&#39;s assets |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bulk_transfer_batches**
> BulkTransferBatchesPagedResponse get_bulk_transfer_batches(bulk_transfer_id, destination_prefix=destination_prefix, batch_id=batch_id, transaction_id=transaction_id, states=states, page_size=page_size, page_cursor=page_cursor)

List the batches of a bulk transfer

Returns a page of the bulk transfer's on-chain batches, ordered by batch position. Each batch is one transaction. Empty until the bulk transfer is submitted.
Endpoint Permissions: any workspace role.

### Example


```python
from fireblocks.models.bulk_transfer_batches_paged_response import BulkTransferBatchesPagedResponse
from fireblocks.models.transfer_request_state_filter import TransferRequestStateFilter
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    destination_prefix = 'destination_prefix_example' # str | Case-insensitive prefix match on any member transfer request's destination. (optional)
    batch_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Return only the batch with this ID. (optional)
    transaction_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Return only the batch with this transaction ID. (optional)
    states = [fireblocks.TransferRequestStateFilter()] # List[TransferRequestStateFilter] | Return only the batches in one of these states. (optional)
    page_size = 100 # int | Number of results per page. (optional) (default to 100)
    page_cursor = 'page_cursor_example' # str | The `next` value from the previous page. Omit to fetch the first page. Bound to the filters it was issued with. (optional)

    try:
        # List the batches of a bulk transfer
        api_response = fireblocks.transfer_orchestrator.get_bulk_transfer_batches(bulk_transfer_id, destination_prefix=destination_prefix, batch_id=batch_id, transaction_id=transaction_id, states=states, page_size=page_size, page_cursor=page_cursor).result()
        print("The response of TransferOrchestratorApi->get_bulk_transfer_batches:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->get_bulk_transfer_batches: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **destination_prefix** | **str**| Case-insensitive prefix match on any member transfer request&#39;s destination. | [optional] 
 **batch_id** | **UUID**| Return only the batch with this ID. | [optional] 
 **transaction_id** | **UUID**| Return only the batch with this transaction ID. | [optional] 
 **states** | [**List[TransferRequestStateFilter]**](TransferRequestStateFilter.md)| Return only the batches in one of these states. | [optional] 
 **page_size** | **int**| Number of results per page. | [optional] [default to 100]
 **page_cursor** | **str**| The &#x60;next&#x60; value from the previous page. Omit to fetch the first page. Bound to the filters it was issued with. | [optional] 

### Return type

[**BulkTransferBatchesPagedResponse**](BulkTransferBatchesPagedResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of batches |  * X-Request-ID -  <br>  |
**400** | Bad request: &#x60;bulkTransferId&#x60; is not a UUID, a query parameter is invalid, or &#x60;pageCursor&#x60; was not issued for these filters. |  * X-Request-ID -  <br>  |
**404** | The bulk transfer does not exist in this workspace. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bulk_transfer_requests**
> TransferRequestsPagedResponse get_bulk_transfer_requests(bulk_transfer_id, batch_id=batch_id, states=states, asset_ids=asset_ids, destination_prefix=destination_prefix, sort_by=sort_by, order=order, page_size=page_size, page_cursor=page_cursor)

List the transfer requests of a bulk transfer

Returns a page of the bulk transfer's valid transfer requests with their live state. Invalid rows are not included.
Endpoint Permissions: any workspace role.

### Example


```python
from fireblocks.models.transfer_request_state_filter import TransferRequestStateFilter
from fireblocks.models.transfer_requests_paged_response import TransferRequestsPagedResponse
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    batch_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Return only the transfer requests in this batch. (optional)
    states = [fireblocks.TransferRequestStateFilter()] # List[TransferRequestStateFilter] | Return only the transfer requests in one of these states. Repeat the parameter for several states. (optional)
    asset_ids = ['asset_ids_example'] # List[str] | Return only the transfer requests for one of these assets. Exact, case-sensitive match. Repeat the parameter for several assets. (optional)
    destination_prefix = 'destination_prefix_example' # str | Case-insensitive prefix match on the destination. (optional)
    sort_by = 'sort_by_example' # str | Sort key. Defaults to source row order. (optional)
    order = 'order_example' # str | Sort direction for every sort key. Defaults to ascending. (optional)
    page_size = 100 # int | Number of results per page. (optional) (default to 100)
    page_cursor = 'page_cursor_example' # str | The `next` value from the previous page. Omit to fetch the first page. Bound to the filters and sort it was issued with. (optional)

    try:
        # List the transfer requests of a bulk transfer
        api_response = fireblocks.transfer_orchestrator.get_bulk_transfer_requests(bulk_transfer_id, batch_id=batch_id, states=states, asset_ids=asset_ids, destination_prefix=destination_prefix, sort_by=sort_by, order=order, page_size=page_size, page_cursor=page_cursor).result()
        print("The response of TransferOrchestratorApi->get_bulk_transfer_requests:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->get_bulk_transfer_requests: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **batch_id** | **UUID**| Return only the transfer requests in this batch. | [optional] 
 **states** | [**List[TransferRequestStateFilter]**](TransferRequestStateFilter.md)| Return only the transfer requests in one of these states. Repeat the parameter for several states. | [optional] 
 **asset_ids** | [**List[str]**](str.md)| Return only the transfer requests for one of these assets. Exact, case-sensitive match. Repeat the parameter for several assets. | [optional] 
 **destination_prefix** | **str**| Case-insensitive prefix match on the destination. | [optional] 
 **sort_by** | **str**| Sort key. Defaults to source row order. | [optional] 
 **order** | **str**| Sort direction for every sort key. Defaults to ascending. | [optional] 
 **page_size** | **int**| Number of results per page. | [optional] [default to 100]
 **page_cursor** | **str**| The &#x60;next&#x60; value from the previous page. Omit to fetch the first page. Bound to the filters and sort it was issued with. | [optional] 

### Return type

[**TransferRequestsPagedResponse**](TransferRequestsPagedResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of transfer requests |  * X-Request-ID -  <br>  |
**400** | Bad request: &#x60;bulkTransferId&#x60; is not a UUID, a query parameter is invalid, or &#x60;pageCursor&#x60; was not issued for these filters. |  * X-Request-ID -  <br>  |
**404** | The bulk transfer does not exist in this workspace. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bulk_transfers**
> BulkTransfersPagedResponse get_bulk_transfers(page_size=page_size, page_cursor=page_cursor, statuses=statuses, exclude_statuses=exclude_statuses, display_name_prefix=display_name_prefix, sort_by=sort_by, order=order)

List bulk transfers

Returns a paginated list of the workspace's bulk transfers, newest first unless `sortBy`/`order` say otherwise. A `pageCursor` must be replayed with the same filters and sort it was issued with.
Endpoint Permissions: any workspace role.

### Example


```python
from fireblocks.models.bulk_transfer_list_status_filter import BulkTransferListStatusFilter
from fireblocks.models.bulk_transfers_paged_response import BulkTransfersPagedResponse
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
    page_size = 100 # int | Number of results per page. (optional) (default to 100)
    page_cursor = 'page_cursor_example' # str | The `next` cursor from the previous page. Omit to fetch the first page. (optional)
    statuses = [fireblocks.BulkTransferListStatusFilter()] # List[BulkTransferListStatusFilter] | Return only bulk transfers in any of these list statuses. (optional)
    exclude_statuses = [fireblocks.BulkTransferListStatusFilter()] # List[BulkTransferListStatusFilter] | Exclude bulk transfers in any of these list statuses. A status cannot appear in both `statuses` and `excludeStatuses`. (optional)
    display_name_prefix = 'payroll' # str | Case-insensitive prefix match on the display name. (optional)
    sort_by = 'sort_by_example' # str | Sort field. Defaults to creation time. (optional)
    order = 'order_example' # str | Sort direction. Defaults to descending for creation time and ascending for display name. (optional)

    try:
        # List bulk transfers
        api_response = fireblocks.transfer_orchestrator.get_bulk_transfers(page_size=page_size, page_cursor=page_cursor, statuses=statuses, exclude_statuses=exclude_statuses, display_name_prefix=display_name_prefix, sort_by=sort_by, order=order).result()
        print("The response of TransferOrchestratorApi->get_bulk_transfers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->get_bulk_transfers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| Number of results per page. | [optional] [default to 100]
 **page_cursor** | **str**| The &#x60;next&#x60; cursor from the previous page. Omit to fetch the first page. | [optional] 
 **statuses** | [**List[BulkTransferListStatusFilter]**](BulkTransferListStatusFilter.md)| Return only bulk transfers in any of these list statuses. | [optional] 
 **exclude_statuses** | [**List[BulkTransferListStatusFilter]**](BulkTransferListStatusFilter.md)| Exclude bulk transfers in any of these list statuses. A status cannot appear in both &#x60;statuses&#x60; and &#x60;excludeStatuses&#x60;. | [optional] 
 **display_name_prefix** | **str**| Case-insensitive prefix match on the display name. | [optional] 
 **sort_by** | **str**| Sort field. Defaults to creation time. | [optional] 
 **order** | **str**| Sort direction. Defaults to descending for creation time and ascending for display name. | [optional] 

### Return type

[**BulkTransfersPagedResponse**](BulkTransfersPagedResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of bulk transfers |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invalid_bulk_transfer_requests**
> InvalidTransferRequestsPagedResponse get_invalid_bulk_transfer_requests(bulk_transfer_id, asset_ids=asset_ids, destination_prefix=destination_prefix, sort_by=sort_by, order=order, page_size=page_size, page_cursor=page_cursor)

List invalid transfer requests of a bulk transfer

Returns the rows of a bulk transfer that failed validation, so they can be fixed or deleted.
Endpoint Permissions: any workspace role.

### Example


```python
from fireblocks.models.invalid_transfer_requests_paged_response import InvalidTransferRequestsPagedResponse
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    asset_ids = ['asset_ids_example'] # List[str] | Only return rows with one of these asset IDs. (optional)
    destination_prefix = 'destination_prefix_example' # str | Case-insensitive prefix match on the destination. (optional)
    sort_by = 'sourceRowNumber' # str | Field to sort by. (optional) (default to 'sourceRowNumber')
    order = 'ASC' # str | Sort direction. (optional) (default to 'ASC')
    page_size = 100 # int | Number of rows per page. (optional) (default to 100)
    page_cursor = 'page_cursor_example' # str | The `next` value of the previous page. (optional)

    try:
        # List invalid transfer requests of a bulk transfer
        api_response = fireblocks.transfer_orchestrator.get_invalid_bulk_transfer_requests(bulk_transfer_id, asset_ids=asset_ids, destination_prefix=destination_prefix, sort_by=sort_by, order=order, page_size=page_size, page_cursor=page_cursor).result()
        print("The response of TransferOrchestratorApi->get_invalid_bulk_transfer_requests:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->get_invalid_bulk_transfer_requests: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **asset_ids** | [**List[str]**](str.md)| Only return rows with one of these asset IDs. | [optional] 
 **destination_prefix** | **str**| Case-insensitive prefix match on the destination. | [optional] 
 **sort_by** | **str**| Field to sort by. | [optional] [default to &#39;sourceRowNumber&#39;]
 **order** | **str**| Sort direction. | [optional] [default to &#39;ASC&#39;]
 **page_size** | **int**| Number of rows per page. | [optional] [default to 100]
 **page_cursor** | **str**| The &#x60;next&#x60; value of the previous page. | [optional] 

### Return type

[**InvalidTransferRequestsPagedResponse**](InvalidTransferRequestsPagedResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of invalid transfer requests |  * X-Request-ID -  <br>  |
**404** | The bulk transfer was not found. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_bulk_transfer**
> BulkTransfer submit_bulk_transfer(bulk_transfer_id, submit_bulk_transfer_request, idempotency_key=idempotency_key)

Submit a bulk transfer

Submits a draft bulk transfer for execution. `expectedSimulationId` must be the ID of the bulk transfer's latest completed validation run, and the bulk transfer must not have changed since that run. Only the user who created the bulk transfer can submit it. Execution continues asynchronously; poll Get a bulk transfer for its progress. Reusing a `clientRequestId` with the same `expectedSimulationId` returns the current bulk transfer; reusing it with a different one returns HTTP 409. An incompatible bulk transfer state or stale validation run also returns HTTP 409.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```python
from fireblocks.models.bulk_transfer import BulkTransfer
from fireblocks.models.submit_bulk_transfer_request import SubmitBulkTransferRequest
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    submit_bulk_transfer_request = fireblocks.SubmitBulkTransferRequest() # SubmitBulkTransferRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Submit a bulk transfer
        api_response = fireblocks.transfer_orchestrator.submit_bulk_transfer(bulk_transfer_id, submit_bulk_transfer_request, idempotency_key=idempotency_key).result()
        print("The response of TransferOrchestratorApi->submit_bulk_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->submit_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **submit_bulk_transfer_request** | [**SubmitBulkTransferRequest**](SubmitBulkTransferRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**BulkTransfer**](BulkTransfer.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | The submitted bulk transfer |  * Location -  <br>  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_bulk_transfer**
> BulkTransfer update_bulk_transfer(bulk_transfer_id, update_bulk_transfer_request)

Change the source of a draft bulk transfer

Replaces the source (vault account or wallet pool) of a bulk transfer in the DRAFT phase and returns the updated bulk transfer. Sending the current source is a no-op. A different source clears the simulation, so the bulk transfer must be validated again before submit, and bumps the version of every valid transfer request.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```python
from fireblocks.models.bulk_transfer import BulkTransfer
from fireblocks.models.update_bulk_transfer_request import UpdateBulkTransferRequest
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    update_bulk_transfer_request = fireblocks.UpdateBulkTransferRequest() # UpdateBulkTransferRequest | 

    try:
        # Change the source of a draft bulk transfer
        api_response = fireblocks.transfer_orchestrator.update_bulk_transfer(bulk_transfer_id, update_bulk_transfer_request).result()
        print("The response of TransferOrchestratorApi->update_bulk_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->update_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **update_bulk_transfer_request** | [**UpdateBulkTransferRequest**](UpdateBulkTransferRequest.md)|  | 

### Return type

[**BulkTransfer**](BulkTransfer.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated bulk transfer |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_invalid_transfer_request**
> UpdateTransferRequestResponse update_invalid_transfer_request(transfer_request_id, update_transfer_request_request)

Fix an invalid transfer request

Edits one invalid row of a draft bulk transfer and validates it again. Omitted fields keep their current values. If the row now passes, it moves to the valid transfer requests with the same ID and the bulk transfer's validation run is cleared; edit it afterwards with the transfer request endpoint, as this one then returns 404 for it. If it still fails, it stays invalid with its new validation issues and the call still succeeds.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```python
from fireblocks.models.update_transfer_request_request import UpdateTransferRequestRequest
from fireblocks.models.update_transfer_request_response import UpdateTransferRequestResponse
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
    transfer_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the invalid transfer request.
    update_transfer_request_request = fireblocks.UpdateTransferRequestRequest() # UpdateTransferRequestRequest | 

    try:
        # Fix an invalid transfer request
        api_response = fireblocks.transfer_orchestrator.update_invalid_transfer_request(transfer_request_id, update_transfer_request_request).result()
        print("The response of TransferOrchestratorApi->update_invalid_transfer_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->update_invalid_transfer_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transfer_request_id** | **UUID**| The ID of the invalid transfer request. | 
 **update_transfer_request_request** | [**UpdateTransferRequestRequest**](UpdateTransferRequestRequest.md)|  | 

### Return type

[**UpdateTransferRequestResponse**](UpdateTransferRequestResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The edited row, now valid or still invalid |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_transfer_request**
> TransferRequest update_transfer_request(transfer_request_id, update_transfer_request_request)

Update a transfer request

Updates a valid transfer request of a draft bulk transfer. Fields that are not sent keep their current values, and the merged transfer request is validated again with the same rules as create. An update that would make the transfer request invalid is rejected and nothing is written. A successful update clears the bulk transfer's validation result, so validate the bulk transfer again before submitting it. The customer reference cannot be updated.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```python
from fireblocks.models.transfer_request import TransferRequest
from fireblocks.models.update_transfer_request_request import UpdateTransferRequestRequest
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
    transfer_request_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the transfer request.
    update_transfer_request_request = fireblocks.UpdateTransferRequestRequest() # UpdateTransferRequestRequest | 

    try:
        # Update a transfer request
        api_response = fireblocks.transfer_orchestrator.update_transfer_request(transfer_request_id, update_transfer_request_request).result()
        print("The response of TransferOrchestratorApi->update_transfer_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->update_transfer_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transfer_request_id** | **UUID**| The ID of the transfer request. | 
 **update_transfer_request_request** | [**UpdateTransferRequestRequest**](UpdateTransferRequestRequest.md)|  | 

### Return type

[**TransferRequest**](TransferRequest.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated transfer request |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_bulk_transfer**
> BulkTransferSimulation validate_bulk_transfer(bulk_transfer_id, validate_bulk_transfer_request, idempotency_key=idempotency_key)

Validate a bulk transfer

Starts an asynchronous validation run on a DRAFT bulk transfer: a funds and fee check and a USD valuation. Poll the bulk transfer until `simulation.state` leaves `RUNNING`. If it is `COMPLETED`, pass `simulation.simulationId` to submit. If it is `FAILED` or `CANCELED`, resolve the cause and validate again.
Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor. Only the user who created the bulk transfer can validate it.

### Example


```python
from fireblocks.models.bulk_transfer_simulation import BulkTransferSimulation
from fireblocks.models.validate_bulk_transfer_request import ValidateBulkTransferRequest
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
    bulk_transfer_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the bulk transfer.
    validate_bulk_transfer_request = fireblocks.ValidateBulkTransferRequest() # ValidateBulkTransferRequest | 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)

    try:
        # Validate a bulk transfer
        api_response = fireblocks.transfer_orchestrator.validate_bulk_transfer(bulk_transfer_id, validate_bulk_transfer_request, idempotency_key=idempotency_key).result()
        print("The response of TransferOrchestratorApi->validate_bulk_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransferOrchestratorApi->validate_bulk_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_transfer_id** | **UUID**| The ID of the bulk transfer. | 
 **validate_bulk_transfer_request** | [**ValidateBulkTransferRequest**](ValidateBulkTransferRequest.md)|  | 
 **idempotency_key** | **str**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | [optional] 

### Return type

[**BulkTransferSimulation**](BulkTransferSimulation.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Validation run started; the current run is returned on replay |  * Location -  <br>  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

