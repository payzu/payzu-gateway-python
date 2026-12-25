# UpdatePlanRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome do plano. | [optional] 
**description** | **str** | Descrição do plano. | [optional] 
**amount** | **int** | Valor de cada ciclo, em centavos. | [optional] 
**status** | **str** | active vende o plano; inactive tira de venda. | [optional] 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 
**payment_settings** | [**CreatePlanRequestPaymentSettings**](CreatePlanRequestPaymentSettings.md) | Como as assinaturas do plano podem ser pagas. | [optional] 
**soft_descriptor** | **str** | Nome da loja na fatura do cartão de quem assina o plano. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**settings** | [**CreatePlanRequestSettings**](CreatePlanRequestSettings.md) | Configurações do plano no checkout. | [optional] 
**checkout** | [**CreatePlanRequestSettings**](CreatePlanRequestSettings.md) | Página de adesão do plano. | [optional] 
**discount** | [**UpdatePlanRequestDiscount**](UpdatePlanRequestDiscount.md) | Novo desconto dos primeiros ciclos; nulo tira o desconto. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 

## Example

```python
from payzu_gateway.models.update_plan_request import UpdatePlanRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePlanRequest from a JSON string
update_plan_request_instance = UpdatePlanRequest.from_json(json)
# print the JSON string representation of the object
print(UpdatePlanRequest.to_json())

# convert the object into a dict
update_plan_request_dict = update_plan_request_instance.to_dict()
# create an instance of UpdatePlanRequest from a dict
update_plan_request_from_dict = UpdatePlanRequest.from_dict(update_plan_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


