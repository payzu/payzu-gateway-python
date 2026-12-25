# CheckoutCreateSubscriptionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan_id** | **str** | ID do plano. | 
**payment_method** | **str** | Meio de pagamento da assinatura. | 
**card_token** | **str** | Token do cartão, gerado com a chave de checkout ou pelo script de tokenização. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) | Dados recebidos em Success após o banco autenticar o comprador. | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) | Dados para a análise antifraude. | [optional] 
**credit_card** | [**CheckoutCreateSubscriptionRequestCreditCard**](CheckoutCreateSubscriptionRequestCreditCard.md) | Dados do cartão na adesão pelo checkout (card_token, three_d_secure e fraud_analysis). | [optional] 
**customer** | [**CreateInvoiceRequestCustomer**](CreateInvoiceRequestCustomer.md) | Dados de quem assina. | 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_create_subscription_request import CheckoutCreateSubscriptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutCreateSubscriptionRequest from a JSON string
checkout_create_subscription_request_instance = CheckoutCreateSubscriptionRequest.from_json(json)
# print the JSON string representation of the object
print(CheckoutCreateSubscriptionRequest.to_json())

# convert the object into a dict
checkout_create_subscription_request_dict = checkout_create_subscription_request_instance.to_dict()
# create an instance of CheckoutCreateSubscriptionRequest from a dict
checkout_create_subscription_request_from_dict = CheckoutCreateSubscriptionRequest.from_dict(checkout_create_subscription_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


