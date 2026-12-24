# FedwireAddress

US domestic wire (Fedwire) beneficiary account. Unlike `USWireAddress` (international wire) it carries no SWIFT code and no bank address. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_holder** | [**AccountHolderDetails**](AccountHolderDetails.md) |  | 
**bank_name** | **str** | Name of the recipient&#39;s bank | 
**bank_account_number** | **str** | Recipient bank account number | 
**routing_number** | **str** | ABA routing number identifying the recipient&#39;s bank (exactly 9 digits) | 

## Example

```python
from fireblocks.models.fedwire_address import FedwireAddress

# TODO update the JSON string below
json = "{}"
# create an instance of FedwireAddress from a JSON string
fedwire_address_instance = FedwireAddress.from_json(json)
# print the JSON string representation of the object
print(FedwireAddress.to_json())

# convert the object into a dict
fedwire_address_dict = fedwire_address_instance.to_dict()
# create an instance of FedwireAddress from a dict
fedwire_address_from_dict = FedwireAddress.from_dict(fedwire_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


