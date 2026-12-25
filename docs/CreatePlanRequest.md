# CreatePlanRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome do plano. | 
**description** | **str** | Descrição do plano. | [optional] 
**amount** | **int** | Valor de cada ciclo, em centavos. | 
**recurrence** | **str** | Periodicidade da cobrança. | 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 
**payment_settings** | [**CreatePlanRequestPaymentSettings**](CreatePlanRequestPaymentSettings.md) | Como as assinaturas do plano podem ser pagas. | [optional] 
**soft_descriptor** | **str** | Nome da loja na fatura do cartão de quem assina o plano. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**settings** | [**CreatePlanRequestSettings**](CreatePlanRequestSettings.md) | Configurações do plano no checkout. | [optional] 
**checkout** | [**CreatePlanRequestSettings**](CreatePlanRequestSettings.md) | Página de adesão do plano. | [optional] 
**discount** | [**CreatePlanRequestDiscount**](CreatePlanRequestDiscount.md) | Desconto dos primeiros ciclos de cada assinatura. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 

## Example

```python
from payzu_gateway.models.create_plan_request import CreatePlanRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePlanRequest from a JSON string
create_plan_request_instance = CreatePlanRequest.from_json(json)
# print the JSON string representation of the object
print(CreatePlanRequest.to_json())

# convert the object into a dict
create_plan_request_dict = create_plan_request_instance.to_dict()
# create an instance of CreatePlanRequest from a dict
create_plan_request_from_dict = CreatePlanRequest.from_dict(create_plan_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


