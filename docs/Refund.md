# Refund


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**charge_id** | **str** |  | 
**payment_id** | **str** |  | 
**origin** | **str** |  | 
**status** | **str** |  | 
**amount** | **int** |  | 
**currency** | **str** |  | 
**cancels_subscription** | **bool** |  | 
**requested_at** | **str** |  | 
**confirmed_at** | **str** |  | 
**failed_at** | **str** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.refund import Refund

# TODO update the JSON string below
json = "{}"
# create an instance of Refund from a JSON string
refund_instance = Refund.from_json(json)
# print the JSON string representation of the object
print(Refund.to_json())

# convert the object into a dict
refund_dict = refund_instance.to_dict()
# create an instance of Refund from a dict
refund_from_dict = Refund.from_dict(refund_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


