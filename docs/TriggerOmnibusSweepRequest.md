# TriggerOmnibusSweepRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**addresses_amounts** | [**List[OmnibusAddressAmount]**](OmnibusAddressAmount.md) | The amount to sweep from each address, for a partial sweep. Omit to sweep the available balance of every deposit address. Addresses must be unique. | [optional] 

## Example

```python
from fireblocks.models.trigger_omnibus_sweep_request import TriggerOmnibusSweepRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TriggerOmnibusSweepRequest from a JSON string
trigger_omnibus_sweep_request_instance = TriggerOmnibusSweepRequest.from_json(json)
# print the JSON string representation of the object
print(TriggerOmnibusSweepRequest.to_json())

# convert the object into a dict
trigger_omnibus_sweep_request_dict = trigger_omnibus_sweep_request_instance.to_dict()
# create an instance of TriggerOmnibusSweepRequest from a dict
trigger_omnibus_sweep_request_from_dict = TriggerOmnibusSweepRequest.from_dict(trigger_omnibus_sweep_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


