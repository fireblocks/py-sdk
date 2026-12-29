# FundsAssessmentSummary

Funds assessment status without details. Retrieve a single bulk transfer for the full assessment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**FundsAssessmentStatus**](FundsAssessmentStatus.md) |  | 

## Example

```python
from fireblocks.models.funds_assessment_summary import FundsAssessmentSummary

# TODO update the JSON string below
json = "{}"
# create an instance of FundsAssessmentSummary from a JSON string
funds_assessment_summary_instance = FundsAssessmentSummary.from_json(json)
# print the JSON string representation of the object
print(FundsAssessmentSummary.to_json())

# convert the object into a dict
funds_assessment_summary_dict = funds_assessment_summary_instance.to_dict()
# create an instance of FundsAssessmentSummary from a dict
funds_assessment_summary_from_dict = FundsAssessmentSummary.from_dict(funds_assessment_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


