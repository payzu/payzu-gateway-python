# DisputePage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[Dispute]**](Dispute.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.dispute_page import DisputePage

# TODO update the JSON string below
json = "{}"
# create an instance of DisputePage from a JSON string
dispute_page_instance = DisputePage.from_json(json)
# print the JSON string representation of the object
print(DisputePage.to_json())

# convert the object into a dict
dispute_page_dict = dispute_page_instance.to_dict()
# create an instance of DisputePage from a dict
dispute_page_from_dict = DisputePage.from_dict(dispute_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


