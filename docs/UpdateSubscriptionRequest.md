# UpdateSubscriptionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Novo valor de cada ciclo, em centavos. | [optional] 
**card_id** | **str** | ID do cartão salvo do cliente. Use apenas com assinatura ativa no cartão e billing_mode igual a manual. Com native, omita este campo para evitar PZ520. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 

## Example

```python
from payzu_gateway.models.update_subscription_request import UpdateSubscriptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSubscriptionRequest from a JSON string
update_subscription_request_instance = UpdateSubscriptionRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateSubscriptionRequest.to_json())

# convert the object into a dict
update_subscription_request_dict = update_subscription_request_instance.to_dict()
# create an instance of UpdateSubscriptionRequest from a dict
update_subscription_request_from_dict = UpdateSubscriptionRequest.from_dict(update_subscription_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


