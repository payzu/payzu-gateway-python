# payzu_gateway.OauthApi

All URIs are relative to *https://api.payzu.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**issue_o_auth_token**](OauthApi.md#issue_o_auth_token) | **POST** /v2/oauth/token | Gerar um token OAuth 2.0


# **issue_o_auth_token**
> OAuthTokenResponse issue_o_auth_token(o_auth_token_request)

Gerar um token OAuth 2.0

### Example

* Basic Authentication (basicAuth):

```python
import payzu_gateway
from payzu_gateway.models.o_auth_token_request import OAuthTokenRequest
from payzu_gateway.models.o_auth_token_response import OAuthTokenResponse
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

# Configure HTTP basic authorization: basicAuth
configuration = payzu_gateway.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with payzu_gateway.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_gateway.OauthApi(api_client)
    o_auth_token_request = {"grant_type":"client_credentials"} # OAuthTokenRequest | 

    try:
        # Gerar um token OAuth 2.0
        api_response = api_instance.issue_o_auth_token(o_auth_token_request)
        print("The response of OauthApi->issue_o_auth_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OauthApi->issue_o_auth_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **o_auth_token_request** | [**OAuthTokenRequest**](OAuthTokenRequest.md)|  | 

### Return type

[**OAuthTokenResponse**](OAuthTokenResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sucesso |  -  |
**400** | Dados inválidos |  -  |
**401** | Não autorizado |  -  |
**403** | Acesso negado |  -  |
**500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

