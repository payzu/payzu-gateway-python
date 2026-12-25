# CheckoutInvoicePaymentCreditCard

Dados do cartão; só vem no pagamento com cartão.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**installments** | **int** | Parcelas. | [optional] 
**authorization_code** | **str** | Código de autorização; nulo sem aprovação. | [optional] 
**soft_descriptor** | **str** | Texto que aparece na fatura do cartão do comprador. | [optional] 
**card** | [**CheckoutInvoicePaymentCard**](CheckoutInvoicePaymentCard.md) | Dados do cartão usado na operação. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_credit_card import CheckoutInvoicePaymentCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentCreditCard from a JSON string
checkout_invoice_payment_credit_card_instance = CheckoutInvoicePaymentCreditCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentCreditCard.to_json())

# convert the object into a dict
checkout_invoice_payment_credit_card_dict = checkout_invoice_payment_credit_card_instance.to_dict()
# create an instance of CheckoutInvoicePaymentCreditCard from a dict
checkout_invoice_payment_credit_card_from_dict = CheckoutInvoicePaymentCreditCard.from_dict(checkout_invoice_payment_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


