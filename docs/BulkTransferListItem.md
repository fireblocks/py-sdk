# BulkTransferListItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the bulk transfer. | 
**client_request_id** | **str** | Client-supplied idempotency key for the request that created the bulk transfer. | 
**display_name** | **str** | Human-readable name of the bulk transfer. | 
**recovery_of_bulk_transfer_id** | **UUID** | The ID of the bulk transfer this one recovers; absent when it is not a recovery. | [optional] 
**phase** | **str** | The lifecycle phase of the bulk transfer. | 
**status** | **str** | The status of the bulk transfer. | [optional] 
**status_since** | **datetime** | When the bulk transfer entered its current status. | [optional] 
**transfer_request_counts** | [**TransferRequestCounts**](TransferRequestCounts.md) |  | 
**validation_summary** | [**BulkTransferValidationSummary**](BulkTransferValidationSummary.md) | Returned only when getting a single bulk transfer; null in list responses. | [optional] 
**batch_count** | **int** | Number of batches derived from the bulk transfer. | 
**created_at** | **datetime** | When the bulk transfer was created. | 
**updated_at** | **datetime** | When the bulk transfer was last updated. | 
**expires_at** | **datetime** | When the bulk transfer expires. | 
**terminated_at** | **datetime** | When the bulk transfer reached a terminal state; null until then. | [optional] 
**schema_version** | **str** | Version of the input layout declared when the bulk transfer was created. | 
**source_type** | **str** | The type of the source the transfers are funded from. | 
**source_id** | **str** | The ID of the source the transfers are funded from. | 
**source_name** | **str** | The name of the source the transfers are funded from. | 
**summary_status** | [**BulkTransferListStatus**](BulkTransferListStatus.md) |  | 
**valuation** | [**UsdValuation**](UsdValuation.md) | USD valuation taken at simulation; null until the bulk transfer has been simulated. | [optional] 
**total_amount_usd** | **str** | Total USD value of the valid transfer requests; absent when not priced. | [optional] 
**batch_status_summary** | [**TransferRequestStatusSummary**](TransferRequestStatusSummary.md) | Batch counts by status. Returned only when getting a single bulk transfer; null in list responses. | [optional] 
**initiator_name** | **str** | The name of the user who initiated the bulk transfer; absent when it cannot be resolved. | [optional] 
**policy_review** | [**PolicyReview**](PolicyReview.md) | Null unless a policy rule blocked the bulk transfer. | [optional] 
**funding_failure** | [**FundsAssessmentSummary**](FundsAssessmentSummary.md) |  | [optional] 
**simulation** | [**BulkTransferListSimulation**](BulkTransferListSimulation.md) |  | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_list_item import BulkTransferListItem

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferListItem from a JSON string
bulk_transfer_list_item_instance = BulkTransferListItem.from_json(json)
# print the JSON string representation of the object
print(BulkTransferListItem.to_json())

# convert the object into a dict
bulk_transfer_list_item_dict = bulk_transfer_list_item_instance.to_dict()
# create an instance of BulkTransferListItem from a dict
bulk_transfer_list_item_from_dict = BulkTransferListItem.from_dict(bulk_transfer_list_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


