# CheckoutSubscriptionBilling

Ciclos de cobrança.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**anchor_at** | **str** | Data de referência dos ciclos. | [optional] 
**next_at** | **str** | Data do próximo ciclo; nula na assinatura cancelada. | [optional] 
**canceled_at** | **str** | Data e hora do cancelamento. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_billing import CheckoutSubscriptionBilling

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionBilling from a JSON string
checkout_subscription_billing_instance = CheckoutSubscriptionBilling.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionBilling.to_json())

# convert the object into a dict
checkout_subscription_billing_dict = checkout_subscription_billing_instance.to_dict()
# create an instance of CheckoutSubscriptionBilling from a dict
checkout_subscription_billing_from_dict = CheckoutSubscriptionBilling.from_dict(checkout_subscription_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


