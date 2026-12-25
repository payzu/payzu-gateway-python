# CheckoutInvoicePaymentPix

Dados do Pix; só vem no pagamento com Pix.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**qr_code_text** | **str** | Pix copia e cola. | [optional] 
**qr_code_url** | **str** | Sempre nulo: monte o QR Code com qr_code_text. | [optional] 
**expires_at** | **str** | Quando o QR Code vence. | [optional] 
**end_to_end_id** | **str** | ID do Pix no Banco Central; nulo até o pagamento. | [optional] 
**qr_code** | **str** | Conteúdo do QR Code, o mesmo do copia e cola. | [optional] 
**copy_paste** | **str** | Código Pix copia e cola. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_pix import CheckoutInvoicePaymentPix

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentPix from a JSON string
checkout_invoice_payment_pix_instance = CheckoutInvoicePaymentPix.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentPix.to_json())

# convert the object into a dict
checkout_invoice_payment_pix_dict = checkout_invoice_payment_pix_instance.to_dict()
# create an instance of CheckoutInvoicePaymentPix from a dict
checkout_invoice_payment_pix_from_dict = CheckoutInvoicePaymentPix.from_dict(checkout_invoice_payment_pix_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


