# CreatePlanRequestPaymentSettings

Como as assinaturas do plano podem ser pagas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** |  | 

## Example

```python
from payzu_gateway.models.create_plan_request_payment_settings import CreatePlanRequestPaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePlanRequestPaymentSettings from a JSON string
create_plan_request_payment_settings_instance = CreatePlanRequestPaymentSettings.from_json(json)
# print the JSON string representation of the object
print(CreatePlanRequestPaymentSettings.to_json())

# convert the object into a dict
create_plan_request_payment_settings_dict = create_plan_request_payment_settings_instance.to_dict()
# create an instance of CreatePlanRequestPaymentSettings from a dict
create_plan_request_payment_settings_from_dict = CreatePlanRequestPaymentSettings.from_dict(create_plan_request_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


