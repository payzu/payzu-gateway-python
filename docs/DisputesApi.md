# payzu_gateway.DisputesApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_merchant_dispute**](DisputesApi.md#accept_merchant_dispute) | **POST** /v2/disputes/{dispute_id}/acceptances | Aceitar uma contestação
[**defend_merchant_dispute**](DisputesApi.md#defend_merchant_dispute) | **POST** /v2/disputes/{dispute_id}/defenses | Defender uma contestação
[**get_merchant_dispute**](DisputesApi.md#get_merchant_dispute) | **GET** /v2/disputes/{dispute_id} | Consultar uma contestação
[**get_merchant_dispute_document**](DisputesApi.md#get_merchant_dispute_document) | **GET** /v2/disputes/{dispute_id}/document | Baixar documento da contestação
[**list_merchant_disputes**](DisputesApi.md#list_merchant_disputes) | **GET** /v2/disputes | Listar as contestações


# **accept_merchant_dispute**
> Dispute accept_merchant_dispute(dispute_id, idempotency_key=idempotency_key)

Aceitar uma contestação

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.dispute import Dispute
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
    api_instance = payzu_gateway.DisputesApi(api_client)
    dispute_id = 'chb_4TnW8xQcLb2MzYv7KdRh3E' # str | Identificador da contestação (chb_...).
    idempotency_key = '71d08784-d6c1-414f-aa73-adb12b2a39e8' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Aceitar uma contestação
        api_response = api_instance.accept_merchant_dispute(dispute_id, idempotency_key=idempotency_key)
        print("The response of DisputesApi->accept_merchant_dispute:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DisputesApi->accept_merchant_dispute: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dispute_id** | **str**| Identificador da contestação (chb_...). | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Dispute**](Dispute.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Contestação aceita |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **defend_merchant_dispute**
> Dispute defend_merchant_dispute(dispute_id, reason, document)

Defender uma contestação

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.dispute import Dispute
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
    api_instance = payzu_gateway.DisputesApi(api_client)
    dispute_id = 'chb_4TnW8xQcLb2MzYv7KdRh3E' # str | Identificador da contestação (chb_...).
    reason = 'reason_example' # str | Justificativa da defesa.
    document = None # bytes | Um arquivo PDF, JPEG ou PNG de até 8 MB.

    try:
        # Defender uma contestação
        api_response = api_instance.defend_merchant_dispute(dispute_id, reason, document)
        print("The response of DisputesApi->defend_merchant_dispute:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DisputesApi->defend_merchant_dispute: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dispute_id** | **str**| Identificador da contestação (chb_...). | 
 **reason** | **str**| Justificativa da defesa. | 
 **document** | **bytes**| Um arquivo PDF, JPEG ou PNG de até 8 MB. | 

### Return type

[**Dispute**](Dispute.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Defesa enviada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**413** | Documento acima do limite |  -  |
**422** | Operação recusada |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_merchant_dispute**
> Dispute get_merchant_dispute(dispute_id)

Consultar uma contestação

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.dispute import Dispute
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
    api_instance = payzu_gateway.DisputesApi(api_client)
    dispute_id = 'chb_4TnW8xQcLb2MzYv7KdRh3E' # str | Identificador da contestação (chb_...).

    try:
        # Consultar uma contestação
        api_response = api_instance.get_merchant_dispute(dispute_id)
        print("The response of DisputesApi->get_merchant_dispute:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DisputesApi->get_merchant_dispute: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dispute_id** | **str**| Identificador da contestação (chb_...). | 

### Return type

[**Dispute**](Dispute.md)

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

# **get_merchant_dispute_document**
> bytes get_merchant_dispute_document(dispute_id)

Baixar documento da contestação

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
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
    api_instance = payzu_gateway.DisputesApi(api_client)
    dispute_id = 'chb_4TnW8xQcLb2MzYv7KdRh3E' # str | Identificador da contestação.

    try:
        # Baixar documento da contestação
        api_response = api_instance.get_merchant_dispute_document(dispute_id)
        print("The response of DisputesApi->get_merchant_dispute_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DisputesApi->get_merchant_dispute_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dispute_id** | **str**| Identificador da contestação. | 

### Return type

**bytes**

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pdf, image/*, application/octet-stream, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Arquivo binário da defesa. |  * Content-Disposition - Nome original do documento de defesa em anexo (RFC 5987 UTF-8). <br>  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_merchant_disputes**
> DisputePage list_merchant_disputes(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, invoice_id=invoice_id)

Listar as contestações

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.dispute_page import DisputePage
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
    api_instance = payzu_gateway.DisputesApi(api_client)
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'received' # str | Filtra pelo status da contestação. (optional)
    invoice_id = 'invoice_id_example' # str | Filtra pelo ID da fatura. (optional)

    try:
        # Listar as contestações
        api_response = api_instance.list_merchant_disputes(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, invoice_id=invoice_id)
        print("The response of DisputesApi->list_merchant_disputes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DisputesApi->list_merchant_disputes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status da contestação. | [optional] 
 **invoice_id** | **str**| Filtra pelo ID da fatura. | [optional] 

### Return type

[**DisputePage**](DisputePage.md)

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

