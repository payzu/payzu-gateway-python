# PayInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | Meio de pagamento da tentativa. | 
**installments** | **int** | Número de parcelas. | [optional] 
**card_token** | **str** | Token do cartão, gerado com a chave de checkout ou pelo script de tokenização. | [optional] 
**saved_card_id** | **str** | ID do cartão salvo do cliente para pagar. | [optional] 
**save_card** | **bool** | Salva o cartão no cliente para as próximas cobranças. | [optional] 
**soft_descriptor** | **str** | Nome para este pagamento. Se enviar também credit_card.soft_descriptor, o nome do cartão terá prioridade. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) | Dados recebidos em Success após o banco autenticar o comprador. | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) | Dados para a análise antifraude. | [optional] 
**credit_card** | [**PayInvoiceRequestCreditCard**](PayInvoiceRequestCreditCard.md) | Cartão da tentativa. Depois de Success, envie authentication_id e authenticated_card_id juntos. Pague à vista em reais, sem card_token, saved_card_id, save_card ou three_d_secure. | [optional] 
**pix** | [**PayInvoiceRequestPix**](PayInvoiceRequestPix.md) | Pix da tentativa. | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 
**provider_card_token** | **str** | CardToken permanente já salvo para este cliente. Mutuamente exclusivo com card_token, payment_token e saved_card_id. | [optional] 
**cvv** | **str** | Código de segurança (CVV) opcional em cobranças com provider_card_token. | [optional] 

## Example

```python
from payzu_gateway.models.pay_invoice_request import PayInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PayInvoiceRequest from a JSON string
pay_invoice_request_instance = PayInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(PayInvoiceRequest.to_json())

# convert the object into a dict
pay_invoice_request_dict = pay_invoice_request_instance.to_dict()
# create an instance of PayInvoiceRequest from a dict
pay_invoice_request_from_dict = PayInvoiceRequest.from_dict(pay_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


