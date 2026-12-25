# CurrencyConversion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_currency** | **str** |  | 
**target_currency** | **str** |  | 
**source_amount** | **int** | Valor de amount em centésimos da moeda de origem. | 
**converted_amount** | **int** | Valor em centésimos da moeda de destino. A API arredonda para cima a partir de 0,5. | 
**exact_amount** | **float** | Resultado antes do arredondamento, na mesma escala de converted_amount. | 
**rate_type** | **str** |  | 
**rate** | **float** |  | 

## Example

```python
from payzu_gateway.models.currency_conversion import CurrencyConversion

# TODO update the JSON string below
json = "{}"
# create an instance of CurrencyConversion from a JSON string
currency_conversion_instance = CurrencyConversion.from_json(json)
# print the JSON string representation of the object
print(CurrencyConversion.to_json())

# convert the object into a dict
currency_conversion_dict = currency_conversion_instance.to_dict()
# create an instance of CurrencyConversion from a dict
currency_conversion_from_dict = CurrencyConversion.from_dict(currency_conversion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


