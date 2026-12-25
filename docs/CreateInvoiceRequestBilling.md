# CreateInvoiceRequestBilling

Prazos da fatura.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**due_at** | **datetime** |  | [optional] 
**expires_at** | **datetime** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_billing import CreateInvoiceRequestBilling

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestBilling from a JSON string
create_invoice_request_billing_instance = CreateInvoiceRequestBilling.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestBilling.to_json())

# convert the object into a dict
create_invoice_request_billing_dict = create_invoice_request_billing_instance.to_dict()
# create an instance of CreateInvoiceRequestBilling from a dict
create_invoice_request_billing_from_dict = CreateInvoiceRequestBilling.from_dict(create_invoice_request_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


