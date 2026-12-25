# CheckoutInvoiceCustomer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do cliente. | [optional] 
**name** | **str** | Nome do cliente. | [optional] 
**email** | **str** | E-mail do cliente, mascarado. | [optional] 
**document** | **str** | CPF ou CNPJ do cliente, mascarado. | [optional] 
**document_type** | **str** | Tipo do documento. | [optional] 
**phone** | **str** | Celular do cliente, mascarado. | [optional] 
**address_on_file** | **bool** | Indica se o cliente já tem endereço no cadastro; sem ele, o cartão leva address. | [optional] 
**opt_out_url** | **str** | Link para o cliente parar de receber avisos da conta; nulo sem aviso ligado ou depois do pedido. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_customer import CheckoutInvoiceCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceCustomer from a JSON string
checkout_invoice_customer_instance = CheckoutInvoiceCustomer.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceCustomer.to_json())

# convert the object into a dict
checkout_invoice_customer_dict = checkout_invoice_customer_instance.to_dict()
# create an instance of CheckoutInvoiceCustomer from a dict
checkout_invoice_customer_from_dict = CheckoutInvoiceCustomer.from_dict(checkout_invoice_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


