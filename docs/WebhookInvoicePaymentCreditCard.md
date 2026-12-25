# WebhookInvoicePaymentCreditCard

Dados do cartão; nulo no Pix.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**installments** | **int** | Parcelas. | 
**authorization_code** | **str** | Código de autorização; nulo sem aprovação. | 
**card** | [**WebhookSubscriptionCard**](WebhookSubscriptionCard.md) | Dados do cartão usado na operação. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment_credit_card import WebhookInvoicePaymentCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePaymentCreditCard from a JSON string
webhook_invoice_payment_credit_card_instance = WebhookInvoicePaymentCreditCard.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePaymentCreditCard.to_json())

# convert the object into a dict
webhook_invoice_payment_credit_card_dict = webhook_invoice_payment_credit_card_instance.to_dict()
# create an instance of WebhookInvoicePaymentCreditCard from a dict
webhook_invoice_payment_credit_card_from_dict = WebhookInvoicePaymentCreditCard.from_dict(webhook_invoice_payment_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


