# payzu_gateway.PlansApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_merchant_plan**](PlansApi.md#create_merchant_plan) | **POST** /v2/plans | Criar um plano
[**delete_merchant_plan**](PlansApi.md#delete_merchant_plan) | **DELETE** /v2/plans/{plan_id} | Excluir um plano
[**get_merchant_plan**](PlansApi.md#get_merchant_plan) | **GET** /v2/plans/{plan_id} | Consultar um plano
[**list_merchant_plan_events**](PlansApi.md#list_merchant_plan_events) | **GET** /v2/plans/{plan_id}/events | Listar histórico do plano
[**list_merchant_plans**](PlansApi.md#list_merchant_plans) | **GET** /v2/plans | Listar os planos
[**update_merchant_plan**](PlansApi.md#update_merchant_plan) | **PATCH** /v2/plans/{plan_id} | Alterar um plano


# **create_merchant_plan**
> Plan create_merchant_plan(create_plan_request, idempotency_key=idempotency_key)

Criar um plano

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.create_plan_request import CreatePlanRequest
from payzu_gateway.models.plan import Plan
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
    api_instance = payzu_gateway.PlansApi(api_client)
    create_plan_request = {"name":"Plano Mensal","description":"Acesso completo, cobrado todo mês","amount":15990,"recurrence":"monthly","payment_methods":["credit_card","pix"],"soft_descriptor":"LOJAEXEMPLO","settings":{"slug":"plano-mensal","redirect_url":"https://loja.example.com/bem-vindo"},"discount":{"type":"percentage","value":10,"cycles":3,"internal_description":"Campanha de lançamento","public_description":"10% nos 3 primeiros meses"},"metadata":{"linha":"assinaturas"}} # CreatePlanRequest | 
    idempotency_key = 'fe774557-5c5b-48cf-a309-b8a09d620440' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Criar um plano
        api_response = api_instance.create_merchant_plan(create_plan_request, idempotency_key=idempotency_key)
        print("The response of PlansApi->create_merchant_plan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlansApi->create_merchant_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_plan_request** | [**CreatePlanRequest**](CreatePlanRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Plan**](Plan.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Plano criado |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_merchant_plan**
> delete_merchant_plan(plan_id, idempotency_key=idempotency_key)

Excluir um plano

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
    api_instance = payzu_gateway.PlansApi(api_client)
    plan_id = 'plan_oOsn4Cs4eayZ3LoytwzErn' # str | ID do plano.
    idempotency_key = 'cefaa234-e2c9-46aa-94c3-a3e487be88a8' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Excluir um plano
        api_instance.delete_merchant_plan(plan_id, idempotency_key=idempotency_key)
    except Exception as e:
        print("Exception when calling PlansApi->delete_merchant_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**| ID do plano. | 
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
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_merchant_plan**
> Plan get_merchant_plan(plan_id)

Consultar um plano

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.plan import Plan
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
    api_instance = payzu_gateway.PlansApi(api_client)
    plan_id = 'plan_oOsn4Cs4eayZ3LoytwzErn' # str | ID do plano.

    try:
        # Consultar um plano
        api_response = api_instance.get_merchant_plan(plan_id)
        print("The response of PlansApi->get_merchant_plan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlansApi->get_merchant_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**| ID do plano. | 

### Return type

[**Plan**](Plan.md)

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

# **list_merchant_plan_events**
> PlanEventPage list_merchant_plan_events(plan_id, cursor=cursor, limit=limit)

Listar histórico do plano

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.plan_event_page import PlanEventPage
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
    api_instance = payzu_gateway.PlansApi(api_client)
    plan_id = 'plan_oOsn4Cs4eayZ3LoytwzErn' # str | ID do plano.
    cursor = 'cursor_example' # str | Cursor retornado em next_cursor na página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)

    try:
        # Listar histórico do plano
        api_response = api_instance.list_merchant_plan_events(plan_id, cursor=cursor, limit=limit)
        print("The response of PlansApi->list_merchant_plan_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlansApi->list_merchant_plan_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**| ID do plano. | 
 **cursor** | **str**| Cursor retornado em next_cursor na página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 

### Return type

[**PlanEventPage**](PlanEventPage.md)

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

# **list_merchant_plans**
> PlanPage list_merchant_plans(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, recurrence=recurrence, search=search)

Listar os planos

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.plan_page import PlanPage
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
    api_instance = payzu_gateway.PlansApi(api_client)
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'active' # str | Filtra pelo status do plano. (optional)
    recurrence = 'monthly' # str | Filtra pela periodicidade. (optional)
    search = 'search_example' # str | Busca no nome do plano. (optional)

    try:
        # Listar os planos
        api_response = api_instance.list_merchant_plans(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, recurrence=recurrence, search=search)
        print("The response of PlansApi->list_merchant_plans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlansApi->list_merchant_plans: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status do plano. | [optional] 
 **recurrence** | **str**| Filtra pela periodicidade. | [optional] 
 **search** | **str**| Busca no nome do plano. | [optional] 

### Return type

[**PlanPage**](PlanPage.md)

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

# **update_merchant_plan**
> Plan update_merchant_plan(plan_id, update_plan_request, idempotency_key=idempotency_key)

Alterar um plano

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.plan import Plan
from payzu_gateway.models.update_plan_request import UpdatePlanRequest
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
    api_instance = payzu_gateway.PlansApi(api_client)
    plan_id = 'plan_oOsn4Cs4eayZ3LoytwzErn' # str | ID do plano.
    update_plan_request = {"amount":16990,"discount":{"status":"inactive"}} # UpdatePlanRequest | 
    idempotency_key = 'bc28e5fa-f8e7-4920-a917-16e1fe3e8600' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar um plano
        api_response = api_instance.update_merchant_plan(plan_id, update_plan_request, idempotency_key=idempotency_key)
        print("The response of PlansApi->update_merchant_plan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlansApi->update_merchant_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**| ID do plano. | 
 **update_plan_request** | [**UpdatePlanRequest**](UpdatePlanRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Plan**](Plan.md)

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
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

