# InvoiceDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**subscription_id** | **str** |  | 
**customer_id** | **str** |  | 
**payment_link_id** | **str** |  | 
**status** | **str** |  | 
**url** | **str** |  | 
**description** | **str** |  | 
**external_reference** | **str** |  | 
**currency** | **str** |  | 
**original_amount** | **int** |  | 
**total_discount** | **int** |  | 
**amount** | **int** |  | 
**amounts** | [**InvoiceAmounts**](InvoiceAmounts.md) |  | 
**billing** | [**InvoiceBilling**](InvoiceBilling.md) |  | 
**items** | [**List[InvoiceItem]**](InvoiceItem.md) |  | 
**payment_methods** | **List[str]** |  | 
**max_installments** | **int** |  | 
**payment_settings** | [**InvoicePaymentSettings**](InvoicePaymentSettings.md) |  | 
**checkout** | [**InvoiceCheckout**](InvoiceCheckout.md) |  | 
**customer** | [**InvoiceCustomer**](InvoiceCustomer.md) |  | 
**subscription** | [**InvoiceSubscription**](InvoiceSubscription.md) |  | 
**payment_link** | [**InvoicePaymentLink**](InvoicePaymentLink.md) |  | 
**boleto_due_days** | **int** |  | 
**cycle_number** | **int** |  | 
**due_at** | **str** |  | 
**expires_at** | **str** |  | 
**redirect_url** | **str** |  | 
**cancel_url** | **str** |  | 
**soft_descriptor** | **str** |  | 
**metadata** | **Dict[str, str]** |  | 
**paid_at** | **str** |  | 
**canceled_reason** | **str** |  | 
**canceled_note** | **str** |  | 
**closed_at** | **str** |  | 
**short_code** | **str** |  | 
**payments** | [**List[InvoicePaymentResult]**](InvoicePaymentResult.md) |  | 
**refunds** | [**List[InvoiceRefund]**](InvoiceRefund.md) |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_detail import InvoiceDetail

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceDetail from a JSON string
invoice_detail_instance = InvoiceDetail.from_json(json)
# print the JSON string representation of the object
print(InvoiceDetail.to_json())

# convert the object into a dict
invoice_detail_dict = invoice_detail_instance.to_dict()
# create an instance of InvoiceDetail from a dict
invoice_detail_from_dict = InvoiceDetail.from_dict(invoice_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


