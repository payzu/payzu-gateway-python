# FraudAnalysisInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**finger_print_id** | **str** | ID único de sessão ativado via antifraud.min.js (válido por 48h). | 
**browser** | [**FraudAnalysisInputBrowser**](FraudAnalysisInputBrowser.md) |  | [optional] 
**defined_fields** | [**List[FraudAnalysisDefinedField]**](FraudAnalysisDefinedField.md) | Se enviar estes dados da análise antifraude, inclua os IDs 1, 4, 9 e 83. Use cada ID uma só vez. | [optional] 
**cookies_accepted** | **bool** |  | [optional] 
**browser_type** | **str** |  | [optional] 
**ip_address** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**host_name** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.fraud_analysis_input import FraudAnalysisInput

# TODO update the JSON string below
json = "{}"
# create an instance of FraudAnalysisInput from a JSON string
fraud_analysis_input_instance = FraudAnalysisInput.from_json(json)
# print the JSON string representation of the object
print(FraudAnalysisInput.to_json())

# convert the object into a dict
fraud_analysis_input_dict = fraud_analysis_input_instance.to_dict()
# create an instance of FraudAnalysisInput from a dict
fraud_analysis_input_from_dict = FraudAnalysisInput.from_dict(fraud_analysis_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


