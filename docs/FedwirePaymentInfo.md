# FedwirePaymentInfo

Fedwire payment information for US domestic wire transfers (USD). Unlike US_WIRE, no SWIFT code or bank address is used.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rail** | **str** | The payment rail type for Fedwire transfers | 
**addressing_system** | **str** | The addressing system used for Fedwire transfers | 
**account_holder_given_name** | **str** | The given name (first name) of the account holder | 
**account_holder_surname** | **str** | The surname (last name) of the account holder (optional) | [optional] 
**account_number** | **str** | The bank account number | 
**routing_number** | **str** | The U.S. ABA routing number (exactly 9 digits) | 
**bank_name** | **str** | The name of the bank | 

## Example

```python
from fireblocks.models.fedwire_payment_info import FedwirePaymentInfo

# TODO update the JSON string below
json = "{}"
# create an instance of FedwirePaymentInfo from a JSON string
fedwire_payment_info_instance = FedwirePaymentInfo.from_json(json)
# print the JSON string representation of the object
print(FedwirePaymentInfo.to_json())

# convert the object into a dict
fedwire_payment_info_dict = fedwire_payment_info_instance.to_dict()
# create an instance of FedwirePaymentInfo from a dict
fedwire_payment_info_from_dict = FedwirePaymentInfo.from_dict(fedwire_payment_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


