# CheckoutSubscriptionInvoice

Fatura de adesão, para pagar na url dela.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da fatura. | [optional] 
**subscription_id** | **str** | ID da assinatura; nulo fora de assinatura. | [optional] 
**customer_id** | **str** | ID do cliente; nulo na fatura sem cliente. | [optional] 
**payment_link_id** | **str** | ID do link de pagamento que gerou a fatura; nulo fora de link. | [optional] 
**status** | **str** | Status da fatura. | [optional] 
**url** | **str** | Página da fatura, para o cliente pagar; paga, ela é o comprovante. | [optional] 
**description** | **str** | Descrição da fatura. | [optional] 
**external_reference** | **str** | Referência da fatura, como o número do pedido; nula sem referência. | [optional] 
**currency** | **str** | Moeda da fatura. | [optional] 
**original_amount** | **int** | Soma dos itens, antes do desconto, em centavos. | [optional] 
**total_discount** | **int** | Desconto da fatura, em centavos. | [optional] 
**amount** | **int** | Valor da fatura, já com o desconto, em centavos. | [optional] 
**amounts** | [**CheckoutInvoiceAmounts**](CheckoutInvoiceAmounts.md) | Valores da fatura, em centavos. | [optional] 
**billing** | [**CheckoutInvoiceBilling**](CheckoutInvoiceBilling.md) | Prazos e datas da fatura. | [optional] 
**items** | [**List[CheckoutInvoiceItem]**](CheckoutInvoiceItem.md) | Itens da fatura. | [optional] 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 
**max_installments** | **int** | Máximo de parcelas no cartão. | [optional] 
**payment_settings** | [**CheckoutInvoicePaymentSettings**](CheckoutInvoicePaymentSettings.md) | Como a fatura pode ser paga. | [optional] 
**checkout** | [**CheckoutInvoiceCheckout**](CheckoutInvoiceCheckout.md) | Para onde a página da fatura leva o cliente. | [optional] 
**customer** | [**CheckoutInvoiceCustomer**](CheckoutInvoiceCustomer.md) | Cliente, com e-mail, documento e celular mascarados; nulo na fatura sem cliente. | [optional] 
**subscription** | [**CheckoutInvoiceSubscription**](CheckoutInvoiceSubscription.md) | Assinatura da fatura; nula fora de assinatura. | [optional] 
**payment_link** | [**CheckoutInvoicePaymentLink**](CheckoutInvoicePaymentLink.md) | Link de pagamento da compra; nulo fora de link. | [optional] 
**boleto_due_days** | **int** | Dias até o vencimento do boleto gerado. | [optional] 
**cycle_number** | **int** | Ciclo da assinatura a que a fatura pertence. | [optional] 
**due_at** | **str** | Vencimento mostrado ao cliente. | [optional] 
**expires_at** | **str** | Limite para pagar. | [optional] 
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | [optional] 
**cancel_url** | **str** | Página que o comprador vê ao desistir do pagamento. | [optional] 
**soft_descriptor** | **str** | Texto que aparece na fatura do cartão do comprador. | [optional] 
**metadata** | **object** | Dados adicionais da sua integração. Sem dados, o valor é null. | [optional] 
**paid_at** | **str** | Data do pagamento. | [optional] 
**canceled_reason** | **str** | Motivo do cancelamento. | [optional] 
**canceled_note** | **str** | Nota do cancelamento. | [optional] 
**closed_at** | **str** | Data em que a fatura deixou de estar pendente. | [optional] 
**short_code** | **str** | Código curto do endereço da fatura. | [optional] 
**payments** | [**List[CheckoutInvoicePayment]**](CheckoutInvoicePayment.md) | Tentativas de pagamento, da mais nova para a mais antiga. | [optional] 
**refunds** | [**List[CheckoutInvoiceRefund]**](CheckoutInvoiceRefund.md) | Estornos, do mais novo para o mais antigo. | [optional] 
**created_at** | **str** | Data e hora da criação. | [optional] 
**updated_at** | **str** | Data e hora da última alteração. | [optional] 
**merchant** | [**CheckoutInvoiceMerchant**](CheckoutInvoiceMerchant.md) | Quem recebe o pagamento. | [optional] 
**branding** | [**CheckoutInvoiceBranding**](CheckoutInvoiceBranding.md) | Dados da conta para montar a página de pagamento. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_invoice import CheckoutSubscriptionInvoice

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionInvoice from a JSON string
checkout_subscription_invoice_instance = CheckoutSubscriptionInvoice.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionInvoice.to_json())

# convert the object into a dict
checkout_subscription_invoice_dict = checkout_subscription_invoice_instance.to_dict()
# create an instance of CheckoutSubscriptionInvoice from a dict
checkout_subscription_invoice_from_dict = CheckoutSubscriptionInvoice.from_dict(checkout_subscription_invoice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


