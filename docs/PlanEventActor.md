# PlanEventActor


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 

## Example

```python
from payzu_gateway.models.plan_event_actor import PlanEventActor

# TODO update the JSON string below
json = "{}"
# create an instance of PlanEventActor from a JSON string
plan_event_actor_instance = PlanEventActor.from_json(json)
# print the JSON string representation of the object
print(PlanEventActor.to_json())

# convert the object into a dict
plan_event_actor_dict = plan_event_actor_instance.to_dict()
# create an instance of PlanEventActor from a dict
plan_event_actor_from_dict = PlanEventActor.from_dict(plan_event_actor_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


