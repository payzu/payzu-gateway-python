# payzu_gateway.SubscriptionsApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_merchant_subscription**](SubscriptionsApi.md#cancel_merchant_subscription) | **POST** /v2/subscriptions/{subscription_id}/cancellations | Cancelar uma assinatura
[**create_merchant_subscription**](SubscriptionsApi.md#create_merchant_subscription) | **POST** /v2/subscriptions | Criar uma assinatura
[**get_merchant_subscription**](SubscriptionsApi.md#get_merchant_subscription) | **GET** /v2/subscriptions/{subscription_id} | Consultar uma assinatura
[**list_merchant_subscription_invoices**](SubscriptionsApi.md#list_merchant_subscription_invoices) | **GET** /v2/subscriptions/{subscription_id}/invoices | Listar faturas da assinatura
[**list_merchant_subscriptions**](SubscriptionsApi.md#list_merchant_subscriptions) | **GET** /v2/subscriptions | Listar as assinaturas
[**reactivate_merchant_subscription**](SubscriptionsApi.md#reactivate_merchant_subscription) | **POST** /v2/subscriptions/{subscription_id}/reactivations | Reativar uma assinatura
[**search_merchant_subscriptions**](SubscriptionsApi.md#search_merchant_subscriptions) | **POST** /v2/subscriptions/search | Buscar assinaturas
[**update_merchant_subscription**](SubscriptionsApi.md#update_merchant_subscription) | **PATCH** /v2/subscriptions/{subscription_id} | Alterar uma assinatura


# **cancel_merchant_subscription**
> Subscription cancel_merchant_subscription(subscription_id, idempotency_key=idempotency_key, cancel_subscription_request=cancel_subscription_request)

Cancelar uma assinatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.cancel_subscription_request import CancelSubscriptionRequest
from payzu_gateway.models.subscription import Subscription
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    subscription_id = 'sub_EG9uphTcCTMvYBkHPKr4cc' # str | ID da assinatura.
    idempotency_key = 'd77c0809-57e9-473f-9b59-462e74d192fa' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    cancel_subscription_request = {"reason":"customer_request","note":"Cliente pediu pelo atendimento"} # CancelSubscriptionRequest | Para cancelar a assinatura sem informar motivo ou observação, envie a requisição sem corpo. (optional)

    try:
        # Cancelar uma assinatura
        api_response = api_instance.cancel_merchant_subscription(subscription_id, idempotency_key=idempotency_key, cancel_subscription_request=cancel_subscription_request)
        print("The response of SubscriptionsApi->cancel_merchant_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->cancel_merchant_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| ID da assinatura. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 
 **cancel_subscription_request** | [**CancelSubscriptionRequest**](CancelSubscriptionRequest.md)| Para cancelar a assinatura sem informar motivo ou observação, envie a requisição sem corpo. | [optional] 

### Return type

[**Subscription**](Subscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Assinatura cancelada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_merchant_subscription**
> CreatedSubscription create_merchant_subscription(idempotency_key, create_subscription_request)

Criar uma assinatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.create_subscription_request import CreateSubscriptionRequest
from payzu_gateway.models.created_subscription import CreatedSubscription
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    idempotency_key = 'a63db62f-3bcf-43a0-b698-3af2059bdf74' # str | Repita esta chave e o mesmo corpo se perder a resposta.
    create_subscription_request = {"plan_id":"plan_oOsn4Cs4eayZ3LoytwzErn","customer_id":"cus_bdQT0ls1QMIXVuhngvhbwC","payment_method":"credit_card","card_id":"card_GL2pIWf5pznF4qwg2KKd5v","charge_now":true} # CreateSubscriptionRequest | 

    try:
        # Criar uma assinatura
        api_response = api_instance.create_merchant_subscription(idempotency_key, create_subscription_request)
        print("The response of SubscriptionsApi->create_merchant_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->create_merchant_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**| Repita esta chave e o mesmo corpo se perder a resposta. | 
 **create_subscription_request** | [**CreateSubscriptionRequest**](CreateSubscriptionRequest.md)|  | 

### Return type

[**CreatedSubscription**](CreatedSubscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Assinatura criada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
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

# **get_merchant_subscription**
> Subscription get_merchant_subscription(subscription_id)

Consultar uma assinatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.subscription import Subscription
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    subscription_id = 'sub_EG9uphTcCTMvYBkHPKr4cc' # str | ID da assinatura.

    try:
        # Consultar uma assinatura
        api_response = api_instance.get_merchant_subscription(subscription_id)
        print("The response of SubscriptionsApi->get_merchant_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->get_merchant_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| ID da assinatura. | 

### Return type

[**Subscription**](Subscription.md)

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

# **list_merchant_subscription_invoices**
> InvoicePage list_merchant_subscription_invoices(subscription_id, cursor=cursor, limit=limit)

Listar faturas da assinatura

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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    subscription_id = 'sub_EG9uphTcCTMvYBkHPKr4cc' # str | ID da assinatura.
    cursor = 'cursor_example' # str | Cursor retornado em next_cursor na página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)

    try:
        # Listar faturas da assinatura
        api_response = api_instance.list_merchant_subscription_invoices(subscription_id, cursor=cursor, limit=limit)
        print("The response of SubscriptionsApi->list_merchant_subscription_invoices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->list_merchant_subscription_invoices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| ID da assinatura. | 
 **cursor** | **str**| Cursor retornado em next_cursor na página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 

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

# **list_merchant_subscriptions**
> SubscriptionPage list_merchant_subscriptions(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, customer_id=customer_id, plan_id=plan_id, search=search, next_from=next_from, next_to=next_to)

Listar as assinaturas

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.subscription_page import SubscriptionPage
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'active' # str | Filtra pelo status da assinatura. (optional)
    customer_id = 'customer_id_example' # str | Filtra pelo ID do cliente. (optional)
    plan_id = 'plan_oOsn4Cs4eayZ3LoytwzErn' # str | Assinaturas deste plano; as avulsas ficam de fora. (optional)
    search = 'search_example' # str | Busca no código, no nome e no ID da assinatura. (optional)
    next_from = '2027-01-01' # date | Próximo ciclo a partir deste dia, no horário de Brasília. (optional)
    next_to = '2027-01-31' # date | Próximo ciclo até este dia, no horário de Brasília. (optional)

    try:
        # Listar as assinaturas
        api_response = api_instance.list_merchant_subscriptions(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, customer_id=customer_id, plan_id=plan_id, search=search, next_from=next_from, next_to=next_to)
        print("The response of SubscriptionsApi->list_merchant_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->list_merchant_subscriptions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Filtra pelo status da assinatura. | [optional] 
 **customer_id** | **str**| Filtra pelo ID do cliente. | [optional] 
 **plan_id** | **str**| Assinaturas deste plano; as avulsas ficam de fora. | [optional] 
 **search** | **str**| Busca no código, no nome e no ID da assinatura. | [optional] 
 **next_from** | **date**| Próximo ciclo a partir deste dia, no horário de Brasília. | [optional] 
 **next_to** | **date**| Próximo ciclo até este dia, no horário de Brasília. | [optional] 

### Return type

[**SubscriptionPage**](SubscriptionPage.md)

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

# **reactivate_merchant_subscription**
> Subscription reactivate_merchant_subscription(subscription_id, idempotency_key=idempotency_key)

Reativar uma assinatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.subscription import Subscription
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    subscription_id = 'sub_EG9uphTcCTMvYBkHPKr4cc' # str | ID da assinatura.
    idempotency_key = '48824f82-cd2d-4ef7-abda-b5c46ef8455e' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Reativar uma assinatura
        api_response = api_instance.reactivate_merchant_subscription(subscription_id, idempotency_key=idempotency_key)
        print("The response of SubscriptionsApi->reactivate_merchant_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->reactivate_merchant_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| ID da assinatura. | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Subscription**](Subscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Assinatura reativada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_merchant_subscriptions**
> SubscriptionPage search_merchant_subscriptions(search_subscriptions_request)

Buscar assinaturas

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.search_subscriptions_request import SearchSubscriptionsRequest
from payzu_gateway.models.subscription_page import SubscriptionPage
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    search_subscriptions_request = {"customer_id":"cus_bdQT0ls1QMIXVuhngvhbwC","status":"active","limit":20} # SearchSubscriptionsRequest | 

    try:
        # Buscar assinaturas
        api_response = api_instance.search_merchant_subscriptions(search_subscriptions_request)
        print("The response of SubscriptionsApi->search_merchant_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->search_merchant_subscriptions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_subscriptions_request** | [**SearchSubscriptionsRequest**](SearchSubscriptionsRequest.md)|  | 

### Return type

[**SubscriptionPage**](SubscriptionPage.md)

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

# **update_merchant_subscription**
> Subscription update_merchant_subscription(subscription_id, update_subscription_request, idempotency_key=idempotency_key)

Alterar uma assinatura

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.subscription import Subscription
from payzu_gateway.models.update_subscription_request import UpdateSubscriptionRequest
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
    api_instance = payzu_gateway.SubscriptionsApi(api_client)
    subscription_id = 'sub_EG9uphTcCTMvYBkHPKr4cc' # str | ID da assinatura.
    update_subscription_request = {"metadata":{"origem":"site"}} # UpdateSubscriptionRequest | 
    idempotency_key = '595b74f7-cdf6-4a14-8b91-fb529e5458f1' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar uma assinatura
        api_response = api_instance.update_merchant_subscription(subscription_id, update_subscription_request, idempotency_key=idempotency_key)
        print("The response of SubscriptionsApi->update_merchant_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->update_merchant_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| ID da assinatura. | 
 **update_subscription_request** | [**UpdateSubscriptionRequest**](UpdateSubscriptionRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Subscription**](Subscription.md)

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
**422** | Operação recusada |  -  |
**500** | Erro interno |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

