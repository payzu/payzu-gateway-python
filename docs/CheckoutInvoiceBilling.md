# CheckoutInvoiceBilling

Prazos e datas da fatura.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cycle_number** | **int** | Ciclo da assinatura a que a fatura pertence. | [optional] 
**due_at** | **str** | Vencimento. | [optional] 
**expires_at** | **str** | Limite para pagar. | [optional] 
**paid_at** | **str** | Data e hora do pagamento. | [optional] 
**canceled_at** | **str** | Data e hora do cancelamento. | [optional] 
**refunded_at** | **str** | Data e hora do estorno. | [optional] 
**chargedback_at** | **str** | Data e hora da contestação. | [optional] 
**dispute_alerted_at** | **str** | Data do alerta de contestação mais recente nos pagamentos. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_billing import CheckoutInvoiceBilling

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceBilling from a JSON string
checkout_invoice_billing_instance = CheckoutInvoiceBilling.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceBilling.to_json())

# convert the object into a dict
checkout_invoice_billing_dict = checkout_invoice_billing_instance.to_dict()
# create an instance of CheckoutInvoiceBilling from a dict
checkout_invoice_billing_from_dict = CheckoutInvoiceBilling.from_dict(checkout_invoice_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


