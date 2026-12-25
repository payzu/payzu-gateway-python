# PaymentCurrencyConversion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rate** | **str** |  | 
**original_amount** | **int** |  | 
**converted_amount** | **int** |  | 
**target_currency** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_currency_conversion import PaymentCurrencyConversion

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentCurrencyConversion from a JSON string
payment_currency_conversion_instance = PaymentCurrencyConversion.from_json(json)
# print the JSON string representation of the object
print(PaymentCurrencyConversion.to_json())

# convert the object into a dict
payment_currency_conversion_dict = payment_currency_conversion_instance.to_dict()
# create an instance of PaymentCurrencyConversion from a dict
payment_currency_conversion_from_dict = PaymentCurrencyConversion.from_dict(payment_currency_conversion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


