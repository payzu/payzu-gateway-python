# CreateInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** | ID de um cliente cadastrado. | [optional] 
**customer** | [**CreateInvoiceRequestCustomer**](CreateInvoiceRequestCustomer.md) | Dados de quem paga, no lugar de customer_id. | [optional] 
**description** | **str** | Descrição da fatura, que o cliente vê. | 
**external_reference** | **str** | Sua referência da fatura, como o número do pedido. | [optional] 
**currency** | **str** | Moeda da fatura. | [optional] 
**items** | [**List[CreateInvoiceRequestItem]**](CreateInvoiceRequestItem.md) | Itens da fatura. | [optional] 
**amount** | **int** | Valor da fatura, já com o desconto, em centavos. | [optional] 
**total_discount** | **int** | Desconto da fatura, em centavos. | [optional] 
**payment_methods** | **List[str]** | Meios de pagamento aceitos. | [optional] 
**payment_settings** | [**CreateInvoiceRequestPaymentSettings**](CreateInvoiceRequestPaymentSettings.md) | Como a fatura pode ser paga. | [optional] 
**max_installments** | **int** | Máximo de parcelas no cartão. | [optional] 
**boleto_due_days** | **int** | Dias até o vencimento do boleto gerado. | [optional] 
**due_at** | **datetime** | Vencimento mostrado ao cliente. | [optional] 
**expires_at** | **datetime** | Data de expiração. | [optional] 
**billing** | [**CreateInvoiceRequestBilling**](CreateInvoiceRequestBilling.md) | Prazos da fatura. | [optional] 
**payment** | [**CreateInvoiceRequestPayment**](CreateInvoiceRequestPayment.md) | Tentativa de pagamento na criação; sem ela, o cliente paga pela url. | [optional] 
**redirect_url** | **str** | Endereço para redirecionar o cliente após o pagamento. | [optional] 
**cancel_url** | **str** | Página que o comprador vê ao desistir do pagamento. | [optional] 
**soft_descriptor** | **str** | Nome da loja que aparece na fatura do cartão, a menos que o pagamento informe outro nome. Use de 1 a 13 caracteres, com pelo menos uma letra. São aceitos números, espaços e letras sem acento. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request import CreateInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequest from a JSON string
create_invoice_request_instance = CreateInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequest.to_json())

# convert the object into a dict
create_invoice_request_dict = create_invoice_request_instance.to_dict()
# create an instance of CreateInvoiceRequest from a dict
create_invoice_request_from_dict = CreateInvoiceRequest.from_dict(create_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


