# payzu_gateway.InvoicesApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_merchant_invoice**](InvoicesApi.md#cancel_merchant_invoice) | **POST** /v2/invoices/{invoice_id}/cancellations | Cancelar uma fatura
[**create_merchant_invoice**](InvoicesApi.md#create_merchant_invoice) | **POST** /v2/invoices | Criar uma fatura
[**get_merchant_invoice**](InvoicesApi.md#get_merchant_invoice) | **GET** /v2/invoices/{invoice_id} | Consultar uma fatura
[**list_merchant_invoices**](InvoicesApi.md#list_merchant_invoices) | **GET** /v2/invoices | Listar as faturas
[**pay_merchant_invoice**](InvoicesApi.md#pay_merchant_invoice) | **POST** /v2/invoices/{invoice_id}/payments | Pagar uma fatura
[**refund_merchant_invoice**](InvoicesApi.md#refund_merchant_invoice) | **POST** /v2/invoices/{invoice_id}/refunds | Estornar uma fatura
[**search_merchant_invoices**](InvoicesApi.md#search_merchant_invoices) | **POST** /v2/invoices/search | Buscar faturas
[**send_merchant_invoice_notification**](InvoicesApi.md#send_merchant_invoice_notification) | **POST** /v2/invoices/{invoice_id}/notifications | Enviar uma fatura ao cliente


# **cancel_merchant_invoice**
> Invoice cancel_merchant_invoice(invoice_id, idempotency_key=idempotency_key, cancel_invoice_request=cancel_invoice_request)

Cancelar uma fatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.cancel_invoice_request import CancelInvoiceRequest
from payzu_gateway.models.invoice import Invoice
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    invoice_id = 'in_2WcN6xQmLb9TzYv4KdRh8E' # str | ID da fatura.
    idempotency_key = '00338f3d-5c34-4866-a535-1f66854bd272' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    cancel_invoice_request = {"note":"Pedido desistido pelo cliente"} # CancelInvoiceRequest | Para cancelar a fatura sem registrar uma observação, envie a requisição sem corpo. (optional)

    try:
        # Cancelar uma fatura
        api_response = api_instance.cancel_merchant_invoice(invoice_id, idempotency_key=idempotency_key, cancel_invoice_request=cancel_invoice_request)
        print("The response of InvoicesApi->cancel_merchant_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->cancel_merchant_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 
 **cancel_invoice_request** | [**CancelInvoiceRequest**](CancelInvoiceRequest.md)| Para cancelar a fatura sem registrar uma observação, envie a requisição sem corpo. | [optional] 

### Return type

[**Invoice**](Invoice.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Fatura cancelada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_merchant_invoice**
> Invoice create_merchant_invoice(idempotency_key, create_invoice_request)

Criar uma fatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.create_invoice_request import CreateInvoiceRequest
from payzu_gateway.models.invoice import Invoice
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    idempotency_key = 'a3f1c9e2-7b4d-4e8a-9c6f-1d2e3f4a5b6c' # str | Obrigatória. Chave única para evitar cobrança duplicada. Se perder a resposta, repita a mesma chave e o mesmo corpo em até 24 horas.
    create_invoice_request = {"description":"Pedido 1234","external_reference":"pedido-1234","amount":10000,"customer":{"name":"Maria Souza","email":"maria@exemplo.com.br","document":"52998224725","document_type":"cpf"},"payment_methods":["credit_card"],"payment":{"method":"credit_card","credit_card":{"card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I","installments":1}}} # CreateInvoiceRequest | 

    try:
        # Criar uma fatura
        api_response = api_instance.create_merchant_invoice(idempotency_key, create_invoice_request)
        print("The response of InvoicesApi->create_merchant_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->create_merchant_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**| Obrigatória. Chave única para evitar cobrança duplicada. Se perder a resposta, repita a mesma chave e o mesmo corpo em até 24 horas. | 
 **create_invoice_request** | [**CreateInvoiceRequest**](CreateInvoiceRequest.md)|  | 

### Return type

[**Invoice**](Invoice.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Fatura criada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
**500** | Erro interno |  -  |
**502** | Cobrança sem confirmação |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_merchant_invoice**
> InvoiceDetail get_merchant_invoice(invoice_id)

Consultar uma fatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.invoice_detail import InvoiceDetail
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    invoice_id = 'in_3RtY8mKcVb5NwXz2QdLh7E' # str | ID da fatura.

    try:
        # Consultar uma fatura
        api_response = api_instance.get_merchant_invoice(invoice_id)
        print("The response of InvoicesApi->get_merchant_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_merchant_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 

### Return type

[**InvoiceDetail**](InvoiceDetail.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_merchant_invoices**
> InvoicePage list_merchant_invoices(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, payment_method=payment_method, customer_id=customer_id, subscription_id=subscription_id, payment_link_id=payment_link_id, external_reference=external_reference, due_from=due_from, due_to=due_to, paid_from=paid_from, paid_to=paid_to, updated_from=updated_from, updated_to=updated_to, search=search)

Listar as faturas

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.invoice_page import InvoicePage
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2026-12-01' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2026-12-31' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'paid' # str | Filtra pelo status da fatura. (optional)
    payment_method = 'credit_card' # str | Faturas com alguma tentativa neste meio de pagamento. (optional)
    customer_id = 'customer_id_example' # str | Filtra pelo ID do cliente. (optional)
    subscription_id = 'subscription_id_example' # str | Filtra pelo ID da assinatura. (optional)
    payment_link_id = 'payment_link_id_example' # str | Filtra pelo ID do link de pagamento. (optional)
    external_reference = 'external_reference_example' # str | Filtra pela sua referência. (optional)
    due_from = '2013-10-20' # date | Vencimento a partir deste dia, no horário de Brasília. (optional)
    due_to = '2013-10-20' # date | Vencimento até este dia, no horário de Brasília. (optional)
    paid_from = '2013-10-20' # date | Pagas a partir deste dia, no horário de Brasília. (optional)
    paid_to = '2013-10-20' # date | Pagas até este dia, no horário de Brasília. (optional)
    updated_from = '2013-10-20' # date | Inclua alterações a partir deste dia, no horário de Brasília. (optional)
    updated_to = '2013-10-20' # date | Alteradas até este dia, no horário de Brasília. (optional)
    search = 'search_example' # str | Busca na descrição, na sua referência e no ID da fatura. (optional)

    try:
        # Listar as faturas
        api_response = api_instance.list_merchant_invoices(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, payment_method=payment_method, customer_id=customer_id, subscription_id=subscription_id, payment_link_id=payment_link_id, external_reference=external_reference, due_from=due_from, due_to=due_to, paid_from=paid_from, paid_to=paid_to, updated_from=updated_from, updated_to=updated_to, search=search)
        print("The response of InvoicesApi->list_merchant_invoices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->list_merchant_invoices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status da fatura. | [optional] 
 **payment_method** | **str**| Faturas com alguma tentativa neste meio de pagamento. | [optional] 
 **customer_id** | **str**| Filtra pelo ID do cliente. | [optional] 
 **subscription_id** | **str**| Filtra pelo ID da assinatura. | [optional] 
 **payment_link_id** | **str**| Filtra pelo ID do link de pagamento. | [optional] 
 **external_reference** | **str**| Filtra pela sua referência. | [optional] 
 **due_from** | **date**| Vencimento a partir deste dia, no horário de Brasília. | [optional] 
 **due_to** | **date**| Vencimento até este dia, no horário de Brasília. | [optional] 
 **paid_from** | **date**| Pagas a partir deste dia, no horário de Brasília. | [optional] 
 **paid_to** | **date**| Pagas até este dia, no horário de Brasília. | [optional] 
 **updated_from** | **date**| Inclua alterações a partir deste dia, no horário de Brasília. | [optional] 
 **updated_to** | **date**| Alteradas até este dia, no horário de Brasília. | [optional] 
 **search** | **str**| Busca na descrição, na sua referência e no ID da fatura. | [optional] 

### Return type

[**InvoicePage**](InvoicePage.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pay_merchant_invoice**
> InvoiceDetail pay_merchant_invoice(invoice_id, idempotency_key, pay_invoice_request)

Pagar uma fatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.invoice_detail import InvoiceDetail
from payzu_gateway.models.pay_invoice_request import PayInvoiceRequest
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    invoice_id = 'in_3RtY8mKcVb5NwXz2QdLh7E' # str | ID da fatura.
    idempotency_key = '8e24a4bf-85e4-4a96-af65-694d3336c9f1' # str | Repita esta chave e o mesmo corpo se perder a resposta.
    pay_invoice_request = {"method":"credit_card","credit_card":{"saved_card_id":"card_GL2pIWf5pznF4qwg2KKd5v","installments":1}} # PayInvoiceRequest | 

    try:
        # Pagar uma fatura
        api_response = api_instance.pay_merchant_invoice(invoice_id, idempotency_key, pay_invoice_request)
        print("The response of InvoicesApi->pay_merchant_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->pay_merchant_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 
 **idempotency_key** | **str**| Repita esta chave e o mesmo corpo se perder a resposta. | 
 **pay_invoice_request** | [**PayInvoiceRequest**](PayInvoiceRequest.md)|  | 

### Return type

[**InvoiceDetail**](InvoiceDetail.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Tentativa feita |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
**500** | Erro interno |  -  |
**502** | Cobrança sem confirmação |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **refund_merchant_invoice**
> Refund refund_merchant_invoice(invoice_id, idempotency_key, refund_invoice_request=refund_invoice_request)

Estornar uma fatura

Confira o pagamento mais recente com status paid. A API aceita estorno integral de cartão ou Pix. Se o pagamento for por boleto, a API retorna 422 com PZ400 e não cria um estorno.

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.refund import Refund
from payzu_gateway.models.refund_invoice_request import RefundInvoiceRequest
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    invoice_id = 'in_7Kd2QmXvB9LtYc4WnRz8Hs' # str | ID da fatura.
    idempotency_key = 'e2cc624a-7f7a-4219-850e-c93991139d00' # str | Repita esta chave e o mesmo corpo se perder a resposta.
    refund_invoice_request = {"cancels_subscription":false} # RefundInvoiceRequest | Sem corpo, a API usa refund_cancels_subscription da conta. O cabeçalho Idempotency-Key continua obrigatório. (optional)

    try:
        # Estornar uma fatura
        api_response = api_instance.refund_merchant_invoice(invoice_id, idempotency_key, refund_invoice_request=refund_invoice_request)
        print("The response of InvoicesApi->refund_merchant_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->refund_merchant_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 
 **idempotency_key** | **str**| Repita esta chave e o mesmo corpo se perder a resposta. | 
 **refund_invoice_request** | [**RefundInvoiceRequest**](RefundInvoiceRequest.md)| Sem corpo, a API usa refund_cancels_subscription da conta. O cabeçalho Idempotency-Key continua obrigatório. | [optional] 

### Return type

[**Refund**](Refund.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Estorno pedido |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada. Se o pagamento selecionado for por boleto, a API retorna PZ400. Se a fatura não tiver um pagamento com status paid, retorna PZ407. |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_merchant_invoices**
> InvoicePage search_merchant_invoices(search_invoices_request)

Buscar faturas

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.invoice_page import InvoicePage
from payzu_gateway.models.search_invoices_request import SearchInvoicesRequest
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    search_invoices_request = {"customer_id":"cus_bdQT0ls1QMIXVuhngvhbwC","status":"paid","paid_from":"2026-12-01","paid_to":"2026-12-31","limit":20} # SearchInvoicesRequest | 

    try:
        # Buscar faturas
        api_response = api_instance.search_merchant_invoices(search_invoices_request)
        print("The response of InvoicesApi->search_merchant_invoices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->search_merchant_invoices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_invoices_request** | [**SearchInvoicesRequest**](SearchInvoicesRequest.md)|  | 

### Return type

[**InvoicePage**](InvoicePage.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **send_merchant_invoice_notification**
> NotificationDispatch send_merchant_invoice_notification(invoice_id, idempotency_key=idempotency_key, notify_invoice_request=notify_invoice_request)

Enviar uma fatura ao cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.notification_dispatch import NotificationDispatch
from payzu_gateway.models.notify_invoice_request import NotifyInvoiceRequest
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: merchantApiKey
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): oauthBearer
configuration = payzu_gateway.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.InvoicesApi(api_client)
    invoice_id = 'in_2WcN6xQmLb9TzYv4KdRh8E' # str | ID da fatura.
    idempotency_key = 'fad4f53a-f475-42fc-b5ae-5000cb946a4a' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    notify_invoice_request = {"channel":"email"} # NotifyInvoiceRequest | Se enviar a requisição sem corpo, o cliente recebe o aviso por e-mail. (optional)

    try:
        # Enviar uma fatura ao cliente
        api_response = api_instance.send_merchant_invoice_notification(invoice_id, idempotency_key=idempotency_key, notify_invoice_request=notify_invoice_request)
        print("The response of InvoicesApi->send_merchant_invoice_notification:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->send_merchant_invoice_notification: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 
 **notify_invoice_request** | [**NotifyInvoiceRequest**](NotifyInvoiceRequest.md)| Se enviar a requisição sem corpo, o cliente recebe o aviso por e-mail. | [optional] 

### Return type

[**NotificationDispatch**](NotificationDispatch.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Aviso criado |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  -  |
**429** | Uma vez por hora |  -  |
**500** | Erro interno |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

