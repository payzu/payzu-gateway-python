# SaveCustomerCardRequestCard

Dados do cartão, no lugar de card_token.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **str** |  | 
**holder_name** | **str** |  | 
**expiration_month** | **int** |  | 
**expiration_year** | **int** |  | 
**holder_document** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.save_customer_card_request_card import SaveCustomerCardRequestCard

# TODO update the JSON string below
json = "{}"
# create an instance of SaveCustomerCardRequestCard from a JSON string
save_customer_card_request_card_instance = SaveCustomerCardRequestCard.from_json(json)
# print the JSON string representation of the object
print(SaveCustomerCardRequestCard.to_json())

# convert the object into a dict
save_customer_card_request_card_dict = save_customer_card_request_card_instance.to_dict()
# create an instance of SaveCustomerCardRequestCard from a dict
save_customer_card_request_card_from_dict = SaveCustomerCardRequestCard.from_dict(save_customer_card_request_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


