# Dispute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**payment_id** | **str** |  | 
**number** | **str** |  | 
**status** | **str** |  | 
**amount** | **int** |  | 
**reason_code** | **str** |  | 
**reason_description** | **str** |  | 
**issued_at** | **str** |  | 
**defense_deadline** | **str** |  | 
**response** | [**DisputeResponse**](DisputeResponse.md) |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.dispute import Dispute

# TODO update the JSON string below
json = "{}"
# create an instance of Dispute from a JSON string
dispute_instance = Dispute.from_json(json)
# print the JSON string representation of the object
print(Dispute.to_json())

# convert the object into a dict
dispute_dict = dispute_instance.to_dict()
# create an instance of Dispute from a dict
dispute_from_dict = Dispute.from_dict(dispute_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


