# payzu_gateway.PaymentsApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_merchant_payment**](PaymentsApi.md#get_merchant_payment) | **GET** /v2/payments/{payment_id} | Consultar um pagamento
[**list_merchant_payments**](PaymentsApi.md#list_merchant_payments) | **GET** /v2/payments | Listar pagamentos


# **get_merchant_payment**
> Payment get_merchant_payment(payment_id)

Consultar um pagamento

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment import Payment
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
    api_instance = payzu_gateway.PaymentsApi(api_client)
    payment_id = 'pay_Nfa3VKU4p0ojE3jMQeunRD' # str | ID da tentativa de pagamento.

    try:
        # Consultar um pagamento
        api_response = api_instance.get_merchant_payment(payment_id)
        print("The response of PaymentsApi->get_merchant_payment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentsApi->get_merchant_payment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_id** | **str**| ID da tentativa de pagamento. | 

### Return type

[**Payment**](Payment.md)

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

# **list_merchant_payments**
> PaymentPage list_merchant_payments(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, method=method, invoice_id=invoice_id, customer_id=customer_id)

Listar pagamentos

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.payment_page import PaymentPage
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
    api_instance = payzu_gateway.PaymentsApi(api_client)
    cursor = 'cursor_example' # str | Cursor retornado em next_cursor na página anterior. (optional)
    limit = 20 # int | Quantidade máxima de itens por página. (optional)
    created_from = '2013-10-20' # date | Criados a partir deste dia, no horário de Brasília. (optional)
    created_to = '2013-10-20' # date | Criados até este dia, no horário de Brasília. (optional)
    status = 'status_example' # str | Status da tentativa de pagamento. (optional)
    method = 'method_example' # str | Meio de pagamento. (optional)
    invoice_id = 'in_3RtY8mKcVb5NwXz2QdLh7E' # str | Filtra pela fatura. (optional)
    customer_id = 'customer_id_example' # str | Filtra pelo ID do cliente. (optional)

    try:
        # Listar pagamentos
        api_response = api_instance.list_merchant_payments(cursor=cursor, limit=limit, created_from=created_from, created_to=created_to, status=status, method=method, invoice_id=invoice_id, customer_id=customer_id)
        print("The response of PaymentsApi->list_merchant_payments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentsApi->list_merchant_payments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| Cursor retornado em next_cursor na página anterior. | [optional] 
 **limit** | **int**| Quantidade máxima de itens por página. | [optional] 
 **created_from** | **date**| Criados a partir deste dia, no horário de Brasília. | [optional] 
 **created_to** | **date**| Criados até este dia, no horário de Brasília. | [optional] 
 **status** | **str**| Status da tentativa de pagamento. | [optional] 
 **method** | **str**| Meio de pagamento. | [optional] 
 **invoice_id** | **str**| Filtra pela fatura. | [optional] 
 **customer_id** | **str**| Filtra pelo ID do cliente. | [optional] 

### Return type

[**PaymentPage**](PaymentPage.md)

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

