# PlanPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[Plan]**](Plan.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.plan_page import PlanPage

# TODO update the JSON string below
json = "{}"
# create an instance of PlanPage from a JSON string
plan_page_instance = PlanPage.from_json(json)
# print the JSON string representation of the object
print(PlanPage.to_json())

# convert the object into a dict
plan_page_dict = plan_page_instance.to_dict()
# create an instance of PlanPage from a dict
plan_page_from_dict = PlanPage.from_dict(plan_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


