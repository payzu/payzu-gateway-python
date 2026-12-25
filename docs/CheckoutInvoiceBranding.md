# CheckoutInvoiceBranding

Dados da conta para montar a página de pagamento.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | Nome de exibição da conta. | [optional] 
**logo_url** | **str** | Endereço do logo da conta. | [optional] 
**brand_color** | **str** | Cor da conta. | [optional] 
**site_url** | **str** | Site da conta. | [optional] 
**support** | [**CheckoutInvoiceMerchantSupport**](CheckoutInvoiceMerchantSupport.md) | Contatos de suporte da conta. | [optional] 
**tokenization_public_key** | **str** | Chave pública para tokenizar o cartão no navegador; nula quando indisponível. | [optional] 
**three_d_secure_enabled** | **bool** | Indica se a autenticação 3DS está ligada no cartão. | [optional] 
**three_d_secure_required** | **bool** | Indica se a autenticação 3DS é obrigatória no cartão. | [optional] 
**antifraud_enabled** | **bool** | Indica se a análise antifraude está ligada no cartão. | [optional] 
**antifraud_required** | **bool** | Indica se a análise antifraude é obrigatória no cartão. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_branding import CheckoutInvoiceBranding

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceBranding from a JSON string
checkout_invoice_branding_instance = CheckoutInvoiceBranding.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceBranding.to_json())

# convert the object into a dict
checkout_invoice_branding_dict = checkout_invoice_branding_instance.to_dict()
# create an instance of CheckoutInvoiceBranding from a dict
checkout_invoice_branding_from_dict = CheckoutInvoiceBranding.from_dict(checkout_invoice_branding_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


