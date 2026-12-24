# Webhook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The id of the webhook | 
**url** | **str** | The url of the webhook where notifications will be sent. Must be a valid URL and https. | 
**description** | **str** | description of the webhook of what it is used for | [optional] 
**events** | [**List[WebhookEvent]**](WebhookEvent.md) | The events that the webhook will be subscribed to | 
**status** | **str** | The status of the webhook | 
**created_at** | **int** | The date and time the webhook was created in milliseconds | 
**updated_at** | **int** | The date and time the webhook was last updated in milliseconds | 
**webhook_mtls_id** | **UUID** | The id of the mTLS configuration this webhook presents when delivering, from &#x60;/v1/webhooks_settings/mtls&#x60;. Absent when the webhook does not use mTLS. | [optional] 
**webhook_oauth_id** | **UUID** | The id of the OAuth credentials this webhook authenticates with. Absent when the webhook does not use OAuth. Read the credentials themselves from &#x60;/v1/webhooks_settings/oauth/{webhookOauthId}&#x60;. | [optional] 
**webhook_custom_headers_id** | **UUID** | The id of the set of custom headers sent with this webhook&#39;s notifications. Absent when the webhook sends none. Read the set itself from &#x60;/v1/webhooks_settings/custom_headers/{webhookCustomHeadersId}&#x60;. | [optional] 

## Example

```python
from fireblocks.models.webhook import Webhook

# TODO update the JSON string below
json = "{}"
# create an instance of Webhook from a JSON string
webhook_instance = Webhook.from_json(json)
# print the JSON string representation of the object
print(Webhook.to_json())

# convert the object into a dict
webhook_dict = webhook_instance.to_dict()
# create an instance of Webhook from a dict
webhook_from_dict = Webhook.from_dict(webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


