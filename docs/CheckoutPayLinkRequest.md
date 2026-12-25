# CheckoutPayLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | Meio de pagamento escolhido. | 
**installments** | **int** | Parcelas no cartão. | [optional] 
**card_token** | **str** | Token gerado em POST /v2/cards/tokens. | [optional] 
**customer** | [**CreateInvoiceRequestCustomer**](CreateInvoiceRequestCustomer.md) | Dados do comprador. | 
**address** | [**CustomerAddressRequest**](CustomerAddressRequest.md) | Endereço do comprador, usado quando não enviado em customer.address. | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) | Dados recebidos em Success após o banco autenticar o comprador. | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) | Dados para a análise antifraude. | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_pay_link_request import CheckoutPayLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPayLinkRequest from a JSON string
checkout_pay_link_request_instance = CheckoutPayLinkRequest.from_json(json)
# print the JSON string representation of the object
print(CheckoutPayLinkRequest.to_json())

# convert the object into a dict
checkout_pay_link_request_dict = checkout_pay_link_request_instance.to_dict()
# create an instance of CheckoutPayLinkRequest from a dict
checkout_pay_link_request_from_dict = CheckoutPayLinkRequest.from_dict(checkout_pay_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


