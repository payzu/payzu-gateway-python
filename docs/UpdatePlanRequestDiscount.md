# UpdatePlanRequestDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] 
**value** | **int** |  | [optional] 
**cycles** | **int** |  | [optional] 
**status** | **str** |  | [optional] 
**internal_description** | **str** |  | [optional] 
**public_description** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.update_plan_request_discount import UpdatePlanRequestDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePlanRequestDiscount from a JSON string
update_plan_request_discount_instance = UpdatePlanRequestDiscount.from_json(json)
# print the JSON string representation of the object
print(UpdatePlanRequestDiscount.to_json())

# convert the object into a dict
update_plan_request_discount_dict = update_plan_request_discount_instance.to_dict()
# create an instance of UpdatePlanRequestDiscount from a dict
update_plan_request_discount_from_dict = UpdatePlanRequestDiscount.from_dict(update_plan_request_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


