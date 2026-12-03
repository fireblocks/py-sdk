# ActiveContractsTemplateFilter

Match one template. The key is the Canton filter name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_filter** | [**ActiveContractsTemplateFilterBody**](ActiveContractsTemplateFilterBody.md) |  | 

## Example

```python
from fireblocks.models.active_contracts_template_filter import ActiveContractsTemplateFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveContractsTemplateFilter from a JSON string
active_contracts_template_filter_instance = ActiveContractsTemplateFilter.from_json(json)
# print the JSON string representation of the object
print(ActiveContractsTemplateFilter.to_json())

# convert the object into a dict
active_contracts_template_filter_dict = active_contracts_template_filter_instance.to_dict()
# create an instance of ActiveContractsTemplateFilter from a dict
active_contracts_template_filter_from_dict = ActiveContractsTemplateFilter.from_dict(active_contracts_template_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


