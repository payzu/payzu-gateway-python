# CheckoutPlanCheckout

Página de adesão do plano.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** | Slug do plano na url da página. | [optional] 
**redirect_url** | **str** | Página que o cliente vê depois de pagar a adesão. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_plan_checkout import CheckoutPlanCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPlanCheckout from a JSON string
checkout_plan_checkout_instance = CheckoutPlanCheckout.from_json(json)
# print the JSON string representation of the object
print(CheckoutPlanCheckout.to_json())

# convert the object into a dict
checkout_plan_checkout_dict = checkout_plan_checkout_instance.to_dict()
# create an instance of CheckoutPlanCheckout from a dict
checkout_plan_checkout_from_dict = CheckoutPlanCheckout.from_dict(checkout_plan_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


