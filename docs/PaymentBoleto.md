# PaymentBoleto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**digitable_line** | **str** |  | 
**barcode** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_boleto import PaymentBoleto

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentBoleto from a JSON string
payment_boleto_instance = PaymentBoleto.from_json(json)
# print the JSON string representation of the object
print(PaymentBoleto.to_json())

# convert the object into a dict
payment_boleto_dict = payment_boleto_instance.to_dict()
# create an instance of PaymentBoleto from a dict
payment_boleto_from_dict = PaymentBoleto.from_dict(payment_boleto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


