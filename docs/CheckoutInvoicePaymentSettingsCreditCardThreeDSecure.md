# CheckoutInvoicePaymentSettingsCreditCardThreeDSecure

Disponibilidade e exigência do 3D Secure para a compra.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Indica se a loja pode autenticar o comprador pelo 3DS. | [optional] 
**required** | **bool** | Se for true, autentique o comprador antes de cobrar. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_settings_credit_card_three_d_secure import CheckoutInvoicePaymentSettingsCreditCardThreeDSecure

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentSettingsCreditCardThreeDSecure from a JSON string
checkout_invoice_payment_settings_credit_card_three_d_secure_instance = CheckoutInvoicePaymentSettingsCreditCardThreeDSecure.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentSettingsCreditCardThreeDSecure.to_json())

# convert the object into a dict
checkout_invoice_payment_settings_credit_card_three_d_secure_dict = checkout_invoice_payment_settings_credit_card_three_d_secure_instance.to_dict()
# create an instance of CheckoutInvoicePaymentSettingsCreditCardThreeDSecure from a dict
checkout_invoice_payment_settings_credit_card_three_d_secure_from_dict = CheckoutInvoicePaymentSettingsCreditCardThreeDSecure.from_dict(checkout_invoice_payment_settings_credit_card_three_d_secure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


