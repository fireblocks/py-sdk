# BulkTransferDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**funding_failure** | [**FundsAssessment**](FundsAssessment.md) |  | [optional] 
**simulation** | [**BulkTransferSimulation**](BulkTransferSimulation.md) |  | [optional] 

## Example

```python
from fireblocks.models.bulk_transfer_details import BulkTransferDetails

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferDetails from a JSON string
bulk_transfer_details_instance = BulkTransferDetails.from_json(json)
# print the JSON string representation of the object
print(BulkTransferDetails.to_json())

# convert the object into a dict
bulk_transfer_details_dict = bulk_transfer_details_instance.to_dict()
# create an instance of BulkTransferDetails from a dict
bulk_transfer_details_from_dict = BulkTransferDetails.from_dict(bulk_transfer_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


