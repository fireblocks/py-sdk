# CantonCallJsCommands

The Canton JSON Ledger API `JsCommands` object (Canton 3.6), with `actAs` and `commandId` optional. Send `Numeric` and `Int64` values as JSON strings, not numbers. Fireblocks sets `userId`, `synchronizerId`, `submissionId` and the deduplication period itself; sending any of them is a 400. These fields are sent on to the ledger: `disclosedContracts`, `packageIdSelectionPreference`, `prefetchContractKeys`, `tapsMaxPasses`, `minLedgerTimeAbs` and `minLedgerTimeRel`. `workflowId` is not supported: a non-empty value is a 400, because externally signed commands have no workflow id in the Canton Ledger API (absent, `null` or `\"\"` means not set). Other `JsCommands` fields, such as `transactionFormat`, are accepted and not sent to the ledger.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commands** | [**List[CantonCallJsCommandsCommandsInner]**](CantonCallJsCommandsCommandsInner.md) | Exactly one command, &#x60;CreateCommand&#x60; or &#x60;ExerciseCommand&#x60;. The array matches Canton&#39;s &#x60;JsCommands&#x60;, but Fireblocks submits through Canton&#39;s interactive submission (external signing), which supports a single command per transaction. More than one is a 400. &#x60;CreateAndExerciseCommand&#x60; and &#x60;ExerciseByKeyCommand&#x60; are not available. | 
**command_id** | **str** | Your identifier for the command, a Canton &#x60;LedgerString&#x60;. Optional; Fireblocks generates one when it is absent. | [optional] 
**act_as** | **List[str]** | Optional. When present it must be exactly the Canton party of the vault account that signs the call. When absent the vault account&#39;s party is used. | [optional] 
**read_as** | **List[str]** | Optional. Absent, empty, or only the vault account&#39;s Canton party. | [optional] 

## Example

```python
from fireblocks.models.canton_call_js_commands import CantonCallJsCommands

# TODO update the JSON string below
json = "{}"
# create an instance of CantonCallJsCommands from a JSON string
canton_call_js_commands_instance = CantonCallJsCommands.from_json(json)
# print the JSON string representation of the object
print(CantonCallJsCommands.to_json())

# convert the object into a dict
canton_call_js_commands_dict = canton_call_js_commands_instance.to_dict()
# create an instance of CantonCallJsCommands from a dict
canton_call_js_commands_from_dict = CantonCallJsCommands.from_dict(canton_call_js_commands_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


