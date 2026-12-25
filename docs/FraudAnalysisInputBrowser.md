# FraudAnalysisInputBrowser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cookies_accepted** | **bool** |  | [optional] 
**email** | **str** |  | [optional] 
**host_name** | **str** |  | [optional] 
**ip_address** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.fraud_analysis_input_browser import FraudAnalysisInputBrowser

# TODO update the JSON string below
json = "{}"
# create an instance of FraudAnalysisInputBrowser from a JSON string
fraud_analysis_input_browser_instance = FraudAnalysisInputBrowser.from_json(json)
# print the JSON string representation of the object
print(FraudAnalysisInputBrowser.to_json())

# convert the object into a dict
fraud_analysis_input_browser_dict = fraud_analysis_input_browser_instance.to_dict()
# create an instance of FraudAnalysisInputBrowser from a dict
fraud_analysis_input_browser_from_dict = FraudAnalysisInputBrowser.from_dict(fraud_analysis_input_browser_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


