# CreatePlanRequestDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**value** | **int** |  | 
**cycles** | **int** |  | 
**status** | **str** |  | [optional] 
**internal_description** | **str** |  | [optional] 
**public_description** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_plan_request_discount import CreatePlanRequestDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePlanRequestDiscount from a JSON string
create_plan_request_discount_instance = CreatePlanRequestDiscount.from_json(json)
# print the JSON string representation of the object
print(CreatePlanRequestDiscount.to_json())

# convert the object into a dict
create_plan_request_discount_dict = create_plan_request_discount_instance.to_dict()
# create an instance of CreatePlanRequestDiscount from a dict
create_plan_request_discount_from_dict = CreatePlanRequestDiscount.from_dict(create_plan_request_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


