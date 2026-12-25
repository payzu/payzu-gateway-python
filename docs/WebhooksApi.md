# payzu_gateway.WebhooksApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_merchant_webhook_endpoint**](WebhooksApi.md#create_merchant_webhook_endpoint) | **POST** /v2/webhooks | Cadastrar um webhook
[**delete_merchant_webhook_endpoint**](WebhooksApi.md#delete_merchant_webhook_endpoint) | **DELETE** /v2/webhooks/{webhook_id} | Excluir um webhook
[**get_merchant_webhook_endpoint**](WebhooksApi.md#get_merchant_webhook_endpoint) | **GET** /v2/webhooks/{webhook_id} | Consultar um webhook
[**list_merchant_webhook_deliveries**](WebhooksApi.md#list_merchant_webhook_deliveries) | **GET** /v2/webhooks/{webhook_id}/deliveries | Listar entregas de um webhook
[**list_merchant_webhook_endpoints**](WebhooksApi.md#list_merchant_webhook_endpoints) | **GET** /v2/webhooks | Listar os webhooks cadastrados
[**retry_merchant_webhook_delivery**](WebhooksApi.md#retry_merchant_webhook_delivery) | **POST** /v2/webhooks/{webhook_id}/deliveries/{delivery_id}/retries | Reenviar uma entrega
[**rotate_merchant_webhook_secret**](WebhooksApi.md#rotate_merchant_webhook_secret) | **POST** /v2/webhooks/{webhook_id}/secrets | Trocar o segredo de um webhook
[**update_merchant_webhook_endpoint**](WebhooksApi.md#update_merchant_webhook_endpoint) | **PATCH** /v2/webhooks/{webhook_id} | Alterar um webhook


# **create_merchant_webhook_endpoint**
> WebhookEndpointWithSecret create_merchant_webhook_endpoint(create_webhook_request)

Cadastrar um webhook

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.create_webhook_request import CreateWebhookRequest
from payzu_gateway.models.webhook_endpoint_with_secret import WebhookEndpointWithSecret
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    create_webhook_request = {"url":"https://loja.example.com/webhooks/payzu","description":"Pedidos da loja","events":["invoice.paid","invoice.payment_failed","subscription.canceled"]} # CreateWebhookRequest | 

    try:
        # Cadastrar um webhook
        api_response = api_instance.create_merchant_webhook_endpoint(create_webhook_request)
        print("The response of WebhooksApi->create_merchant_webhook_endpoint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->create_merchant_webhook_endpoint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_webhook_request** | [**CreateWebhookRequest**](CreateWebhookRequest.md)|  | 

### Return type

[**WebhookEndpointWithSecret**](WebhookEndpointWithSecret.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Webhook cadastrado |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**422** | Operação recusada |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_merchant_webhook_endpoint**
> delete_merchant_webhook_endpoint(webhook_id, idempotency_key=idempotency_key)

Excluir um webhook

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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    webhook_id = 'whe_oeQa3G4R1B4IW9KNJAiP1l' # str | ID do webhook.
    idempotency_key = 'e7fed947-7847-4564-bc66-39c2a1bdece5' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Excluir um webhook
        api_instance.delete_merchant_webhook_endpoint(webhook_id, idempotency_key=idempotency_key)
    except Exception as e:
        print("Exception when calling WebhooksApi->delete_merchant_webhook_endpoint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| ID do webhook. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

void (empty response body)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Sem conteúdo |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_merchant_webhook_endpoint**
> Webhook get_merchant_webhook_endpoint(webhook_id)

Consultar um webhook

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.webhook import Webhook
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    webhook_id = 'whe_oeQa3G4R1B4IW9KNJAiP1l' # str | ID do webhook.

    try:
        # Consultar um webhook
        api_response = api_instance.get_merchant_webhook_endpoint(webhook_id)
        print("The response of WebhooksApi->get_merchant_webhook_endpoint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_merchant_webhook_endpoint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| ID do webhook. | 

### Return type

[**Webhook**](Webhook.md)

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

# **list_merchant_webhook_deliveries**
> WebhookDeliveryPage list_merchant_webhook_deliveries(webhook_id, cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, event_type=event_type)

Listar entregas de um webhook

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.webhook_delivery_page import WebhookDeliveryPage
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    webhook_id = 'whe_oeQa3G4R1B4IW9KNJAiP1l' # str | Identificador do webhook cujas entregas serão listadas.
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'failed' # str | Filtra pelo status da entrega. (optional)
    event_type = 'invoice.created' # str | Filtra pelo tipo do evento. (optional)

    try:
        # Listar entregas de um webhook
        api_response = api_instance.list_merchant_webhook_deliveries(webhook_id, cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, event_type=event_type)
        print("The response of WebhooksApi->list_merchant_webhook_deliveries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->list_merchant_webhook_deliveries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| Identificador do webhook cujas entregas serão listadas. | 
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status da entrega. | [optional] 
 **event_type** | **str**| Filtra pelo tipo do evento. | [optional] 

### Return type

[**WebhookDeliveryPage**](WebhookDeliveryPage.md)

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

# **list_merchant_webhook_endpoints**
> WebhookEndpointList list_merchant_webhook_endpoints(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status)

Listar os webhooks cadastrados

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.webhook_endpoint_list import WebhookEndpointList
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'active' # str | Filtra pelo status do webhook. (optional)

    try:
        # Listar os webhooks cadastrados
        api_response = api_instance.list_merchant_webhook_endpoints(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status)
        print("The response of WebhooksApi->list_merchant_webhook_endpoints:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->list_merchant_webhook_endpoints: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status do webhook. | [optional] 

### Return type

[**WebhookEndpointList**](WebhookEndpointList.md)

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

# **retry_merchant_webhook_delivery**
> WebhookDelivery retry_merchant_webhook_delivery(webhook_id, delivery_id, idempotency_key=idempotency_key)

Reenviar uma entrega

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.webhook_delivery import WebhookDelivery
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    webhook_id = 'whe_oeQa3G4R1B4IW9KNJAiP1l' # str | Identificador do webhook dono da entrega.
    delivery_id = 'whd_4KcP9xQmTb2NzWv6LdRh8Y' # str | ID da entrega.
    idempotency_key = '7f97f390-1932-4e99-9199-3d54c052af5b' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Reenviar uma entrega
        api_response = api_instance.retry_merchant_webhook_delivery(webhook_id, delivery_id, idempotency_key=idempotency_key)
        print("The response of WebhooksApi->retry_merchant_webhook_delivery:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->retry_merchant_webhook_delivery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| Identificador do webhook dono da entrega. | 
 **delivery_id** | **str**| ID da entrega. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**WebhookDelivery**](WebhookDelivery.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Entrega reenviada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rotate_merchant_webhook_secret**
> WebhookEndpointWithSecret rotate_merchant_webhook_secret(webhook_id)

Trocar o segredo de um webhook

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.webhook_endpoint_with_secret import WebhookEndpointWithSecret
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    webhook_id = 'whe_oeQa3G4R1B4IW9KNJAiP1l' # str | ID do webhook.

    try:
        # Trocar o segredo de um webhook
        api_response = api_instance.rotate_merchant_webhook_secret(webhook_id)
        print("The response of WebhooksApi->rotate_merchant_webhook_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->rotate_merchant_webhook_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| ID do webhook. | 

### Return type

[**WebhookEndpointWithSecret**](WebhookEndpointWithSecret.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Segredo trocado |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_merchant_webhook_endpoint**
> Webhook update_merchant_webhook_endpoint(webhook_id, update_webhook_request, idempotency_key=idempotency_key)

Alterar um webhook

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.update_webhook_request import UpdateWebhookRequest
from payzu_gateway.models.webhook import Webhook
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
    api_instance = payzu_gateway.WebhooksApi(api_client)
    webhook_id = 'whe_oeQa3G4R1B4IW9KNJAiP1l' # str | ID do webhook.
    update_webhook_request = {"status":"inactive"} # UpdateWebhookRequest | 
    idempotency_key = '84430925-5c01-4ccc-a134-e844e6c649f9' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar um webhook
        api_response = api_instance.update_merchant_webhook_endpoint(webhook_id, update_webhook_request, idempotency_key=idempotency_key)
        print("The response of WebhooksApi->update_merchant_webhook_endpoint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->update_merchant_webhook_endpoint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| ID do webhook. | 
 **update_webhook_request** | [**UpdateWebhookRequest**](UpdateWebhookRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Webhook**](Webhook.md)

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
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

