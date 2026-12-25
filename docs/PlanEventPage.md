# PlanEventPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[PlanEvent]**](PlanEvent.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.plan_event_page import PlanEventPage

# TODO update the JSON string below
json = "{}"
# create an instance of PlanEventPage from a JSON string
plan_event_page_instance = PlanEventPage.from_json(json)
# print the JSON string representation of the object
print(PlanEventPage.to_json())

# convert the object into a dict
plan_event_page_dict = plan_event_page_instance.to_dict()
# create an instance of PlanEventPage from a dict
plan_event_page_from_dict = PlanEventPage.from_dict(plan_event_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


