# PaymentLinkUsage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paid** | **int** |  | 
**pending** | **int** |  | 

## Example

```python
from payzu_gateway.models.payment_link_usage import PaymentLinkUsage

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkUsage from a JSON string
payment_link_usage_instance = PaymentLinkUsage.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkUsage.to_json())

# convert the object into a dict
payment_link_usage_dict = payment_link_usage_instance.to_dict()
# create an instance of PaymentLinkUsage from a dict
payment_link_usage_from_dict = PaymentLinkUsage.from_dict(payment_link_usage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


