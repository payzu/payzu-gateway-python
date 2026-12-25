# payzu_gateway.CheckoutApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_checkout_payment_link_invoice**](CheckoutApi.md#create_checkout_payment_link_invoice) | **POST** /v2/checkout/links/{link_id}/invoices | Comprar pelo link
[**create_checkout_subscription**](CheckoutApi.md#create_checkout_subscription) | **POST** /v2/checkout/subscriptions | Criar uma assinatura pela página
[**get_checkout_invoice**](CheckoutApi.md#get_checkout_invoice) | **GET** /v2/checkout/invoices/{invoice_id} | Consultar uma fatura pela página
[**get_checkout_payment**](CheckoutApi.md#get_checkout_payment) | **GET** /v2/checkout/payments/{payment_id} | Consultar status do pagamento no checkout
[**get_checkout_payment_link**](CheckoutApi.md#get_checkout_payment_link) | **GET** /v2/checkout/links/{link_id} | Consultar um link de pagamento pela página
[**get_checkout_plan**](CheckoutApi.md#get_checkout_plan) | **GET** /v2/checkout/plans/{plan_id} | Consultar um plano pela página
[**get_checkout_subscription**](CheckoutApi.md#get_checkout_subscription) | **GET** /v2/checkout/subscriptions/{subscription_id} | Consultar uma assinatura pela página
[**pay_checkout_invoice**](CheckoutApi.md#pay_checkout_invoice) | **POST** /v2/checkout/invoices/{invoice_id}/payments | Pagar uma fatura pela página
[**pay_checkout_payment_link**](CheckoutApi.md#pay_checkout_payment_link) | **POST** /v2/checkout/links/{link_id}/payments | Pagar pelo link no checkout


# **create_checkout_payment_link_invoice**
> CheckoutInvoice create_checkout_payment_link_invoice(link_id)

Comprar pelo link

### Example


```python
import payzu_gateway
from payzu_gateway.models.checkout_invoice import CheckoutInvoice
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)


# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | Identificador do link de pagamento (pl_...).

    try:
        # Comprar pelo link
        api_response = api_instance.create_checkout_payment_link_invoice(link_id)
        print("The response of CheckoutApi->create_checkout_payment_link_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->create_checkout_payment_link_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| Identificador do link de pagamento (pl_...). | 

### Return type

[**CheckoutInvoice**](CheckoutInvoice.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Fatura criada |  -  |
**400** | Requisição inválida |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_checkout_subscription**
> CheckoutSubscription create_checkout_subscription(checkout_create_subscription_request)

Criar uma assinatura pela página

### Example

* Api Key Authentication (checkoutKey):

```python
import payzu_gateway
from payzu_gateway.models.checkout_create_subscription_request import CheckoutCreateSubscriptionRequest
from payzu_gateway.models.checkout_subscription import CheckoutSubscription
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

# Configure API key authorization: checkoutKey
configuration.api_key['checkoutKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['checkoutKey'] = 'Bearer'

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    checkout_create_subscription_request = {"plan_id":"plan_oOsn4Cs4eayZ3LoytwzErn","payment_method":"credit_card","card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I","fraud_analysis":{"finger_print_id":"6f1c2b9e-4a7d-4f3e-9b8c-1d2e3f4a5b6c","ip_address":"177.38.20.15","email":"maria.souza@example.com","host_name":"lojaexemplo.com.br","defined_fields":[{"id":1,"value":"Guest"},{"id":4,"value":"Web"},{"id":9,"value":"SIM"},{"id":83,"value":"Varejo"}]},"customer":{"name":"Maria Souza","email":"maria.souza@example.com","phone":"11987654321","document":"52998224725","birth_date":"1990-05-17","address":{"street":"Rua das Flores","number":"123","complement":"Apto 45","district":"Jardim Paulista","city":"São Paulo","state":"SP","zip_code":"01415000","country":"BR"}}} # CheckoutCreateSubscriptionRequest | 

    try:
        # Criar uma assinatura pela página
        api_response = api_instance.create_checkout_subscription(checkout_create_subscription_request)
        print("The response of CheckoutApi->create_checkout_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->create_checkout_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **checkout_create_subscription_request** | [**CheckoutCreateSubscriptionRequest**](CheckoutCreateSubscriptionRequest.md)|  | 

### Return type

[**CheckoutSubscription**](CheckoutSubscription.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Assinatura criada |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente ou inválida |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**422** | Operação recusada |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |
**502** | Cobrança sem confirmação |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_checkout_invoice**
> CheckoutInvoice get_checkout_invoice(invoice_id)

Consultar uma fatura pela página

### Example


```python
import payzu_gateway
from payzu_gateway.models.checkout_invoice import CheckoutInvoice
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)


# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    invoice_id = 'in_2WcN6xQmLb9TzYv4KdRh8E' # str | ID da fatura.

    try:
        # Consultar uma fatura pela página
        api_response = api_instance.get_checkout_invoice(invoice_id)
        print("The response of CheckoutApi->get_checkout_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->get_checkout_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 

### Return type

[**CheckoutInvoice**](CheckoutInvoice.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_checkout_payment**
> CheckoutPaymentStatus get_checkout_payment(payment_id)

Consultar status do pagamento no checkout

### Example


```python
import payzu_gateway
from payzu_gateway.models.checkout_payment_status import CheckoutPaymentStatus
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)


# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    payment_id = 'pay_8WcN2xQmLb5TzYv9KdRh4G' # str | ID da tentativa de pagamento.

    try:
        # Consultar status do pagamento no checkout
        api_response = api_instance.get_checkout_payment(payment_id)
        print("The response of CheckoutApi->get_checkout_payment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->get_checkout_payment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_id** | **str**| ID da tentativa de pagamento. | 

### Return type

[**CheckoutPaymentStatus**](CheckoutPaymentStatus.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**404** | Não encontrado |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_checkout_payment_link**
> CheckoutPaymentLink get_checkout_payment_link(link_id)

Consultar um link de pagamento pela página

### Example


```python
import payzu_gateway
from payzu_gateway.models.checkout_payment_link import CheckoutPaymentLink
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)


# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | Identificador do link de pagamento (pl_...).

    try:
        # Consultar um link de pagamento pela página
        api_response = api_instance.get_checkout_payment_link(link_id)
        print("The response of CheckoutApi->get_checkout_payment_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->get_checkout_payment_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| Identificador do link de pagamento (pl_...). | 

### Return type

[**CheckoutPaymentLink**](CheckoutPaymentLink.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_checkout_plan**
> CheckoutPlan get_checkout_plan(plan_id, type=type)

Consultar um plano pela página

### Example

* Api Key Authentication (checkoutKey):

```python
import payzu_gateway
from payzu_gateway.models.checkout_plan import CheckoutPlan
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

# Configure API key authorization: checkoutKey
configuration.api_key['checkoutKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['checkoutKey'] = 'Bearer'

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    plan_id = 'plano-mensal' # str | ID ou slug do plano.
    type = 'slug' # str | Sem type, o Gateway trata valores que começam com plan_ como ID e os demais como slug. Para escolher a busca, envie id ou slug. (optional)

    try:
        # Consultar um plano pela página
        api_response = api_instance.get_checkout_plan(plan_id, type=type)
        print("The response of CheckoutApi->get_checkout_plan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->get_checkout_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**| ID ou slug do plano. | 
 **type** | **str**| Sem type, o Gateway trata valores que começam com plan_ como ID e os demais como slug. Para escolher a busca, envie id ou slug. | [optional] 

### Return type

[**CheckoutPlan**](CheckoutPlan.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente ou inválida |  -  |
**404** | Não encontrado |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_checkout_subscription**
> CheckoutSubscriptionStatus get_checkout_subscription(subscription_id)

Consultar uma assinatura pela página

### Example

* Api Key Authentication (checkoutKey):

```python
import payzu_gateway
from payzu_gateway.models.checkout_subscription_status import CheckoutSubscriptionStatus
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

# Configure API key authorization: checkoutKey
configuration.api_key['checkoutKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['checkoutKey'] = 'Bearer'

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    subscription_id = 'sub_EG9uphTcCTMvYBkHPKr4cc' # str | ID da assinatura.

    try:
        # Consultar uma assinatura pela página
        api_response = api_instance.get_checkout_subscription(subscription_id)
        print("The response of CheckoutApi->get_checkout_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->get_checkout_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| ID da assinatura. | 

### Return type

[**CheckoutSubscriptionStatus**](CheckoutSubscriptionStatus.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente ou inválida |  -  |
**404** | Não encontrado |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pay_checkout_invoice**
> CheckoutInvoice pay_checkout_invoice(invoice_id, checkout_pay_invoice_request)

Pagar uma fatura pela página

### Example


```python
import payzu_gateway
from payzu_gateway.models.checkout_invoice import CheckoutInvoice
from payzu_gateway.models.checkout_pay_invoice_request import CheckoutPayInvoiceRequest
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)


# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    invoice_id = 'in_3RtY8mKcVb5NwXz2QdLh7E' # str | ID da fatura.
    checkout_pay_invoice_request = {"method":"credit_card","installments":1,"card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I","fraud_analysis":{"finger_print_id":"6f1c2b9e-4a7d-4f3e-9b8c-1d2e3f4a5b6c","ip_address":"177.38.20.15","email":"maria.souza@example.com","host_name":"lojaexemplo.com.br","defined_fields":[{"id":1,"value":"Guest"},{"id":4,"value":"Web"},{"id":9,"value":"SIM"},{"id":83,"value":"Varejo"}]}} # CheckoutPayInvoiceRequest | 

    try:
        # Pagar uma fatura pela página
        api_response = api_instance.pay_checkout_invoice(invoice_id, checkout_pay_invoice_request)
        print("The response of CheckoutApi->pay_checkout_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->pay_checkout_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invoice_id** | **str**| ID da fatura. | 
 **checkout_pay_invoice_request** | [**CheckoutPayInvoiceRequest**](CheckoutPayInvoiceRequest.md)|  | 

### Return type

[**CheckoutInvoice**](CheckoutInvoice.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Tentativa feita |  -  |
**400** | Requisição inválida |  -  |
**403** | Acesso negado |  -  |
**404** | Não encontrado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |
**502** | Cobrança sem confirmação |  -  |
**503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pay_checkout_payment_link**
> InvoicePaymentResult pay_checkout_payment_link(link_id, checkout_pay_link_request)

Pagar pelo link no checkout

### Example


```python
import payzu_gateway
from payzu_gateway.models.checkout_pay_link_request import CheckoutPayLinkRequest
from payzu_gateway.models.invoice_payment_result import InvoicePaymentResult
from payzu_gateway.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.payzu.io
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_gateway.Configuration(
    host = "https://api.payzu.io"
)


# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.CheckoutApi(api_client)
    link_id = 'pl_gVRWtMpkRuCnRuqzEy28zv' # str | ID do link de pagamento.
    checkout_pay_link_request = {"method":"pix","customer":{"name":"João Lima","email":"joao.lima@example.com","phone":"21998765432","document":"11144477735"},"address":{"street":"Avenida Atlântica","number":"1702","district":"Copacabana","city":"Rio de Janeiro","state":"RJ","zip_code":"22021001","country":"BR"}} # CheckoutPayLinkRequest | 

    try:
        # Pagar pelo link no checkout
        api_response = api_instance.pay_checkout_payment_link(link_id, checkout_pay_link_request)
        print("The response of CheckoutApi->pay_checkout_payment_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CheckoutApi->pay_checkout_payment_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**| ID do link de pagamento. | 
 **checkout_pay_link_request** | [**CheckoutPayLinkRequest**](CheckoutPayLinkRequest.md)|  | 

### Return type

[**InvoicePaymentResult**](InvoicePaymentResult.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Pagamento criado |  -  |
**403** | Acesso negado |  -  |
**409** | Conflito |  -  |
**422** | Operação recusada |  -  |
**429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |
**502** | Cobrança sem confirmação |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

