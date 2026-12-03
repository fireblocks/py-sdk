# ActiveContractsResponse

The active contracts at the current ledger end. Not paged, and no ledger offset is returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active_contracts** | [**List[ActiveContractEntry]**](ActiveContractEntry.md) | The active contracts that match the filter, at most 1000 and about 3 MiB in total. Empty when nothing matched. When more match, the request is a 400 instead: narrow the filter. | 

## Example

```python
from fireblocks.models.active_contracts_response import ActiveContractsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsResponse from a JSON string
active_contracts_response_instance = ActiveContractsResponse.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsResponse.to_json())

# convert the object into a dict
active_contracts_response_dict = active_contracts_response_instance.to_dict()
# create an instance of ActiveContractsResponse from a dict
active_contracts_response_from_dict = ActiveContractsResponse.from_dict(active_contracts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


