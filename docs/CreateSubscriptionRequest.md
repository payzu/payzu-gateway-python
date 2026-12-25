# CreateSubscriptionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan_id** | **str** | ID do plano. | 
**customer_id** | **str** | ID de um cliente cadastrado. | 
**payment_method** | **str** | Meio de pagamento da assinatura. | 
**card_id** | **str** | ID do cartão salvo do cliente. | [optional] 
**card_token** | **str** | Token do cartão, gerado com a chave de checkout ou pelo script de tokenização. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) | Dados recebidos em Success após o banco autenticar o comprador. | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) | Dados para a análise antifraude. | [optional] 
**credit_card** | [**CreateSubscriptionRequestCreditCard**](CreateSubscriptionRequestCreditCard.md) | Cartão da assinatura. | [optional] 
**code** | **str** | Seu código para a assinatura. | [optional] 
**charge_now** | **bool** | Cobra a primeira fatura na hora, com o cartão da assinatura. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.create_subscription_request import CreateSubscriptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSubscriptionRequest from a JSON string
create_subscription_request_instance = CreateSubscriptionRequest.from_json(json)
# print the JSON string representation of the object
print(CreateSubscriptionRequest.to_json())

# convert the object into a dict
create_subscription_request_dict = create_subscription_request_instance.to_dict()
# create an instance of CreateSubscriptionRequest from a dict
create_subscription_request_from_dict = CreateSubscriptionRequest.from_dict(create_subscription_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


