# CheckoutInvoice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da fatura. | 
**subscription_id** | **str** | ID da assinatura; nulo fora de assinatura. | 
**customer_id** | **str** | ID do cliente; nulo na fatura sem cliente. | 
**payment_link_id** | **str** | ID do link de pagamento que gerou a fatura; nulo fora de link. | 
**status** | **str** | Status da fatura. | 
**url** | **str** | Página da fatura, para o cliente pagar; paga, ela é o comprovante. | 
**description** | **str** | Descrição da fatura. | 
**external_reference** | **str** | Referência da fatura, como o número do pedido; nula sem referência. | 
**currency** | **str** | Código ISO 4217 da moeda. | 
**original_amount** | **int** | Soma dos itens, antes do desconto, em centavos. | 
**total_discount** | **int** | Desconto da fatura, em centavos. | 
**amount** | **int** | Valor a pagar, em centavos. | 
**amounts** | [**CheckoutInvoiceAmounts**](CheckoutInvoiceAmounts.md) | Valores da fatura, em centavos. | 
**billing** | [**CheckoutInvoiceBilling**](CheckoutInvoiceBilling.md) | Prazos e datas da fatura. | 
**items** | [**List[CheckoutInvoiceItem]**](CheckoutInvoiceItem.md) | Itens da fatura. | 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | 
**max_installments** | **int** | Máximo de parcelas no cartão. | 
**payment_settings** | [**CheckoutInvoicePaymentSettings**](CheckoutInvoicePaymentSettings.md) | Como a fatura pode ser paga. | 
**checkout** | [**CheckoutInvoiceCheckout**](CheckoutInvoiceCheckout.md) | Para onde a página da fatura leva o cliente. | 
**customer** | [**CheckoutInvoiceCustomer**](CheckoutInvoiceCustomer.md) | Cliente, com e-mail, documento e celular mascarados; nulo na fatura sem cliente. | 
**subscription** | [**CheckoutInvoiceSubscription**](CheckoutInvoiceSubscription.md) | Assinatura da fatura; nula fora de assinatura. | 
**payment_link** | [**CheckoutInvoicePaymentLink**](CheckoutInvoicePaymentLink.md) | Link de pagamento da compra; nulo fora de link. | 
**boleto_due_days** | **int** | Dias até o vencimento do boleto gerado. | 
**cycle_number** | **int** | Ciclo da assinatura a que a fatura pertence. | 
**due_at** | **str** | Vencimento mostrado ao cliente. | 
**expires_at** | **str** | Data e hora limite para pagar a fatura. | 
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | 
**cancel_url** | **str** | Página que o comprador vê ao desistir do pagamento. | 
**soft_descriptor** | **str** | Texto que aparece na fatura do cartão do comprador. | 
**metadata** | **object** | Dados adicionais da sua integração. Sem dados, o valor é null. | 
**paid_at** | **str** | Data do pagamento. | 
**canceled_reason** | **str** | Motivo do cancelamento. | 
**canceled_note** | **str** | Nota do cancelamento. | 
**closed_at** | **str** | Data em que a fatura deixou de estar pendente. | 
**short_code** | **str** | Código curto do endereço da fatura. | 
**payments** | [**List[CheckoutInvoicePayment]**](CheckoutInvoicePayment.md) | Tentativas de pagamento, da mais nova para a mais antiga. | 
**refunds** | [**List[CheckoutInvoiceRefund]**](CheckoutInvoiceRefund.md) | Estornos, do mais novo para o mais antigo. | 
**created_at** | **str** | Data e hora da criação. | 
**updated_at** | **str** | Data e hora da última alteração. | 
**merchant** | [**CheckoutInvoiceMerchant**](CheckoutInvoiceMerchant.md) | Quem recebe o pagamento. | 
**branding** | [**CheckoutInvoiceBranding**](CheckoutInvoiceBranding.md) | Dados da conta para montar a página de pagamento. | 

## Example

```python
from payzu_gateway.models.checkout_invoice import CheckoutInvoice

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoice from a JSON string
checkout_invoice_instance = CheckoutInvoice.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoice.to_json())

# convert the object into a dict
checkout_invoice_dict = checkout_invoice_instance.to_dict()
# create an instance of CheckoutInvoice from a dict
checkout_invoice_from_dict = CheckoutInvoice.from_dict(checkout_invoice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


