# CreatePaymentLinkRequestCheckout


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_url** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_payment_link_request_checkout import CreatePaymentLinkRequestCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePaymentLinkRequestCheckout from a JSON string
create_payment_link_request_checkout_instance = CreatePaymentLinkRequestCheckout.from_json(json)
# print the JSON string representation of the object
print(CreatePaymentLinkRequestCheckout.to_json())

# convert the object into a dict
create_payment_link_request_checkout_dict = create_payment_link_request_checkout_instance.to_dict()
# create an instance of CreatePaymentLinkRequestCheckout from a dict
create_payment_link_request_checkout_from_dict = CreatePaymentLinkRequestCheckout.from_dict(create_payment_link_request_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


