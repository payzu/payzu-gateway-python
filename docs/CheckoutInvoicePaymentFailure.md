# CheckoutInvoicePaymentFailure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stage** | **str** | Etapa que recusou. | [optional] 
**code** | **str** | Código da recusa. | [optional] 
**message** | **str** | Orientação que você pode mostrar ao comprador. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_failure import CheckoutInvoicePaymentFailure

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentFailure from a JSON string
checkout_invoice_payment_failure_instance = CheckoutInvoicePaymentFailure.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentFailure.to_json())

# convert the object into a dict
checkout_invoice_payment_failure_dict = checkout_invoice_payment_failure_instance.to_dict()
# create an instance of CheckoutInvoicePaymentFailure from a dict
checkout_invoice_payment_failure_from_dict = CheckoutInvoicePaymentFailure.from_dict(checkout_invoice_payment_failure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


