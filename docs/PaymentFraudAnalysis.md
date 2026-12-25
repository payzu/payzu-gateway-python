# PaymentFraudAnalysis


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**status_code** | **int** |  | 
**status_description** | **str** |  | 
**reason_code** | **int** |  | 

## Example

```python
from payzu_gateway.models.payment_fraud_analysis import PaymentFraudAnalysis

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentFraudAnalysis from a JSON string
payment_fraud_analysis_instance = PaymentFraudAnalysis.from_json(json)
# print the JSON string representation of the object
print(PaymentFraudAnalysis.to_json())

# convert the object into a dict
payment_fraud_analysis_dict = payment_fraud_analysis_instance.to_dict()
# create an instance of PaymentFraudAnalysis from a dict
payment_fraud_analysis_from_dict = PaymentFraudAnalysis.from_dict(payment_fraud_analysis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


