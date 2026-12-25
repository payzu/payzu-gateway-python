# PaymentLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**amount** | **int** |  | 
**status** | **str** |  | 
**url** | **str** |  | 
**payment_methods** | **List[str]** |  | 
**payment_settings** | [**PaymentLinkPaymentSettings**](PaymentLinkPaymentSettings.md) |  | 
**installments** | **int** |  | 
**boleto_due_days** | **int** |  | 
**max_payments** | **int** |  | 
**paid_count** | **int** |  | 
**pending_count** | **int** |  | 
**usage** | [**PaymentLinkUsage**](PaymentLinkUsage.md) |  | 
**external_reference** | **str** |  | 
**soft_descriptor** | **str** | Nome que as faturas criadas pelo link herdam para identificar a compra no cartão. O valor é nulo quando o link não define um nome. | 
**expires_at** | **str** |  | 
**paid_at** | **str** |  | 
**canceled_at** | **str** |  | 
**canceled_note** | **str** |  | 
**cancellation** | [**PaymentLinkCancellation**](PaymentLinkCancellation.md) |  | 
**redirect_url** | **str** |  | 
**checkout** | [**PaymentLinkCheckout**](PaymentLinkCheckout.md) |  | 
**discount** | [**PaymentLinkDiscount**](PaymentLinkDiscount.md) |  | 
**discounts** | [**List[PaymentLinkDiscount]**](PaymentLinkDiscount.md) |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_link import PaymentLink

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLink from a JSON string
payment_link_instance = PaymentLink.from_json(json)
# print the JSON string representation of the object
print(PaymentLink.to_json())

# convert the object into a dict
payment_link_dict = payment_link_instance.to_dict()
# create an instance of PaymentLink from a dict
payment_link_from_dict = PaymentLink.from_dict(payment_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


