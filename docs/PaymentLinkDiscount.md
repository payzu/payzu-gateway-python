# PaymentLinkDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_method** | **str** |  | 
**type** | **str** |  | 
**value** | **int** |  | 
**public_description** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_link_discount import PaymentLinkDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkDiscount from a JSON string
payment_link_discount_instance = PaymentLinkDiscount.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkDiscount.to_json())

# convert the object into a dict
payment_link_discount_dict = payment_link_discount_instance.to_dict()
# create an instance of PaymentLinkDiscount from a dict
payment_link_discount_from_dict = PaymentLinkDiscount.from_dict(payment_link_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


