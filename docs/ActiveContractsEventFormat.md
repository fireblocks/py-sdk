# ActiveContractsEventFormat

Canton's `eventFormat`. `filtersForAnyParty` and `verbose` are not supported. `filtersByParty` must hold exactly one key.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filters_by_party** | [**Dict[str, ActiveContractsPartyFilter]**](ActiveContractsPartyFilter.md) | Filters keyed by Canton party id. Exactly one key, and it must be the vault account&#39;s own Canton party, which is the party of the vault&#39;s Canton deposit address. | 

## Example

```python
from fireblocks.models.active_contracts_event_format import ActiveContractsEventFormat

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsEventFormat from a JSON string
active_contracts_event_format_instance = ActiveContractsEventFormat.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsEventFormat.to_json())

# convert the object into a dict
active_contracts_event_format_dict = active_contracts_event_format_instance.to_dict()
# create an instance of ActiveContractsEventFormat from a dict
active_contracts_event_format_from_dict = ActiveContractsEventFormat.from_dict(active_contracts_event_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


