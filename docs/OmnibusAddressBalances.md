# OmnibusAddressBalances


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The deposit address | 
**index** | **int** | The index of the deposit address within the omnibus account | 
**description** | **str** | The caller-supplied label of the address. Absent when no label was set. | [optional] 
**last_deposit_at** | **int** | The time of the last recorded deposit of the asset at the address, in epoch milliseconds. Returned only when &#x60;sortBy&#x60; or &#x60;excludeZeroBalances&#x60; is set, and absent when no deposit was recorded. | [optional] 
**assets** | [**List[OmnibusAssetBalance]**](OmnibusAssetBalance.md) | The balance of the requested asset at the address | 

## Example

```python
from fireblocks.models.omnibus_address_balances import OmnibusAddressBalances

# TODO update the JSON string below
json = "{}"
# create an instance of OmnibusAddressBalances from a JSON string
omnibus_address_balances_instance = OmnibusAddressBalances.from_json(json)
# print the JSON string representation of the object
print(OmnibusAddressBalances.to_json())

# convert the object into a dict
omnibus_address_balances_dict = omnibus_address_balances_instance.to_dict()
# create an instance of OmnibusAddressBalances from a dict
omnibus_address_balances_from_dict = OmnibusAddressBalances.from_dict(omnibus_address_balances_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


