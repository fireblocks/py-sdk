# FundsAssessment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**FundsAssessmentStatus**](FundsAssessmentStatus.md) |  | 
**checked_at** | **datetime** | When the funds were checked. | [optional] 
**balances** | [**List[FundsBalance]**](FundsBalance.md) | Per-source, per-asset balance results. | 
**fee_checks** | [**List[FundsFeeCheck]**](FundsFeeCheck.md) | Per-source, per-asset fee check results. | 
**issues** | [**List[FundsIssue]**](FundsIssue.md) | Issues found while assessing funds. | 
**blocked_transfer_request_count** | **int** | Number of transfer requests blocked by the funds assessment. | [optional] 

## Example

```python
from fireblocks.models.funds_assessment import FundsAssessment

# TODO update the JSON string below
json = "{}"
# create an instance of FundsAssessment from a JSON string
funds_assessment_instance = FundsAssessment.from_json(json)
# print the JSON string representation of the object
print(FundsAssessment.to_json())

# convert the object into a dict
funds_assessment_dict = funds_assessment_instance.to_dict()
# create an instance of FundsAssessment from a dict
funds_assessment_from_dict = FundsAssessment.from_dict(funds_assessment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


