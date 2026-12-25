# CreatePlanRequestSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | [optional] 
**redirect_url** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_plan_request_settings import CreatePlanRequestSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePlanRequestSettings from a JSON string
create_plan_request_settings_instance = CreatePlanRequestSettings.from_json(json)
# print the JSON string representation of the object
print(CreatePlanRequestSettings.to_json())

# convert the object into a dict
create_plan_request_settings_dict = create_plan_request_settings_instance.to_dict()
# create an instance of CreatePlanRequestSettings from a dict
create_plan_request_settings_from_dict = CreatePlanRequestSettings.from_dict(create_plan_request_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


