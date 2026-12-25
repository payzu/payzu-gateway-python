# CheckoutPlan


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do plano. | 
**name** | **str** | Nome do plano. | 
**description** | **str** | Descrição do plano. | 
**amount** | **int** | Valor de cada ciclo, em centavos. | 
**recurrence** | **str** | Periodicidade da cobrança. | 
**payment_settings** | [**CheckoutPlanPaymentSettings**](CheckoutPlanPaymentSettings.md) | Como as assinaturas do plano podem ser pagas. | 
**checkout** | [**CheckoutPlanCheckout**](CheckoutPlanCheckout.md) | Página de adesão do plano. | 
**merchant** | [**CheckoutInvoiceMerchant**](CheckoutInvoiceMerchant.md) | Quem recebe o pagamento. | 
**discount** | [**CheckoutPlanDiscount**](CheckoutPlanDiscount.md) | Desconto dos primeiros ciclos de cada assinatura, contando a adesão; nulo sem desconto. | 

## Example

```python
from payzu_gateway.models.checkout_plan import CheckoutPlan

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPlan from a JSON string
checkout_plan_instance = CheckoutPlan.from_json(json)
# print the JSON string representation of the object
print(CheckoutPlan.to_json())

# convert the object into a dict
checkout_plan_dict = checkout_plan_instance.to_dict()
# create an instance of CheckoutPlan from a dict
checkout_plan_from_dict = CheckoutPlan.from_dict(checkout_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


