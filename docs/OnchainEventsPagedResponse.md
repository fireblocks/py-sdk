# OnchainEventsPagedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[OnchainEvent]**](OnchainEvent.md) | Array of onchain events | 
**next** | **str** | Cursor for next page | [optional] 
**prev** | **str** | Cursor for previous page | [optional] 
**total** | **int** | Total count of items | [optional] 

## Example

```python
from fireblocks.models.onchain_events_paged_response import OnchainEventsPagedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OnchainEventsPagedResponse from a JSON string
onchain_events_paged_response_instance = OnchainEventsPagedResponse.from_json(json)
# print the JSON string representation of the object
print(OnchainEventsPagedResponse.to_json())

# convert the object into a dict
onchain_events_paged_response_dict = onchain_events_paged_response_instance.to_dict()
# create an instance of OnchainEventsPagedResponse from a dict
onchain_events_paged_response_from_dict = OnchainEventsPagedResponse.from_dict(onchain_events_paged_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


