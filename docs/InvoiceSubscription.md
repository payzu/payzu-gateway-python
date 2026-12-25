# InvoiceSubscription


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**code** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_subscription import InvoiceSubscription

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSubscription from a JSON string
invoice_subscription_instance = InvoiceSubscription.from_json(json)
# print the JSON string representation of the object
print(InvoiceSubscription.to_json())

# convert the object into a dict
invoice_subscription_dict = invoice_subscription_instance.to_dict()
# create an instance of InvoiceSubscription from a dict
invoice_subscription_from_dict = InvoiceSubscription.from_dict(invoice_subscription_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


