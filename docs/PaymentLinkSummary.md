# PaymentLinkSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active_count** | **int** |  | 
**paid_count** | **int** |  | 
**expired_count** | **int** |  | 
**canceled_count** | **int** |  | 
**total_paid_payments** | **int** |  | 

## Example

```python
from payzu_gateway.models.payment_link_summary import PaymentLinkSummary

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkSummary from a JSON string
payment_link_summary_instance = PaymentLinkSummary.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkSummary.to_json())

# convert the object into a dict
payment_link_summary_dict = payment_link_summary_instance.to_dict()
# create an instance of PaymentLinkSummary from a dict
payment_link_summary_from_dict = PaymentLinkSummary.from_dict(payment_link_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


