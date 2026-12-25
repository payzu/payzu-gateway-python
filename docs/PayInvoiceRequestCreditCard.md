# PayInvoiceRequestCreditCard

Cartão da tentativa. Depois de Success, envie authentication_id e authenticated_card_id juntos. Pague à vista em reais, sem card_token, saved_card_id, save_card ou three_d_secure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card_token** | **str** |  | [optional] 
**saved_card_id** | **str** |  | [optional] 
**save_card** | **bool** |  | [optional] 
**installments** | **int** |  | [optional] 
**soft_descriptor** | **str** | Nome para esta tentativa no cartão. Tem prioridade sobre os demais campos soft_descriptor. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) |  | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) |  | [optional] 
**authentication_id** | **str** | ID da sessão 3DS concluída para este pedido. | [optional] 
**authenticated_card_id** | **str** | ID do cartão salvo usado nessa autenticação. | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 
**provider_card_token** | **str** | CardToken permanente já salvo para este cliente. Mutuamente exclusivo com card_token, payment_token e saved_card_id. | [optional] 
**cvv** | **str** | Código de segurança (CVV) opcional em cobranças com provider_card_token. | [optional] 

## Example

```python
from payzu_gateway.models.pay_invoice_request_credit_card import PayInvoiceRequestCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of PayInvoiceRequestCreditCard from a JSON string
pay_invoice_request_credit_card_instance = PayInvoiceRequestCreditCard.from_json(json)
# print the JSON string representation of the object
print(PayInvoiceRequestCreditCard.to_json())

# convert the object into a dict
pay_invoice_request_credit_card_dict = pay_invoice_request_credit_card_instance.to_dict()
# create an instance of PayInvoiceRequestCreditCard from a dict
pay_invoice_request_credit_card_from_dict = PayInvoiceRequestCreditCard.from_dict(pay_invoice_request_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


