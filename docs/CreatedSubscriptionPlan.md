# CreatedSubscriptionPlan


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**amount** | **int** |  | 
**status** | **str** |  | 
**recurrence** | **str** |  | 
**payment_settings** | [**CreatePlanRequestPaymentSettings**](CreatePlanRequestPaymentSettings.md) |  | 
**soft_descriptor** | **str** |  | 
**checkout** | [**PlanSettings**](PlanSettings.md) |  | 
**discount** | [**PlanDiscount**](PlanDiscount.md) |  | 
**created_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.created_subscription_plan import CreatedSubscriptionPlan

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionPlan from a JSON string
created_subscription_plan_instance = CreatedSubscriptionPlan.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionPlan.to_json())

# convert the object into a dict
created_subscription_plan_dict = created_subscription_plan_instance.to_dict()
# create an instance of CreatedSubscriptionPlan from a dict
created_subscription_plan_from_dict = CreatedSubscriptionPlan.from_dict(created_subscription_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


