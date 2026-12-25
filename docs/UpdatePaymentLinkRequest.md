# UpdatePaymentLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Novo nome do link. | [optional] 
**description** | **str** | Nova descrição. | [optional] 
**amount** | **int** | Valor do link, em centavos. | [optional] 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 
**payment_settings** | [**CreateInvoiceRequestPaymentSettings**](CreateInvoiceRequestPaymentSettings.md) | Como o link pode ser pago. | [optional] 
**installments** | **int** | Máximo de parcelas no cartão. | [optional] 
**boleto_due_days** | **int** | Dias até o vencimento do boleto gerado pelo link. | [optional] 
**max_payments** | **int** | Limite máximo de pagamentos pagos neste link. | [optional] 
**external_reference** | **str** | Sua referência do link. | [optional] 
**soft_descriptor** | **str** | Nome para as próximas faturas criadas pelo link. Omita o campo para manter o nome atual ou envie null para removê-lo. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**expires_at** | **datetime** | Nova data de expiração. | [optional] 
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | [optional] 
**checkout** | [**CreatePaymentLinkRequestCheckout**](CreatePaymentLinkRequestCheckout.md) | Para onde a página do link leva o cliente. | [optional] 
**discount** | [**CreatePaymentLinkRequestDiscount**](CreatePaymentLinkRequestDiscount.md) | Desconto do link. | [optional] 
**discounts** | [**List[CreatePaymentLinkRequestDiscount]**](CreatePaymentLinkRequestDiscount.md) | Descontos por meio de pagamento. | [optional] 

## Example

```python
from payzu_gateway.models.update_payment_link_request import UpdatePaymentLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePaymentLinkRequest from a JSON string
update_payment_link_request_instance = UpdatePaymentLinkRequest.from_json(json)
# print the JSON string representation of the object
print(UpdatePaymentLinkRequest.to_json())

# convert the object into a dict
update_payment_link_request_dict = update_payment_link_request_instance.to_dict()
# create an instance of UpdatePaymentLinkRequest from a dict
update_payment_link_request_from_dict = UpdatePaymentLinkRequest.from_dict(update_payment_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


