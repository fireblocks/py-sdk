# UtxoBoostErrorResponseOneOf


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | What is wrong with the request. | 
**status_code** | **float** | The HTTP status, 400. | [optional] 

## Example

```python
from fireblocks.models.utxo_boost_error_response_one_of import UtxoBoostErrorResponseOneOf

# TODO update the JSON string below
json = "{}"
# create an instance of UtxoBoostErrorResponseOneOf from a JSON string
utxo_boost_error_response_one_of_instance = UtxoBoostErrorResponseOneOf.from_json(json)
# print the JSON string representation of the object
print(UtxoBoostErrorResponseOneOf.to_json())

# convert the object into a dict
utxo_boost_error_response_one_of_dict = utxo_boost_error_response_one_of_instance.to_dict()
# create an instance of UtxoBoostErrorResponseOneOf from a dict
utxo_boost_error_response_one_of_from_dict = UtxoBoostErrorResponseOneOf.from_dict(utxo_boost_error_response_one_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


