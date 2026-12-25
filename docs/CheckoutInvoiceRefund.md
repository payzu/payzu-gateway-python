# CheckoutInvoiceRefund


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do estorno. | [optional] 
**origin** | **str** | Origem do estorno. | [optional] 
**status** | **str** | Status do estorno. | [optional] 
**amount** | **int** | Valor estornado, em centavos. | [optional] 
**currency** | **str** | Moeda do estorno. | [optional] 
**requested_at** | **str** | Data e hora do pedido. | [optional] 
**confirmed_at** | **str** | Data e hora da confirmação. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_refund import CheckoutInvoiceRefund

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceRefund from a JSON string
checkout_invoice_refund_instance = CheckoutInvoiceRefund.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceRefund.to_json())

# convert the object into a dict
checkout_invoice_refund_dict = checkout_invoice_refund_instance.to_dict()
# create an instance of CheckoutInvoiceRefund from a dict
checkout_invoice_refund_from_dict = CheckoutInvoiceRefund.from_dict(checkout_invoice_refund_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


