# FedwireDestination


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The transfer rail type for the destination | 
**address** | [**FedwireAddress**](FedwireAddress.md) |  | 
**reference_id** | **str** | Optional payment reference | [optional] 

## Example

```python
from fireblocks.models.fedwire_destination import FedwireDestination

# TODO update the JSON string below
json = "{}"
# create an instance of FedwireDestination from a JSON string
fedwire_destination_instance = FedwireDestination.from_json(json)
# print the JSON string representation of the object
print(FedwireDestination.to_json())

# convert the object into a dict
fedwire_destination_dict = fedwire_destination_instance.to_dict()
# create an instance of FedwireDestination from a dict
fedwire_destination_from_dict = FedwireDestination.from_dict(fedwire_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


