# PaymentFailure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stage** | **str** |  | 
**code** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_failure import PaymentFailure

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentFailure from a JSON string
payment_failure_instance = PaymentFailure.from_json(json)
# print the JSON string representation of the object
print(PaymentFailure.to_json())

# convert the object into a dict
payment_failure_dict = payment_failure_instance.to_dict()
# create an instance of PaymentFailure from a dict
payment_failure_from_dict = PaymentFailure.from_dict(payment_failure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


