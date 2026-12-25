# SavedCardList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[SavedCard]**](SavedCard.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.saved_card_list import SavedCardList

# TODO update the JSON string below
json = "{}"
# create an instance of SavedCardList from a JSON string
saved_card_list_instance = SavedCardList.from_json(json)
# print the JSON string representation of the object
print(SavedCardList.to_json())

# convert the object into a dict
saved_card_list_dict = saved_card_list_instance.to_dict()
# create an instance of SavedCardList from a dict
saved_card_list_from_dict = SavedCardList.from_dict(saved_card_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


