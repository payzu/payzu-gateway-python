# CurrencyRatesPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[CurrencyRate]**](CurrencyRate.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.currency_rates_page import CurrencyRatesPage

# TODO update the JSON string below
json = "{}"
# create an instance of CurrencyRatesPage from a JSON string
currency_rates_page_instance = CurrencyRatesPage.from_json(json)
# print the JSON string representation of the object
print(CurrencyRatesPage.to_json())

# convert the object into a dict
currency_rates_page_dict = currency_rates_page_instance.to_dict()
# create an instance of CurrencyRatesPage from a dict
currency_rates_page_from_dict = CurrencyRatesPage.from_dict(currency_rates_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


