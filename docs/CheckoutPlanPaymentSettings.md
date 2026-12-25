# CheckoutPlanPaymentSettings

Como as assinaturas do plano podem ser pagas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_plan_payment_settings import CheckoutPlanPaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPlanPaymentSettings from a JSON string
checkout_plan_payment_settings_instance = CheckoutPlanPaymentSettings.from_json(json)
# print the JSON string representation of the object
print(CheckoutPlanPaymentSettings.to_json())

# convert the object into a dict
checkout_plan_payment_settings_dict = checkout_plan_payment_settings_instance.to_dict()
# create an instance of CheckoutPlanPaymentSettings from a dict
checkout_plan_payment_settings_from_dict = CheckoutPlanPaymentSettings.from_dict(checkout_plan_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


