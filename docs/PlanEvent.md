# PlanEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**plan_id** | **str** |  | 
**type** | **str** |  | 
**before** | **object** |  | 
**after** | **object** |  | 
**channel** | **str** |  | 
**actor** | [**PlanEventActor**](PlanEventActor.md) |  | 
**operator_id** | **str** |  | 
**api_key_id** | **str** |  | 
**created_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.plan_event import PlanEvent

# TODO update the JSON string below
json = "{}"
# create an instance of PlanEvent from a JSON string
plan_event_instance = PlanEvent.from_json(json)
# print the JSON string representation of the object
print(PlanEvent.to_json())

# convert the object into a dict
plan_event_dict = plan_event_instance.to_dict()
# create an instance of PlanEvent from a dict
plan_event_from_dict = PlanEvent.from_dict(plan_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


