# CheckoutSubscriptionStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da assinatura. | 
**code** | **str** | Código curto da assinatura. | 
**plan_id** | **str** | ID do plano; nulo na assinatura avulsa. | 
**customer_id** | **str** | ID do cliente. | 
**card_id** | **str** | ID do cartão salvo da assinatura. | 
**status** | **str** | Status da assinatura. | 
**payment_method** | **str** | Meio de pagamento. | 
**billing_mode** | **str** | Como a assinatura é cobrada a cada ciclo. | 
**recurrence_mode** | **str** | Como a assinatura é cobrada a cada ciclo. | 
**name** | **str** | Nome da assinatura. | 
**amount** | **int** | Valor de cada ciclo, em centavos. | 
**recurrence** | **str** | Periodicidade da cobrança. | 
**recurrence_end_date** | **str** | Data final da recorrência; nula se não termina. | 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | 
**soft_descriptor** | **str** | Texto que aparece na fatura do cartão do comprador. | 
**billing_anchor_at** | **str** | Data de referência para calcular os próximos vencimentos. | 
**next_billing_at** | **str** | Data da próxima cobrança. | 
**billing** | [**CheckoutSubscriptionBilling**](CheckoutSubscriptionBilling.md) | Ciclos de cobrança. | 
**grace** | [**CheckoutSubscriptionGrace**](CheckoutSubscriptionGrace.md) | Carência depois de um ciclo sem pagamento; nula sem carência. | 
**cancellation** | [**CheckoutSubscriptionCancellation**](CheckoutSubscriptionCancellation.md) | Cancelamento; nulo se a assinatura não está cancelada. | 
**credit_card** | [**CheckoutSubscriptionCreditCard**](CheckoutSubscriptionCreditCard.md) | Cartão da assinatura; nulo no Pix. | 
**customer** | [**CheckoutSubscriptionCustomer**](CheckoutSubscriptionCustomer.md) | Quem assina. | 
**plan** | [**CheckoutSubscriptionPlan**](CheckoutSubscriptionPlan.md) | Plano da assinatura. | 
**consecutive_renewal_failures** | **int** | Falhas seguidas na renovação; zera ao pagar ou reativar. | 
**grace_started_at** | **str** | Início da carência aberta pela falha na renovação. | 
**grace_ends_at** | **str** | Fim da carência. | 
**canceled_at** | **str** | Data do cancelamento. | 
**canceled_by** | **str** | Quem pediu ou causou o cancelamento. | 
**canceled_note** | **str** | Nota do cancelamento. | 
**discount** | [**CheckoutSubscriptionDiscount**](CheckoutSubscriptionDiscount.md) | Desconto dos primeiros ciclos, contando a adesão; nulo sem desconto. | 
**metadata** | **object** | Dados adicionais da sua integração. Sem dados, o valor é null. | 
**created_at** | **str** | Data e hora da criação. | 
**updated_at** | **str** | Data e hora da última alteração. | 
**merchant** | [**CheckoutInvoiceMerchant**](CheckoutInvoiceMerchant.md) | Quem recebe o pagamento. | 

## Example

```python
from payzu_gateway.models.checkout_subscription_status import CheckoutSubscriptionStatus

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionStatus from a JSON string
checkout_subscription_status_instance = CheckoutSubscriptionStatus.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionStatus.to_json())

# convert the object into a dict
checkout_subscription_status_dict = checkout_subscription_status_instance.to_dict()
# create an instance of CheckoutSubscriptionStatus from a dict
checkout_subscription_status_from_dict = CheckoutSubscriptionStatus.from_dict(checkout_subscription_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


