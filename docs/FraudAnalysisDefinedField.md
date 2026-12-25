# FraudAnalysisDefinedField


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**value** | **str** |  | 

## Example

```python
from payzu_gateway.models.fraud_analysis_defined_field import FraudAnalysisDefinedField

# TODO update the JSON string below
json = "{}"
# create an instance of FraudAnalysisDefinedField from a JSON string
fraud_analysis_defined_field_instance = FraudAnalysisDefinedField.from_json(json)
# print the JSON string representation of the object
print(FraudAnalysisDefinedField.to_json())

# convert the object into a dict
fraud_analysis_defined_field_dict = fraud_analysis_defined_field_instance.to_dict()
# create an instance of FraudAnalysisDefinedField from a dict
fraud_analysis_defined_field_from_dict = FraudAnalysisDefinedField.from_dict(fraud_analysis_defined_field_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


