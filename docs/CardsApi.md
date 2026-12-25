# payzu_gateway.CardsApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_card_token**](CardsApi.md#create_card_token) | **POST** /v2/cards/tokens | Gerar um token de cartão


# **create_card_token**
> CardToken create_card_token(create_card_token_request)

Gerar um token de cartão

### Example

* Api Key Authentication (checkoutKey):

```python
import payzu_gateway
from payzu_gateway.models.card_token import CardToken
from payzu_gateway.models.create_card_token_request import CreateCardTokenRequest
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
    api_instance = payzu_gateway.CardsApi(api_client)
    create_card_token_request = {"number":"4111111111111111","holder_name":"MARIA SOUZA","expiration_month":12,"expiration_year":2030,"cvv":"123","holder_document":"52998224725"} # CreateCardTokenRequest | 

    try:
        # Gerar um token de cartão
        api_response = api_instance.create_card_token(create_card_token_request)
        print("The response of CardsApi->create_card_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CardsApi->create_card_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_card_token_request** | [**CreateCardTokenRequest**](CreateCardTokenRequest.md)|  | 

### Return type

[**CardToken**](CardToken.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Token gerado |  -  |
**400** | Requisição inválida |  -  |
**401** | Chave ausente ou inválida |  -  |
**429** | Limite de 10 chamadas por minuto por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

