# BulkTransferValidationSummary

Counts for the submitted input rows, reported separately from transfer request counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input_row_count** | **int** | Number of rows in the submitted input. | 
**invalid_row_count** | **int** | Number of input rows that failed validation. | 

## Example

```python
from fireblocks.models.bulk_transfer_validation_summary import BulkTransferValidationSummary

# TODO update the JSON string below
json = "{}"
# create an instance of BulkTransferValidationSummary from a JSON string
bulk_transfer_validation_summary_instance = BulkTransferValidationSummary.from_json(json)
# print the JSON string representation of the object
print(BulkTransferValidationSummary.to_json())

# convert the object into a dict
bulk_transfer_validation_summary_dict = bulk_transfer_validation_summary_instance.to_dict()
# create an instance of BulkTransferValidationSummary from a dict
bulk_transfer_validation_summary_from_dict = BulkTransferValidationSummary.from_dict(bulk_transfer_validation_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


