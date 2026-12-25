# CheckoutPayInvoiceRequestCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **str** |  | 
**expiration** | **str** |  | 
**cvv** | **str** |  | [optional] 
**holder_name** | **str** |  | 
**holder_document** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.checkout_pay_invoice_request_card import CheckoutPayInvoiceRequestCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPayInvoiceRequestCard from a JSON string
checkout_pay_invoice_request_card_instance = CheckoutPayInvoiceRequestCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutPayInvoiceRequestCard.to_json())

# convert the object into a dict
checkout_pay_invoice_request_card_dict = checkout_pay_invoice_request_card_instance.to_dict()
# create an instance of CheckoutPayInvoiceRequestCard from a dict
checkout_pay_invoice_request_card_from_dict = CheckoutPayInvoiceRequestCard.from_dict(checkout_pay_invoice_request_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


