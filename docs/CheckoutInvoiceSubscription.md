# CheckoutInvoiceSubscription


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da assinatura. | [optional] 
**code** | **str** | Código curto da assinatura. | [optional] 
**name** | **str** | Nome da assinatura. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_subscription import CheckoutInvoiceSubscription

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceSubscription from a JSON string
checkout_invoice_subscription_instance = CheckoutInvoiceSubscription.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceSubscription.to_json())

# convert the object into a dict
checkout_invoice_subscription_dict = checkout_invoice_subscription_instance.to_dict()
# create an instance of CheckoutInvoiceSubscription from a dict
checkout_invoice_subscription_from_dict = CheckoutInvoiceSubscription.from_dict(checkout_invoice_subscription_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


