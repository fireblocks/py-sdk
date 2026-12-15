# UpdateOmnibusAddressDescriptionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | The new description of the address. Surrounding whitespace is trimmed; an empty string clears the description. | 

## Example

```python
from fireblocks.models.update_omnibus_address_description_request import UpdateOmnibusAddressDescriptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateOmnibusAddressDescriptionRequest from a JSON string
update_omnibus_address_description_request_instance = UpdateOmnibusAddressDescriptionRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateOmnibusAddressDescriptionRequest.to_json())

# convert the object into a dict
update_omnibus_address_description_request_dict = update_omnibus_address_description_request_instance.to_dict()
# create an instance of UpdateOmnibusAddressDescriptionRequest from a dict
update_omnibus_address_description_request_from_dict = UpdateOmnibusAddressDescriptionRequest.from_dict(update_omnibus_address_description_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


