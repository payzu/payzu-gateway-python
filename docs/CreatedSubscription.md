# CreatedSubscription


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**code** | **str** |  | 
**plan_id** | **str** |  | 
**customer_id** | **str** |  | 
**card_id** | **str** |  | 
**status** | **str** |  | 
**payment_method** | **str** |  | 
**billing_mode** | **str** |  | 
**recurrence_mode** | **str** |  | 
**name** | **str** |  | 
**amount** | **int** |  | 
**recurrence** | **str** |  | 
**recurrence_end_date** | **str** |  | 
**payment_methods** | **List[str]** |  | 
**soft_descriptor** | **str** |  | 
**billing_anchor_at** | **str** |  | 
**next_billing_at** | **str** |  | 
**billing** | [**CreatedSubscriptionBilling**](CreatedSubscriptionBilling.md) |  | 
**grace** | [**CreatedSubscriptionGrace**](CreatedSubscriptionGrace.md) |  | 
**cancellation** | [**CreatedSubscriptionCancellation**](CreatedSubscriptionCancellation.md) |  | 
**credit_card** | [**CreatedSubscriptionCreditCard**](CreatedSubscriptionCreditCard.md) |  | 
**customer** | [**CreatedSubscriptionCustomer**](CreatedSubscriptionCustomer.md) |  | 
**plan** | [**CreatedSubscriptionPlan**](CreatedSubscriptionPlan.md) |  | 
**consecutive_renewal_failures** | **int** |  | 
**grace_started_at** | **str** |  | 
**grace_ends_at** | **str** |  | 
**canceled_at** | **str** |  | 
**canceled_by** | **str** |  | 
**canceled_note** | **str** |  | 
**discount** | [**CreatedSubscriptionDiscount**](CreatedSubscriptionDiscount.md) |  | 
**metadata** | **Dict[str, str]** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 
**initial_invoice_id** | **str** |  | 
**invoice** | [**InvoiceDetail**](InvoiceDetail.md) |  | 

## Example

```python
from payzu_gateway.models.created_subscription import CreatedSubscription

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscription from a JSON string
created_subscription_instance = CreatedSubscription.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscription.to_json())

# convert the object into a dict
created_subscription_dict = created_subscription_instance.to_dict()
# create an instance of CreatedSubscription from a dict
created_subscription_from_dict = CreatedSubscription.from_dict(created_subscription_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


