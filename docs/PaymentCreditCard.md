# PaymentCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**installments** | **int** |  | 
**authorization_code** | **str** |  | 
**soft_descriptor** | **str** |  | 
**card** | [**PaymentCard**](PaymentCard.md) |  | 

## Example

```python
from payzu_gateway.models.payment_credit_card import PaymentCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentCreditCard from a JSON string
payment_credit_card_instance = PaymentCreditCard.from_json(json)
# print the JSON string representation of the object
print(PaymentCreditCard.to_json())

# convert the object into a dict
payment_credit_card_dict = payment_credit_card_instance.to_dict()
# create an instance of PaymentCreditCard from a dict
payment_credit_card_from_dict = PaymentCreditCard.from_dict(payment_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


