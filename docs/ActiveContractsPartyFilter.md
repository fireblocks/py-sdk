# ActiveContractsPartyFilter

The filters that apply to one party.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cumulative** | [**List[ActiveContractsCumulativeFilter]**](ActiveContractsCumulativeFilter.md) | Between 1 and 20 filters. A contract is returned when it matches any of them. | 

## Example

```python
from fireblocks.models.active_contracts_party_filter import ActiveContractsPartyFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsPartyFilter from a JSON string
active_contracts_party_filter_instance = ActiveContractsPartyFilter.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsPartyFilter.to_json())

# convert the object into a dict
active_contracts_party_filter_dict = active_contracts_party_filter_instance.to_dict()
# create an instance of ActiveContractsPartyFilter from a dict
active_contracts_party_filter_from_dict = ActiveContractsPartyFilter.from_dict(active_contracts_party_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


