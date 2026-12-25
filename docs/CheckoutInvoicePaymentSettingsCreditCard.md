# CheckoutInvoicePaymentSettingsCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_installments** | **int** | Máximo de parcelas no cartão. | [optional] 
**three_d_secure** | [**CheckoutInvoicePaymentSettingsCreditCardThreeDSecure**](CheckoutInvoicePaymentSettingsCreditCardThreeDSecure.md) | Disponibilidade e exigência do 3D Secure para a compra. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_settings_credit_card import CheckoutInvoicePaymentSettingsCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentSettingsCreditCard from a JSON string
checkout_invoice_payment_settings_credit_card_instance = CheckoutInvoicePaymentSettingsCreditCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentSettingsCreditCard.to_json())

# convert the object into a dict
checkout_invoice_payment_settings_credit_card_dict = checkout_invoice_payment_settings_credit_card_instance.to_dict()
# create an instance of CheckoutInvoicePaymentSettingsCreditCard from a dict
checkout_invoice_payment_settings_credit_card_from_dict = CheckoutInvoicePaymentSettingsCreditCard.from_dict(checkout_invoice_payment_settings_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


