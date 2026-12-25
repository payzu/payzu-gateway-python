# CheckoutInvoiceCheckout

Para onde a página da fatura leva o cliente.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | [optional] 
**cancel_url** | **str** | Página que o comprador vê ao desistir do pagamento. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_checkout import CheckoutInvoiceCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceCheckout from a JSON string
checkout_invoice_checkout_instance = CheckoutInvoiceCheckout.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceCheckout.to_json())

# convert the object into a dict
checkout_invoice_checkout_dict = checkout_invoice_checkout_instance.to_dict()
# create an instance of CheckoutInvoiceCheckout from a dict
checkout_invoice_checkout_from_dict = CheckoutInvoiceCheckout.from_dict(checkout_invoice_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


