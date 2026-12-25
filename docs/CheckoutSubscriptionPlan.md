# CheckoutSubscriptionPlan


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do plano. | [optional] 
**name** | **str** | Nome do plano. | [optional] 
**description** | **str** | Descrição do plano. | [optional] 
**amount** | **int** | Valor de cada ciclo, em centavos. | [optional] 
**status** | **str** | Status do plano. | [optional] 
**recurrence** | **str** | Periodicidade da cobrança. | [optional] 
**payment_settings** | [**CheckoutPlanPaymentSettings**](CheckoutPlanPaymentSettings.md) | Como as assinaturas do plano podem ser pagas. | [optional] 
**soft_descriptor** | **str** | Texto que aparece na fatura do cartão do comprador. | [optional] 
**checkout** | [**CheckoutPlanCheckout**](CheckoutPlanCheckout.md) | Página de adesão do plano. | [optional] 
**discount** | [**CheckoutSubscriptionPlanDiscount**](CheckoutSubscriptionPlanDiscount.md) | Desconto do plano; nulo sem desconto. | [optional] 
**created_at** | **str** | Data de criação do plano. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_plan import CheckoutSubscriptionPlan

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionPlan from a JSON string
checkout_subscription_plan_instance = CheckoutSubscriptionPlan.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionPlan.to_json())

# convert the object into a dict
checkout_subscription_plan_dict = checkout_subscription_plan_instance.to_dict()
# create an instance of CheckoutSubscriptionPlan from a dict
checkout_subscription_plan_from_dict = CheckoutSubscriptionPlan.from_dict(checkout_subscription_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


