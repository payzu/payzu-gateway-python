# CheckoutInvoiceItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | Descrição do item. | [optional] 
**name** | **str** | Nome do item. | [optional] 
**sku** | **str** | Seu código do item. | [optional] 
**amount** | **int** | Preço unitário do item, em centavos. | [optional] 
**unit_price** | **int** | Preço unitário, em centavos. | [optional] 
**quantity** | **int** | Quantidade. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_item import CheckoutInvoiceItem

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceItem from a JSON string
checkout_invoice_item_instance = CheckoutInvoiceItem.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceItem.to_json())

# convert the object into a dict
checkout_invoice_item_dict = checkout_invoice_item_instance.to_dict()
# create an instance of CheckoutInvoiceItem from a dict
checkout_invoice_item_from_dict = CheckoutInvoiceItem.from_dict(checkout_invoice_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


