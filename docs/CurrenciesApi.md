# payzu_gateway.CurrenciesApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_currency_conversion**](CurrenciesApi.md#get_currency_conversion) | **GET** /v2/currencies/{code}/conversion | Converter um valor
[**get_currency_rate**](CurrenciesApi.md#get_currency_rate) | **GET** /v2/currencies/{code}/rate | Consultar a cotação de uma moeda
[**list_currency_rates**](CurrenciesApi.md#list_currency_rates) | **GET** /v2/currencies/rates | Listar as cotações


# **get_currency_conversion**
> CurrencyConversion get_currency_conversion(code, amount, type=type, direction=direction)

Converter um valor

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.currency_conversion import CurrencyConversion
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
    api_instance = payzu_gateway.CurrenciesApi(api_client)
    code = 'USD' # str | Código ISO 4217 da moeda estrangeira.
    amount = 10000 # int | Envie de 100 a 2.147.483.647 em centésimos da moeda de origem. Para converter 2.500 ienes em reais, informe 250000 e use to_brl.
    type = 'ask' # str | Lado da cotação usado na conversão. (optional)
    direction = 'from_brl' # str | Sentido da conversão. (optional)

    try:
        # Converter um valor
        api_response = api_instance.get_currency_conversion(code, amount, type=type, direction=direction)
        print("The response of CurrenciesApi->get_currency_conversion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CurrenciesApi->get_currency_conversion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| Código ISO 4217 da moeda estrangeira. | 
 **amount** | **int**| Envie de 100 a 2.147.483.647 em centésimos da moeda de origem. Para converter 2.500 ienes em reais, informe 250000 e use to_brl. | 
 **type** | **str**| Lado da cotação usado na conversão. | [optional] 
 **direction** | **str**| Sentido da conversão. | [optional] 

### Return type

[**CurrencyConversion**](CurrencyConversion.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Dados inválidos |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_currency_rate**
> CurrencyRate get_currency_rate(code)

Consultar a cotação de uma moeda

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.currency_rate import CurrencyRate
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
    api_instance = payzu_gateway.CurrenciesApi(api_client)
    code = 'USD' # str | Código ISO 4217 da moeda estrangeira (ex.: USD, EUR, GBP).

    try:
        # Consultar a cotação de uma moeda
        api_response = api_instance.get_currency_rate(code)
        print("The response of CurrenciesApi->get_currency_rate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CurrenciesApi->get_currency_rate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| Código ISO 4217 da moeda estrangeira (ex.: USD, EUR, GBP). | 

### Return type

[**CurrencyRate**](CurrencyRate.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Dados inválidos |  -  |
**401** | Chave ausente, inválida ou expirada |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_currency_rates**
> CurrencyRatesPage list_currency_rates()

Listar as cotações

### Example

* Bearer Authentication (merchantApiKey):
* Bearer (JWT) Authentication (oauthBearer):

```python
import payzu_gateway
from payzu_gateway.models.currency_rates_page import CurrencyRatesPage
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
    api_instance = payzu_gateway.CurrenciesApi(api_client)

    try:
        # Listar as cotações
        api_response = api_instance.list_currency_rates()
        print("The response of CurrenciesApi->list_currency_rates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CurrenciesApi->list_currency_rates: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**CurrencyRatesPage**](CurrencyRatesPage.md)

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

