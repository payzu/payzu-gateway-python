# CheckoutPaymentLinkCheckout

Aparência da página do link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_payment_link_checkout import CheckoutPaymentLinkCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPaymentLinkCheckout from a JSON string
checkout_payment_link_checkout_instance = CheckoutPaymentLinkCheckout.from_json(json)
# print the JSON string representation of the object
print(CheckoutPaymentLinkCheckout.to_json())

# convert the object into a dict
checkout_payment_link_checkout_dict = checkout_payment_link_checkout_instance.to_dict()
# create an instance of CheckoutPaymentLinkCheckout from a dict
checkout_payment_link_checkout_from_dict = CheckoutPaymentLinkCheckout.from_dict(checkout_payment_link_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


