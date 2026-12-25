# DisputeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** |  | 
**reason** | **str** |  | 
**document_name** | **str** |  | 
**document_type** | **str** |  | 
**document_size** | **int** |  | 
**responded_by** | **str** |  | 
**acquirer_message** | **str** |  | 
**sent_at** | **str** |  | 
**created_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.dispute_response import DisputeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DisputeResponse from a JSON string
dispute_response_instance = DisputeResponse.from_json(json)
# print the JSON string representation of the object
print(DisputeResponse.to_json())

# convert the object into a dict
dispute_response_dict = dispute_response_instance.to_dict()
# create an instance of DisputeResponse from a dict
dispute_response_from_dict = DisputeResponse.from_dict(dispute_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


