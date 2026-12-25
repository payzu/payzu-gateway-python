# CheckoutPayInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | Meio de pagamento. | 
**installments** | **int** | Número de parcelas. | [optional] 
**card_token** | **str** | Token do cartão, gerado com a chave de checkout ou pelo script de tokenização. | [optional] 
**customer** | [**CreateInvoiceRequestCustomer**](CreateInvoiceRequestCustomer.md) | Dados de quem paga, só na fatura sem cliente. | [optional] 
**address** | [**CustomerAddressRequest**](CustomerAddressRequest.md) | Endereço de cobrança do cartão, quando o cliente não tem endereço no cadastro. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) | Dados recebidos em Success após o banco autenticar o comprador. | [optional] 
**credit_card** | [**CheckoutPayInvoiceRequestCreditCard**](CheckoutPayInvoiceRequestCreditCard.md) | Dados do cartão usado na operação. | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) | Dados para a análise antifraude. | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_pay_invoice_request import CheckoutPayInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPayInvoiceRequest from a JSON string
checkout_pay_invoice_request_instance = CheckoutPayInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(CheckoutPayInvoiceRequest.to_json())

# convert the object into a dict
checkout_pay_invoice_request_dict = checkout_pay_invoice_request_instance.to_dict()
# create an instance of CheckoutPayInvoiceRequest from a dict
checkout_pay_invoice_request_from_dict = CheckoutPayInvoiceRequest.from_dict(checkout_pay_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


