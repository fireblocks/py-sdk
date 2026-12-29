# BulkTransferListItemDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**funding_failure** | [**FundsAssessmentSummary**](FundsAssessmentSummary.md) |  | [optional] 
**simulation** | [**BulkTransferListSimulation**](BulkTransferListSimulation.md) |  | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_list_item_details import BulkTransferListItemDetails

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferListItemDetails from a JSON string
bulk_transfer_list_item_details_instance = BulkTransferListItemDetails.from_json(json)
# print the JSON string representation of the object
print(BulkTransferListItemDetails.to_json())

# convert the object into a dict
bulk_transfer_list_item_details_dict = bulk_transfer_list_item_details_instance.to_dict()
# create an instance of BulkTransferListItemDetails from a dict
bulk_transfer_list_item_details_from_dict = BulkTransferListItemDetails.from_dict(bulk_transfer_list_item_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


