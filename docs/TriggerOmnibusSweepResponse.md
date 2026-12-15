# TriggerOmnibusSweepResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tx_id** | **str** | The ID of the sweep transaction | 

## Example

```python
from fireblocks.models.trigger_omnibus_sweep_response import TriggerOmnibusSweepResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TriggerOmnibusSweepResponse from a JSON string
trigger_omnibus_sweep_response_instance = TriggerOmnibusSweepResponse.from_json(json)
# print the JSON string representation of the object
print(TriggerOmnibusSweepResponse.to_json())

# convert the object into a dict
trigger_omnibus_sweep_response_dict = trigger_omnibus_sweep_response_instance.to_dict()
# create an instance of TriggerOmnibusSweepResponse from a dict
trigger_omnibus_sweep_response_from_dict = TriggerOmnibusSweepResponse.from_dict(trigger_omnibus_sweep_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


