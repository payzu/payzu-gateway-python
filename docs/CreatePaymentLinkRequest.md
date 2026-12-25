# CreatePaymentLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome exibido na página de pagamento. | 
**description** | **str** | Descrição opcional do link. | [optional] 
**amount** | **int** | Valor, em centavos. | 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 
**payment_settings** | [**CreateInvoiceRequestPaymentSettings**](CreateInvoiceRequestPaymentSettings.md) | Como o link pode ser pago. | [optional] 
**installments** | **int** | Máximo de parcelas no cartão. | [optional] 
**boleto_due_days** | **int** | Dias até o vencimento do boleto gerado pelo link. | [optional] 
**max_payments** | **int** | Limite máximo de pagamentos pagos neste link. | [optional] 
**external_reference** | **str** | Sua referência do link. | [optional] 
**soft_descriptor** | **str** | Nome que o comprador verá na fatura do cartão. As faturas criadas pelo link herdam esse nome. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**expires_at** | **datetime** | Data de expiração. | [optional] 
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | [optional] 
**checkout** | [**CreatePaymentLinkRequestCheckout**](CreatePaymentLinkRequestCheckout.md) | Para onde a página do link leva o cliente. | [optional] 
**discount** | [**CreatePaymentLinkRequestDiscount**](CreatePaymentLinkRequestDiscount.md) | Desconto do link. | [optional] 
**discounts** | [**List[CreatePaymentLinkRequestDiscount]**](CreatePaymentLinkRequestDiscount.md) | Descontos por meio de pagamento. | [optional] 

## Example

```python
from payzu_gateway.models.create_payment_link_request import CreatePaymentLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePaymentLinkRequest from a JSON string
create_payment_link_request_instance = CreatePaymentLinkRequest.from_json(json)
# print the JSON string representation of the object
print(CreatePaymentLinkRequest.to_json())

# convert the object into a dict
create_payment_link_request_dict = create_payment_link_request_instance.to_dict()
# create an instance of CreatePaymentLinkRequest from a dict
create_payment_link_request_from_dict = CreatePaymentLinkRequest.from_dict(create_payment_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


