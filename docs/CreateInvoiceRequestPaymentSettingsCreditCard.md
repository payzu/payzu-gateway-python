# CreateInvoiceRequestPaymentSettingsCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_installments** | **int** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_payment_settings_credit_card import CreateInvoiceRequestPaymentSettingsCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestPaymentSettingsCreditCard from a JSON string
create_invoice_request_payment_settings_credit_card_instance = CreateInvoiceRequestPaymentSettingsCreditCard.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestPaymentSettingsCreditCard.to_json())

# convert the object into a dict
create_invoice_request_payment_settings_credit_card_dict = create_invoice_request_payment_settings_credit_card_instance.to_dict()
# create an instance of CreateInvoiceRequestPaymentSettingsCreditCard from a dict
create_invoice_request_payment_settings_credit_card_from_dict = CreateInvoiceRequestPaymentSettingsCreditCard.from_dict(create_invoice_request_payment_settings_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


