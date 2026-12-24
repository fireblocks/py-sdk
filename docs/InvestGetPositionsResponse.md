# InvestGetPositionsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvestPosition]**](InvestPosition.md) | Page of positions. | 
**next** | **str** | Opaque cursor for the next page. Null on the last page. | 
**prev** | **str** | Opaque cursor for the previous page. Null on the first page. | 

## Example

```python
from fireblocks.models.invest_get_positions_response import InvestGetPositionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InvestGetPositionsResponse from a JSON string
invest_get_positions_response_instance = InvestGetPositionsResponse.from_json(json)
# print the JSON string representation of the object
print(InvestGetPositionsResponse.to_json())

# convert the object into a dict
invest_get_positions_response_dict = invest_get_positions_response_instance.to_dict()
# create an instance of InvestGetPositionsResponse from a dict
invest_get_positions_response_from_dict = InvestGetPositionsResponse.from_dict(invest_get_positions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


