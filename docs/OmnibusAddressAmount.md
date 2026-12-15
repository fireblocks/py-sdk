# OmnibusAddressAmount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | A deposit address of the omnibus account | 
**amount** | **str** | The amount to sweep, as a positive decimal string | 

## Example

```python
from fireblocks.models.omnibus_address_amount import OmnibusAddressAmount

# TODO update the JSON string below
json = "{}"
# create an instance of OmnibusAddressAmount from a JSON string
omnibus_address_amount_instance = OmnibusAddressAmount.from_json(json)
# print the JSON string representation of the object
print(OmnibusAddressAmount.to_json())

# convert the object into a dict
omnibus_address_amount_dict = omnibus_address_amount_instance.to_dict()
# create an instance of OmnibusAddressAmount from a dict
omnibus_address_amount_from_dict = OmnibusAddressAmount.from_dict(omnibus_address_amount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


