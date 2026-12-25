# CheckoutSubscriptionCustomer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do cliente. | [optional] 
**name** | **str** | Nome do cliente. | [optional] 
**email** | **str** | E-mail do cliente. | [optional] 
**phone** | **str** | Celular do cliente. | [optional] 
**document** | **str** | CPF ou CNPJ do cliente. | [optional] 
**document_type** | **str** | Tipo do documento. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_customer import CheckoutSubscriptionCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionCustomer from a JSON string
checkout_subscription_customer_instance = CheckoutSubscriptionCustomer.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionCustomer.to_json())

# convert the object into a dict
checkout_subscription_customer_dict = checkout_subscription_customer_instance.to_dict()
# create an instance of CheckoutSubscriptionCustomer from a dict
checkout_subscription_customer_from_dict = CheckoutSubscriptionCustomer.from_dict(checkout_subscription_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


