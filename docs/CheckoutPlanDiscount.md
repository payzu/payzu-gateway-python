# CheckoutPlanDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Tipo do desconto. | [optional] 
**value** | **int** | Valor do desconto, em centavos ou em percentual, conforme o tipo. | [optional] 
**cycles** | **int** | Ciclos com desconto, contando a adesão. | [optional] 
**public_description** | **str** | Texto do desconto para o cliente. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_plan_discount import CheckoutPlanDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPlanDiscount from a JSON string
checkout_plan_discount_instance = CheckoutPlanDiscount.from_json(json)
# print the JSON string representation of the object
print(CheckoutPlanDiscount.to_json())

# convert the object into a dict
checkout_plan_discount_dict = checkout_plan_discount_instance.to_dict()
# create an instance of CheckoutPlanDiscount from a dict
checkout_plan_discount_from_dict = CheckoutPlanDiscount.from_dict(checkout_plan_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


