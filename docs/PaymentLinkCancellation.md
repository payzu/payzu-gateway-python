# PaymentLinkCancellation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_link_cancellation import PaymentLinkCancellation

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkCancellation from a JSON string
payment_link_cancellation_instance = PaymentLinkCancellation.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkCancellation.to_json())

# convert the object into a dict
payment_link_cancellation_dict = payment_link_cancellation_instance.to_dict()
# create an instance of PaymentLinkCancellation from a dict
payment_link_cancellation_from_dict = PaymentLinkCancellation.from_dict(payment_link_cancellation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


