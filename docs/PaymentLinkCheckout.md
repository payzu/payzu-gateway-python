# PaymentLinkCheckout


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_url** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_link_checkout import PaymentLinkCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkCheckout from a JSON string
payment_link_checkout_instance = PaymentLinkCheckout.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkCheckout.to_json())

# convert the object into a dict
payment_link_checkout_dict = payment_link_checkout_instance.to_dict()
# create an instance of PaymentLinkCheckout from a dict
payment_link_checkout_from_dict = PaymentLinkCheckout.from_dict(payment_link_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


