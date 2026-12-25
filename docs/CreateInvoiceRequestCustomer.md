# CreateInvoiceRequestCustomer

Dados de quem paga, no lugar de customer_id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**email** | **str** |  | 
**phone** | **str** |  | [optional] 
**birth_date** | **str** |  | [optional] 
**document** | **str** |  | 
**address** | [**CustomerAddressRequest**](CustomerAddressRequest.md) |  | [optional] 
**metadata** | **Dict[str, str]** |  | [optional] 
**document_type** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_customer import CreateInvoiceRequestCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestCustomer from a JSON string
create_invoice_request_customer_instance = CreateInvoiceRequestCustomer.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestCustomer.to_json())

# convert the object into a dict
create_invoice_request_customer_dict = create_invoice_request_customer_instance.to_dict()
# create an instance of CreateInvoiceRequestCustomer from a dict
create_invoice_request_customer_from_dict = CreateInvoiceRequestCustomer.from_dict(create_invoice_request_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


