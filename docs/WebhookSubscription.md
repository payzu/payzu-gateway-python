# WebhookSubscription


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da assinatura. | 
**code** | **str** | Código curto da assinatura. | [optional] 
**status** | **str** |  | [optional] 
**name** | **str** | Nome da assinatura. | [optional] 
**amount** | **int** | Valor de cada ciclo, em centavos. | [optional] 
**recurrence** | **str** |  | [optional] 
**payment_method** | **str** |  | [optional] 
**created_at** | **datetime** | Data e hora da criação. | [optional] 
**updated_at** | **datetime** | Data e hora da última alteração. | [optional] 
**credit_card** | [**WebhookSubscriptionCreditCard**](WebhookSubscriptionCreditCard.md) | Cartão da assinatura; nulo no Pix. | [optional] 
**billing** | [**WebhookSubscriptionBilling**](WebhookSubscriptionBilling.md) |  | [optional] 
**grace** | [**WebhookSubscriptionGrace**](WebhookSubscriptionGrace.md) | Carência depois de um ciclo sem pagamento; nula sem carência. | [optional] 
**cancellation** | [**WebhookSubscriptionCancellation**](WebhookSubscriptionCancellation.md) | Cancelamento; nulo se a assinatura não está cancelada. | [optional] 
**previous_cancellations** | [**List[WebhookSubscriptionPreviousCancellation]**](WebhookSubscriptionPreviousCancellation.md) | Cancelamentos desfeitos, do mais recente ao mais antigo. A lista fica vazia até a primeira reativação. | [optional] 
**customer** | [**WebhookInvoiceCustomer**](WebhookInvoiceCustomer.md) |  | [optional] 
**plan** | [**WebhookInvoicePaymentLink**](WebhookInvoicePaymentLink.md) | Plano de origem; nulo na assinatura avulsa. | [optional] 
**discount** | [**CreatedSubscriptionDiscount**](CreatedSubscriptionDiscount.md) | Desconto dos primeiros ciclos, contando a adesão; nulo sem desconto. | [optional] 
**metadata** | **object** | Dados adicionais da sua integração. Sem dados, o valor é null. | [optional] 

## Example

```python
from payzu_gateway.models.webhook_subscription import WebhookSubscription

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscription from a JSON string
webhook_subscription_instance = WebhookSubscription.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscription.to_json())

# convert the object into a dict
webhook_subscription_dict = webhook_subscription_instance.to_dict()
# create an instance of WebhookSubscription from a dict
webhook_subscription_from_dict = WebhookSubscription.from_dict(webhook_subscription_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


