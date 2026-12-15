# GetOmnibusBalancesResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | The total number of addresses matching the request (respecting &#x60;search&#x60; and &#x60;excludeZeroBalances&#x60;, ignoring pagination). With &#x60;excludeZeroBalances&#x60;, only addresses whose available balance is above 0 are counted. Returned only on the first page. | [optional] 
**data** | [**List[OmnibusAddressBalances]**](OmnibusAddressBalances.md) | A page of per-address balances | 
**next** | **str** | The cursor for the next page. Absent on the last page. | [optional] 

## Example

```python
from fireblocks.models.get_omnibus_balances_response import GetOmnibusBalancesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetOmnibusBalancesResponse from a JSON string
get_omnibus_balances_response_instance = GetOmnibusBalancesResponse.from_json(json)
# print the JSON string representation of the object
print(GetOmnibusBalancesResponse.to_json())

# convert the object into a dict
get_omnibus_balances_response_dict = get_omnibus_balances_response_instance.to_dict()
# create an instance of GetOmnibusBalancesResponse from a dict
get_omnibus_balances_response_from_dict = GetOmnibusBalancesResponse.from_dict(get_omnibus_balances_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


