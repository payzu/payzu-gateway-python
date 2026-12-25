# CheckoutPaymentLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do link de pagamento. | 
**status** | **str** | Status do link. | 
**name** | **str** | Nome do link. | 
**description** | **str** | Descrição do link. | 
**amount** | **int** | Valor do link, em centavos. | 
**expires_at** | **str** | Data e hora em que o link vence; nula se não vence. | 
**available** | **bool** | Indica se o link aceita compra agora: ativo, dentro do prazo e com vaga. | 
**paid_invoice_id** | **str** | ID da fatura que quitou o link de uso único; nulo enquanto não pago. | 
**boleto_due_days** | **int** | Dias até o vencimento do boleto gerado pelo link. | [optional] 
**payment_settings** | [**CheckoutPaymentLinkPaymentSettings**](CheckoutPaymentLinkPaymentSettings.md) | Como a fatura pode ser paga. | 
**checkout** | [**CheckoutPaymentLinkCheckout**](CheckoutPaymentLinkCheckout.md) | Aparência da página do link. | 
**merchant** | [**CheckoutInvoiceMerchant**](CheckoutInvoiceMerchant.md) | Quem recebe o pagamento. | 
**branding** | [**CheckoutInvoiceBranding**](CheckoutInvoiceBranding.md) | Dados da conta para montar a página de pagamento. | 
**discount** | [**CheckoutPaymentLinkDiscount**](CheckoutPaymentLinkDiscount.md) | Desconto do link; nulo sem desconto. | 

## Example

```python
from payzu_gateway.models.checkout_payment_link import CheckoutPaymentLink

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPaymentLink from a JSON string
checkout_payment_link_instance = CheckoutPaymentLink.from_json(json)
# print the JSON string representation of the object
print(CheckoutPaymentLink.to_json())

# convert the object into a dict
checkout_payment_link_dict = checkout_payment_link_instance.to_dict()
# create an instance of CheckoutPaymentLink from a dict
checkout_payment_link_from_dict = CheckoutPaymentLink.from_dict(checkout_payment_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


