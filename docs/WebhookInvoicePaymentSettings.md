# WebhookInvoicePaymentSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** | Meios aceitos. | 
**credit_card** | [**PaymentLinkPaymentSettingsCreditCard**](PaymentLinkPaymentSettingsCreditCard.md) | Regras do cartão; nulo sem cartão. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment_settings import WebhookInvoicePaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePaymentSettings from a JSON string
webhook_invoice_payment_settings_instance = WebhookInvoicePaymentSettings.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePaymentSettings.to_json())

# convert the object into a dict
webhook_invoice_payment_settings_dict = webhook_invoice_payment_settings_instance.to_dict()
# create an instance of WebhookInvoicePaymentSettings from a dict
webhook_invoice_payment_settings_from_dict = WebhookInvoicePaymentSettings.from_dict(webhook_invoice_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


