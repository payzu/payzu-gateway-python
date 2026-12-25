# CreatePaymentLinkRequestDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_method** | **str** |  | 
**type** | **str** |  | 
**value** | **int** |  | 
**public_description** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_payment_link_request_discount import CreatePaymentLinkRequestDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePaymentLinkRequestDiscount from a JSON string
create_payment_link_request_discount_instance = CreatePaymentLinkRequestDiscount.from_json(json)
# print the JSON string representation of the object
print(CreatePaymentLinkRequestDiscount.to_json())

# convert the object into a dict
create_payment_link_request_discount_dict = create_payment_link_request_discount_instance.to_dict()
# create an instance of CreatePaymentLinkRequestDiscount from a dict
create_payment_link_request_discount_from_dict = CreatePaymentLinkRequestDiscount.from_dict(create_payment_link_request_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


