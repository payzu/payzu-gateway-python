# payzu_gateway.CustomersApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_merchant_customer**](CustomersApi.md#create_merchant_customer) | **POST** /v2/customers | Criar um cliente
[**create_merchant_customer_address**](CustomersApi.md#create_merchant_customer_address) | **POST** /v2/customers/{customer_id}/addresses | Cadastrar endereço do cliente
[**create_merchant_customer_card**](CustomersApi.md#create_merchant_customer_card) | **POST** /v2/customers/{customer_id}/cards | Salvar um cartão
[**create_merchant_customer_card_authentication**](CustomersApi.md#create_merchant_customer_card_authentication) | **POST** /v2/customers/{customer_id}/cards/{card_id}/authentications | Iniciar o 3DS com um cartão salvo
[**delete_merchant_customer**](CustomersApi.md#delete_merchant_customer) | **DELETE** /v2/customers/{customer_id} | Excluir um cliente
[**delete_merchant_customer_address**](CustomersApi.md#delete_merchant_customer_address) | **DELETE** /v2/customers/{customer_id}/addresses/{address_id} | Excluir endereço do cliente
[**delete_merchant_customer_card**](CustomersApi.md#delete_merchant_customer_card) | **DELETE** /v2/customers/{customer_id}/cards/{card_id} | Excluir um cartão salvo
[**get_merchant_customer**](CustomersApi.md#get_merchant_customer) | **GET** /v2/customers/{customer_id} | Consultar um cliente
[**get_merchant_customer_address**](CustomersApi.md#get_merchant_customer_address) | **GET** /v2/customers/{customer_id}/addresses/{address_id} | Consultar endereço do cliente
[**get_merchant_customer_card**](CustomersApi.md#get_merchant_customer_card) | **GET** /v2/customers/{customer_id}/cards/{card_id} | Consultar um cartão salvo
[**list_merchant_customer_addresses**](CustomersApi.md#list_merchant_customer_addresses) | **GET** /v2/customers/{customer_id}/addresses | Listar endereços do cliente
[**list_merchant_customer_cards**](CustomersApi.md#list_merchant_customer_cards) | **GET** /v2/customers/{customer_id}/cards | Listar os cartões salvos de um cliente
[**list_merchant_customers**](CustomersApi.md#list_merchant_customers) | **GET** /v2/customers | Listar os clientes
[**search_merchant_customers**](CustomersApi.md#search_merchant_customers) | **POST** /v2/customers/search | Buscar clientes
[**update_merchant_customer**](CustomersApi.md#update_merchant_customer) | **PATCH** /v2/customers/{customer_id} | Alterar um cliente
[**update_merchant_customer_address**](CustomersApi.md#update_merchant_customer_address) | **PATCH** /v2/customers/{customer_id}/addresses/{address_id} | Alterar endereço do cliente
[**update_merchant_customer_card**](CustomersApi.md#update_merchant_customer_card) | **PATCH** /v2/customers/{customer_id}/cards/{card_id} | Alterar um cartão salvo


# **create_merchant_customer**
> Customer create_merchant_customer(create_customer_request, idempotency_key=idempotency_key)

Criar um cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.create_customer_request import CreateCustomerRequest
from payzu_gateway.models.customer import Customer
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    create_customer_request = {"name":"Maria Souza","email":"maria.souza@example.com","phone":"11987654321","document":"52998224725","birth_date":"1990-05-17","address":{"street":"Rua das Flores","number":"123","complement":"Apto 45","district":"Jardim Paulista","city":"São Paulo","state":"SP","zip_code":"01415000","country":"BR"},"metadata":{"crm_id":"88213"}} # CreateCustomerRequest | 
    idempotency_key = '9ae8a736-66f4-439b-b9ab-fd8ea65fda89' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Criar um cliente
        api_response = api_instance.create_merchant_customer(create_customer_request, idempotency_key=idempotency_key)
        print("The response of CustomersApi->create_merchant_customer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->create_merchant_customer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_customer_request** | [**CreateCustomerRequest**](CreateCustomerRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Customer**](Customer.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Cliente criado |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**409** | Conflito |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_merchant_customer_address**
> CustomerAddress create_merchant_customer_address(customer_id, customer_address_request, idempotency_key=idempotency_key)

Cadastrar endereço do cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer_address import CustomerAddress
from payzu_gateway.models.customer_address_request import CustomerAddressRequest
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    customer_address_request = {"street":"Rua das Flores","number":"123","complement":"Apto 45","district":"Jardim Paulista","city":"São Paulo","state":"SP","zip_code":"01415000","country":"BR","is_primary":true} # CustomerAddressRequest | 
    idempotency_key = '51527bab-d897-4720-aa2c-2d3b060be9a9' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Cadastrar endereço do cliente
        api_response = api_instance.create_merchant_customer_address(customer_id, customer_address_request, idempotency_key=idempotency_key)
        print("The response of CustomersApi->create_merchant_customer_address:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->create_merchant_customer_address: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **customer_address_request** | [**CustomerAddressRequest**](CustomerAddressRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**CustomerAddress**](CustomerAddress.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Endereço criado |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_merchant_customer_card**
> SavedCard create_merchant_customer_card(customer_id, save_customer_card_request)

Salvar um cartão

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.save_customer_card_request import SaveCustomerCardRequest
from payzu_gateway.models.saved_card import SavedCard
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    save_customer_card_request = {"card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I"} # SaveCustomerCardRequest | 

    try:
        # Salvar um cartão
        api_response = api_instance.create_merchant_customer_card(customer_id, save_customer_card_request)
        print("The response of CustomersApi->create_merchant_customer_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->create_merchant_customer_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **save_customer_card_request** | [**SaveCustomerCardRequest**](SaveCustomerCardRequest.md)|  | 

### Return type

[**SavedCard**](SavedCard.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Cartão salvo |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**500** | Erro interno |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_merchant_customer_card_authentication**
> CardAuthentication create_merchant_customer_card_authentication(customer_id, card_id, card_authentication_request)

Iniciar o 3DS com um cartão salvo

Crie uma sessão de uso único antes de autenticar uma compra avulsa em reais. Requer 3DS ativo e SDK compatível com savedAuthenticationId.

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.card_authentication import CardAuthentication
from payzu_gateway.models.card_authentication_request import CardAuthenticationRequest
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    card_id = 'card_GL2pIWf5pznF4qwg2KKd5v' # str | ID do cartão salvo.
    card_authentication_request = {"amount":10000,"external_reference":"pedido-1234"} # CardAuthenticationRequest | 

    try:
        # Iniciar o 3DS com um cartão salvo
        api_response = api_instance.create_merchant_customer_card_authentication(customer_id, card_id, card_authentication_request)
        print("The response of CustomersApi->create_merchant_customer_card_authentication:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->create_merchant_customer_card_authentication: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **card_id** | **str**| ID do cartão salvo. | 
 **card_authentication_request** | [**CardAuthenticationRequest**](CardAuthenticationRequest.md)|  | 

### Return type

[**CardAuthentication**](CardAuthentication.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Sessão criada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**422** | Autenticação indisponível |  -  |
**429** | Limite de 30 chamadas por minuto |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_merchant_customer**
> delete_merchant_customer(customer_id, idempotency_key=idempotency_key)

Excluir um cliente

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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    idempotency_key = 'db2bcacd-dfee-4779-b5e9-c81db41edd14' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Excluir um cliente
        api_instance.delete_merchant_customer(customer_id, idempotency_key=idempotency_key)
    except Exception as e:
        print("Exception when calling CustomersApi->delete_merchant_customer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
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

# **delete_merchant_customer_address**
> delete_merchant_customer_address(customer_id, address_id, idempotency_key=idempotency_key)

Excluir endereço do cliente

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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    address_id = 'addr_9QmT4xWcLb7NzYv2KdRh6P' # str | ID do endereço.
    idempotency_key = '6fce3597-6e20-4730-bbc4-d6b36a7dd288' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Excluir endereço do cliente
        api_instance.delete_merchant_customer_address(customer_id, address_id, idempotency_key=idempotency_key)
    except Exception as e:
        print("Exception when calling CustomersApi->delete_merchant_customer_address: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **address_id** | **str**| ID do endereço. | 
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
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_merchant_customer_card**
> delete_merchant_customer_card(customer_id, card_id, idempotency_key=idempotency_key)

Excluir um cartão salvo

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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    card_id = 'card_GL2pIWf5pznF4qwg2KKd5v' # str | ID do cartão salvo.
    idempotency_key = 'acbf3a3a-e25e-4002-9fec-9dbbf4ef4458' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Excluir um cartão salvo
        api_instance.delete_merchant_customer_card(customer_id, card_id, idempotency_key=idempotency_key)
    except Exception as e:
        print("Exception when calling CustomersApi->delete_merchant_customer_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **card_id** | **str**| ID do cartão salvo. | 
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

# **get_merchant_customer**
> Customer get_merchant_customer(customer_id)

Consultar um cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer import Customer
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.

    try:
        # Consultar um cliente
        api_response = api_instance.get_merchant_customer(customer_id)
        print("The response of CustomersApi->get_merchant_customer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_merchant_customer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 

### Return type

[**Customer**](Customer.md)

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

# **get_merchant_customer_address**
> CustomerAddress get_merchant_customer_address(customer_id, address_id)

Consultar endereço do cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer_address import CustomerAddress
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    address_id = 'addr_9QmT4xWcLb7NzYv2KdRh6P' # str | ID do endereço.

    try:
        # Consultar endereço do cliente
        api_response = api_instance.get_merchant_customer_address(customer_id, address_id)
        print("The response of CustomersApi->get_merchant_customer_address:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_merchant_customer_address: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **address_id** | **str**| ID do endereço. | 

### Return type

[**CustomerAddress**](CustomerAddress.md)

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

# **get_merchant_customer_card**
> SavedCard get_merchant_customer_card(customer_id, card_id)

Consultar um cartão salvo

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.saved_card import SavedCard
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    card_id = 'card_GL2pIWf5pznF4qwg2KKd5v' # str | ID do cartão salvo.

    try:
        # Consultar um cartão salvo
        api_response = api_instance.get_merchant_customer_card(customer_id, card_id)
        print("The response of CustomersApi->get_merchant_customer_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_merchant_customer_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **card_id** | **str**| ID do cartão salvo. | 

### Return type

[**SavedCard**](SavedCard.md)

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

# **list_merchant_customer_addresses**
> CustomerAddressList list_merchant_customer_addresses(customer_id)

Listar endereços do cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer_address_list import CustomerAddressList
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.

    try:
        # Listar endereços do cliente
        api_response = api_instance.list_merchant_customer_addresses(customer_id)
        print("The response of CustomersApi->list_merchant_customer_addresses:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->list_merchant_customer_addresses: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 

### Return type

[**CustomerAddressList**](CustomerAddressList.md)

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

# **list_merchant_customer_cards**
> SavedCardList list_merchant_customer_cards(customer_id, cursor=cursor, limit=limit, created_from=created_from, created_to=created_to)

Listar os cartões salvos de um cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.saved_card_list import SavedCardList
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)

    try:
        # Listar os cartões salvos de um cliente
        api_response = api_instance.list_merchant_customer_cards(customer_id, cursor=cursor, limit=limit, created_from=created_from, created_to=created_to)
        print("The response of CustomersApi->list_merchant_customer_cards:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->list_merchant_customer_cards: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 

### Return type

[**SavedCardList**](SavedCardList.md)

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

# **list_merchant_customers**
> CustomerPage list_merchant_customers(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, search=search, subscription_status=subscription_status, plan_id=plan_id)

Listar os clientes

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer_page import CustomerPage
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    cursor = 'cursor_example' # str | Copie o valor de next_cursor da página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    search = 'search_example' # str | Busca no nome, no e-mail, no documento ou no celular do cliente. (optional)
    subscription_status = 'active' # str | Clientes com assinatura neste status. (optional)
    plan_id = 'plan_oOsn4Cs4eayZ3LoytwzErn' # str | Clientes com assinatura deste plano. (optional)

    try:
        # Listar os clientes
        api_response = api_instance.list_merchant_customers(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, search=search, subscription_status=subscription_status, plan_id=plan_id)
        print("The response of CustomersApi->list_merchant_customers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->list_merchant_customers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Copie o valor de next_cursor da página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **search** | **str**| Busca no nome, no e-mail, no documento ou no celular do cliente. | [optional] 
 **subscription_status** | **str**| Clientes com assinatura neste status. | [optional] 
 **plan_id** | **str**| Clientes com assinatura deste plano. | [optional] 

### Return type

[**CustomerPage**](CustomerPage.md)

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

# **search_merchant_customers**
> CustomerPage search_merchant_customers(search_customers_request)

Buscar clientes

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer_page import CustomerPage
from payzu_gateway.models.search_customers_request import SearchCustomersRequest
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    search_customers_request = {"document":"52998224725","limit":20} # SearchCustomersRequest | 

    try:
        # Buscar clientes
        api_response = api_instance.search_merchant_customers(search_customers_request)
        print("The response of CustomersApi->search_merchant_customers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->search_merchant_customers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_customers_request** | [**SearchCustomersRequest**](SearchCustomersRequest.md)|  | 

### Return type

[**CustomerPage**](CustomerPage.md)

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

# **update_merchant_customer**
> Customer update_merchant_customer(customer_id, update_customer_request, idempotency_key=idempotency_key)

Alterar um cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer import Customer
from payzu_gateway.models.update_customer_request import UpdateCustomerRequest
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    update_customer_request = {"notifications_disabled":true} # UpdateCustomerRequest | 
    idempotency_key = '0884b244-059b-40a7-9ab4-111917c90202' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar um cliente
        api_response = api_instance.update_merchant_customer(customer_id, update_customer_request, idempotency_key=idempotency_key)
        print("The response of CustomersApi->update_merchant_customer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->update_merchant_customer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **update_customer_request** | [**UpdateCustomerRequest**](UpdateCustomerRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**Customer**](Customer.md)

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

# **update_merchant_customer_address**
> CustomerAddress update_merchant_customer_address(customer_id, address_id, update_customer_address_request, idempotency_key=idempotency_key)

Alterar endereço do cliente

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.customer_address import CustomerAddress
from payzu_gateway.models.update_customer_address_request import UpdateCustomerAddressRequest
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    address_id = 'addr_9QmT4xWcLb7NzYv2KdRh6P' # str | ID do endereço.
    update_customer_address_request = {"complement":"Apto 46"} # UpdateCustomerAddressRequest | 
    idempotency_key = 'e4b234d7-1a7c-4c98-b149-01bfcf24624f' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar endereço do cliente
        api_response = api_instance.update_merchant_customer_address(customer_id, address_id, update_customer_address_request, idempotency_key=idempotency_key)
        print("The response of CustomersApi->update_merchant_customer_address:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->update_merchant_customer_address: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **address_id** | **str**| ID do endereço. | 
 **update_customer_address_request** | [**UpdateCustomerAddressRequest**](UpdateCustomerAddressRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**CustomerAddress**](CustomerAddress.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_merchant_customer_card**
> SavedCard update_merchant_customer_card(customer_id, card_id, update_customer_card_request, idempotency_key=idempotency_key)

Alterar um cartão salvo

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.saved_card import SavedCard
from payzu_gateway.models.update_customer_card_request import UpdateCustomerCardRequest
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
    api_instance = payzu_gateway.CustomersApi(api_client)
    customer_id = 'cus_bdQT0ls1QMIXVuhngvhbwC' # str | ID do cliente.
    card_id = 'card_GL2pIWf5pznF4qwg2KKd5v' # str | ID do cartão salvo.
    update_customer_card_request = {"expiration_month":12,"expiration_year":2031} # UpdateCustomerCardRequest | 
    idempotency_key = '91649731-09aa-49a7-92e9-ded53f812c35' # str | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)

    try:
        # Alterar um cartão salvo
        api_response = api_instance.update_merchant_customer_card(customer_id, card_id, update_customer_card_request, idempotency_key=idempotency_key)
        print("The response of CustomersApi->update_merchant_customer_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->update_merchant_customer_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| ID do cliente. | 
 **card_id** | **str**| ID do cartão salvo. | 
 **update_customer_card_request** | [**UpdateCustomerCardRequest**](UpdateCustomerCardRequest.md)|  | 
 **idempotency_key** | **str**| Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [optional] 

### Return type

[**SavedCard**](SavedCard.md)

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
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

