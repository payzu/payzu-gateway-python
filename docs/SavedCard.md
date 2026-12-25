# SavedCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**last_digits** | **str** |  | 
**brand** | **str** |  | 
**expiration** | **str** |  | 
**expiration_month** | **int** |  | 
**expiration_year** | **int** |  | 
**holder_name** | **str** |  | 
**holder_document** | **str** |  | 
**chargeable** | **bool** |  | 
**last_used_at** | **str** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.saved_card import SavedCard

# TODO update the JSON string below
json = "{}"
# create an instance of SavedCard from a JSON string
saved_card_instance = SavedCard.from_json(json)
# print the JSON string representation of the object
print(SavedCard.to_json())

# convert the object into a dict
saved_card_dict = saved_card_instance.to_dict()
# create an instance of SavedCard from a dict
saved_card_from_dict = SavedCard.from_dict(saved_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


