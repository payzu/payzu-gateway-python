# CheckoutInvoicePaymentBoleto

Dados do boleto; só vem no pagamento com boleto.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Endereço do boleto. | [optional] 
**digitable_line** | **str** | Linha digitável do boleto. | [optional] 
**barcode** | **str** | Código de barras do boleto. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_boleto import CheckoutInvoicePaymentBoleto

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentBoleto from a JSON string
checkout_invoice_payment_boleto_instance = CheckoutInvoicePaymentBoleto.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentBoleto.to_json())

# convert the object into a dict
checkout_invoice_payment_boleto_dict = checkout_invoice_payment_boleto_instance.to_dict()
# create an instance of CheckoutInvoicePaymentBoleto from a dict
checkout_invoice_payment_boleto_from_dict = CheckoutInvoicePaymentBoleto.from_dict(checkout_invoice_payment_boleto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


