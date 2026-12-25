# payzu_gateway.LinksApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_merchant_link**](LinksApi.md#cancel_merchant_link) | **POST** /v2/links/{link_id}/cancellations | Cancelar link de pagamento
[**create_merchant_link**](LinksApi.md#create_merchant_link) | **POST** /v2/links | Criar link de pagamento
[**get_merchant_link**](LinksApi.md#get_merchant_link) | **GET** /v2/links/{link_id} | Consultar link de pagamento
[**get_merchant_links_summary**](LinksApi.md#get_merchant_links_summary) | **GET** /v2/links/summary | Consultar resumo dos links
[**list_merchant_links**](LinksApi.md#list_merchant_links) | **GET** /v2/links | Listar links de pagamento
[**reactivate_merchant_link**](LinksApi.md#reactivate_merchant_link) | **POST** /v2/links/{link_id}/reactivations | Reativar link de pagamento
[**search_merchant_links**](LinksApi.md#search_merchant_links) | **POST** /v2/links/search | Buscar links de pagamento
[**update_merchant_link**](LinksApi.md#update_merchant_link) | **PATCH** /v2/links/{link_id} | Alterar link de pagamento


# **cancel_merchant_link**
> PaymentLink cancel_merchant_link(link_id, idempotency_key=idempotency_key, cancel_payment_link_request=cancel_payment_link_request)

Cancelar link de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.cancel_payment_link_request import CancelPaymentLinkRequest
from payzu_gateway.models.payment_link import PaymentLink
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
    api_instance = payzu_gateway.LinksApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | ID do link de pagamento.
    idempotency_key = '2bde6305-bde3-4c42-96ae-acb2d76525e8' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    cancel_payment_link_request = {"note":"Evento adiado"} # CancelPaymentLinkRequest | Para cancelar o link sem registrar uma observação, envie a requisição sem corpo. (optional)

    try:
        # Cancelar link de pagamento
        api_response = api_instance.cancel_merchant_link(link_id, idempotency_key=idempotency_key, cancel_payment_link_request=cancel_payment_link_request)
        print("The response of LinksApi->cancel_merchant_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->cancel_merchant_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| ID do link de pagamento. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 
 **cancel_payment_link_request** | [**CancelPaymentLinkRequest**](CancelPaymentLinkRequest.md)| Para cancelar o link sem registrar uma observação, envie a requisição sem corpo. | [optional] 

### Return type

[**PaymentLink**](PaymentLink.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Dados inválidos |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_merchant_link**
> PaymentLink create_merchant_link(create_payment_link_request, idempotency_key=idempotency_key)

Criar link de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.create_payment_link_request import CreatePaymentLinkRequest
from payzu_gateway.models.payment_link import PaymentLink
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
    api_instance = payzu_gateway.LinksApi(api_client)
    create_payment_link_request = {"name":"Ingresso VIP","description":"Ingresso com acesso à área VIP","amount":15000,"payment_settings":{"accepted_methods":["pix","credit_card","boleto"],"credit_card":{"max_installments":3},"boleto":{"due_days":5}},"max_payments":100,"external_reference":"evento-2026","soft_descriptor":"LOJA MARIA","expires_at":"2026-12-31T23:59:59.000Z","redirect_url":"https://loja.example.com/obrigado","discounts":[{"payment_method":"pix","type":"percentage","value":5,"public_description":"5% no Pix"}]} # CreatePaymentLinkRequest | Informe os meios de pagamento em payment_methods ou em payment_settings.accepted_methods.
    idempotency_key = '3ba91ad9-f6d9-47e0-b609-92478fa05c36' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Criar link de pagamento
        api_response = api_instance.create_merchant_link(create_payment_link_request, idempotency_key=idempotency_key)
        print("The response of LinksApi->create_merchant_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->create_merchant_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_payment_link_request** | [**CreatePaymentLinkRequest**](CreatePaymentLinkRequest.md)| Informe os meios de pagamento em payment_methods ou em payment_settings.accepted_methods. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**PaymentLink**](PaymentLink.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Link criado |  -  |
**400** | Dados inválidos |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_merchant_link**
> PaymentLink get_merchant_link(link_id)

Consultar link de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_link import PaymentLink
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
    api_instance = payzu_gateway.LinksApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | ID do link de pagamento.

    try:
        # Consultar link de pagamento
        api_response = api_instance.get_merchant_link(link_id)
        print("The response of LinksApi->get_merchant_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->get_merchant_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| ID do link de pagamento. | 

### Return type

[**PaymentLink**](PaymentLink.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_merchant_links_summary**
> PaymentLinkSummary get_merchant_links_summary()

Consultar resumo dos links

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_link_summary import PaymentLinkSummary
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
    api_instance = payzu_gateway.LinksApi(api_client)

    try:
        # Consultar resumo dos links
        api_response = api_instance.get_merchant_links_summary()
        print("The response of LinksApi->get_merchant_links_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->get_merchant_links_summary: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PaymentLinkSummary**](PaymentLinkSummary.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_merchant_links**
> PaymentLinkPage list_merchant_links(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, search=search)

Listar links de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_link_page import PaymentLinkPage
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
    api_instance = payzu_gateway.LinksApi(api_client)
    cursor = 'cursor_example' # str | Cursor retornado em next_cursor na página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'active' # str | Filtra pelo status do link. (optional)
    search = 'search_example' # str | Busca no nome, na descrição, na sua referência e no ID do link. (optional)

    try:
        # Listar links de pagamento
        api_response = api_instance.list_merchant_links(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, search=search)
        print("The response of LinksApi->list_merchant_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->list_merchant_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Cursor retornado em next_cursor na página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status do link. | [optional] 
 **search** | **str**| Busca no nome, na descrição, na sua referência e no ID do link. | [optional] 

### Return type

[**PaymentLinkPage**](PaymentLinkPage.md)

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

# **reactivate_merchant_link**
> PaymentLink reactivate_merchant_link(link_id, idempotency_key=idempotency_key)

Reativar link de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_link import PaymentLink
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
    api_instance = payzu_gateway.LinksApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | ID do link de pagamento.
    idempotency_key = '6ee426ae-1d6e-4d99-b121-948e03450c20' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Reativar link de pagamento
        api_response = api_instance.reactivate_merchant_link(link_id, idempotency_key=idempotency_key)
        print("The response of LinksApi->reactivate_merchant_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->reactivate_merchant_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| ID do link de pagamento. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**PaymentLink**](PaymentLink.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_merchant_links**
> PaymentLinkPage search_merchant_links(search_payment_links_request)

Buscar links de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_link_page import PaymentLinkPage
from payzu_gateway.models.search_payment_links_request import SearchPaymentLinksRequest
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
    api_instance = payzu_gateway.LinksApi(api_client)
    search_payment_links_request = {"external_reference":"evento-2026","limit":20} # SearchPaymentLinksRequest | 

    try:
        # Buscar links de pagamento
        api_response = api_instance.search_merchant_links(search_payment_links_request)
        print("The response of LinksApi->search_merchant_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->search_merchant_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_payment_links_request** | [**SearchPaymentLinksRequest**](SearchPaymentLinksRequest.md)|  | 

### Return type

[**PaymentLinkPage**](PaymentLinkPage.md)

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

# **update_merchant_link**
> PaymentLink update_merchant_link(link_id, update_payment_link_request, idempotency_key=idempotency_key)

Alterar link de pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_link import PaymentLink
from payzu_gateway.models.update_payment_link_request import UpdatePaymentLinkRequest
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
    api_instance = payzu_gateway.LinksApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | ID do link de pagamento.
    update_payment_link_request = {"boleto_due_days":7,"expires_at":"2027-01-15T23:59:59.000Z","max_payments":150,"soft_descriptor":"MARIA EVENTOS"} # UpdatePaymentLinkRequest | Envie ao menos um campo para alterar o link. Para remover o nome da fatura do cartão, envie soft_descriptor com valor null.
    idempotency_key = '898c51a9-637c-4b26-a2a8-9da6c9255171' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar link de pagamento
        api_response = api_instance.update_merchant_link(link_id, update_payment_link_request, idempotency_key=idempotency_key)
        print("The response of LinksApi->update_merchant_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LinksApi->update_merchant_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| ID do link de pagamento. | 
 **update_payment_link_request** | [**UpdatePaymentLinkRequest**](UpdatePaymentLinkRequest.md)| Envie ao menos um campo para alterar o link. Para remover o nome da fatura do cartão, envie soft_descriptor com valor null. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**PaymentLink**](PaymentLink.md)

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
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

