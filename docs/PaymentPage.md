# PaymentPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[InvoicePaymentResult]**](InvoicePaymentResult.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_page import PaymentPage

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPage from a JSON string
payment_page_instance = PaymentPage.from_json(json)
# print the JSON string representation of the object
print(PaymentPage.to_json())

# convert the object into a dict
payment_page_dict = payment_page_instance.to_dict()
# create an instance of PaymentPage from a dict
payment_page_from_dict = PaymentPage.from_dict(payment_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


