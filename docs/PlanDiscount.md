# PlanDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**value** | **int** |  | 
**cycles** | **int** |  | 
**status** | **str** |  | 
**internal_description** | **str** |  | 
**public_description** | **str** |  | 

## Example

```python
from payzu_gateway.models.plan_discount import PlanDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of PlanDiscount from a JSON string
plan_discount_instance = PlanDiscount.from_json(json)
# print the JSON string representation of the object
print(PlanDiscount.to_json())

# convert the object into a dict
plan_discount_dict = plan_discount_instance.to_dict()
# create an instance of PlanDiscount from a dict
plan_discount_from_dict = PlanDiscount.from_dict(plan_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


