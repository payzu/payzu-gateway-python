# CreateInvoiceRequestPayment

Tentativa de pagamento na criação; sem ela, o cliente paga pela url.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** |  | 
**installments** | **int** |  | [optional] 
**card_token** | **str** |  | [optional] 
**saved_card_id** | **str** |  | [optional] 
**save_card** | **bool** |  | [optional] 
**soft_descriptor** | **str** | Nome para este pagamento. Se enviar também credit_card.soft_descriptor, o nome do cartão terá prioridade. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) |  | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) |  | [optional] 
**credit_card** | [**CreateInvoiceRequestPaymentCreditCard**](CreateInvoiceRequestPaymentCreditCard.md) | Cartão da tentativa. Depois de Success, envie authentication_id e authenticated_card_id juntos. Pague à vista em reais, sem card_token, saved_card_id, save_card ou three_d_secure. | [optional] 
**pix** | [**PayInvoiceRequestPix**](PayInvoiceRequestPix.md) |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_payment import CreateInvoiceRequestPayment

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestPayment from a JSON string
create_invoice_request_payment_instance = CreateInvoiceRequestPayment.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestPayment.to_json())

# convert the object into a dict
create_invoice_request_payment_dict = create_invoice_request_payment_instance.to_dict()
# create an instance of CreateInvoiceRequestPayment from a dict
create_invoice_request_payment_from_dict = CreateInvoiceRequestPayment.from_dict(create_invoice_request_payment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


