# CheckoutInvoicePayment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da tentativa. | [optional] 
**invoice_id** | **str** | ID da fatura. | [optional] 
**customer_id** | **str** | ID do cliente. | [optional] 
**charge_id** | **str** | ID da transação ligada ao pagamento; nulo até ela existir. | [optional] 
**amount** | **int** | Valor da tentativa, em centavos. | [optional] 
**currency** | **str** | Moeda do pagamento. | [optional] 
**currency_conversion** | [**CheckoutInvoicePaymentCurrencyConversion**](CheckoutInvoicePaymentCurrencyConversion.md) | Conversão para reais; só vem no pagamento em moeda estrangeira. | [optional] 
**fraud_analysis** | [**CheckoutInvoicePaymentFraudAnalysis**](CheckoutInvoicePaymentFraudAnalysis.md) | Resultado da análise antifraude. | [optional] 
**status** | **str** | Status da tentativa. | [optional] 
**method** | **str** | Meio de pagamento. | [optional] 
**installments** | **int** | Número de parcelas. | [optional] 
**card_brand** | **str** | Bandeira do cartão. | [optional] 
**saved_card_id** | **str** | ID do cartão salvo usado. | [optional] 
**expires_at** | **str** | Data em que a tentativa expira. | [optional] 
**paid_at** | **str** | Data e hora do pagamento. | [optional] 
**failed_at** | **str** | Data e hora da recusa. | [optional] 
**canceled_at** | **str** | Data do cancelamento da tentativa. | [optional] 
**failure_code** | **str** | Código do erro da tentativa. | [optional] 
**failure_message** | **str** | Mensagem do erro da tentativa. | [optional] 
**failure** | [**CheckoutInvoicePaymentFailure**](CheckoutInvoicePaymentFailure.md) | Motivo da recusa; nulo fora de failed. | [optional] 
**pix** | [**CheckoutInvoicePaymentPix**](CheckoutInvoicePaymentPix.md) | Dados do Pix; só vem no pagamento com Pix. | [optional] 
**credit_card** | [**CheckoutInvoicePaymentCreditCard**](CheckoutInvoicePaymentCreditCard.md) | Dados do cartão; só vem no pagamento com cartão. | [optional] 
**boleto** | [**CheckoutInvoicePaymentBoleto**](CheckoutInvoicePaymentBoleto.md) | Dados do boleto; só vem no pagamento com boleto. | [optional] 
**created_at** | **str** | Data e hora da tentativa. | [optional] 
**updated_at** | **str** | Data da última alteração. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment import CheckoutInvoicePayment

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePayment from a JSON string
checkout_invoice_payment_instance = CheckoutInvoicePayment.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePayment.to_json())

# convert the object into a dict
checkout_invoice_payment_dict = checkout_invoice_payment_instance.to_dict()
# create an instance of CheckoutInvoicePayment from a dict
checkout_invoice_payment_from_dict = CheckoutInvoicePayment.from_dict(checkout_invoice_payment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


