# CheckoutInvoicePaymentCurrencyConversion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rate** | **str** | Cotação usada na conversão. | [optional] 
**original_amount** | **int** | Valor na moeda estrangeira, em centavos. | [optional] 
**converted_amount** | **int** | Valor convertido em reais, em centavos. | [optional] 
**target_currency** | **str** | Moeda de destino da conversão. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_currency_conversion import CheckoutInvoicePaymentCurrencyConversion

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentCurrencyConversion from a JSON string
checkout_invoice_payment_currency_conversion_instance = CheckoutInvoicePaymentCurrencyConversion.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentCurrencyConversion.to_json())

# convert the object into a dict
checkout_invoice_payment_currency_conversion_dict = checkout_invoice_payment_currency_conversion_instance.to_dict()
# create an instance of CheckoutInvoicePaymentCurrencyConversion from a dict
checkout_invoice_payment_currency_conversion_from_dict = CheckoutInvoicePaymentCurrencyConversion.from_dict(checkout_invoice_payment_currency_conversion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


