# UpdateSettingsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invoice_days_before** | **int** | Dias de antecedência com que a fatura do próximo ciclo é gerada. | [optional] 
**grace_days** | **int** | Carência, em dias; exige a Recorrência ligada. | [optional] 
**refund_cancels_subscription** | **bool** | Indica se o estorno de uma fatura de assinatura cancela a assinatura quando o pedido não diz. | [optional] 
**display_name** | **str** | Nome de exibição da conta. | [optional] 
**checkout** | [**UpdateSettingsRequestCheckout**](UpdateSettingsRequestCheckout.md) | Marca da conta na página de pagamento e nos e-mails; no PATCH só os campos enviados mudam. | [optional] 
**notifications** | **Dict[str, object]** | Os oito momentos dos avisos ao pagador; no PATCH, envie só o que muda. | [optional] 

## Example

```python
from payzu_gateway.models.update_settings_request import UpdateSettingsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSettingsRequest from a JSON string
update_settings_request_instance = UpdateSettingsRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateSettingsRequest.to_json())

# convert the object into a dict
update_settings_request_dict = update_settings_request_instance.to_dict()
# create an instance of UpdateSettingsRequest from a dict
update_settings_request_from_dict = UpdateSettingsRequest.from_dict(update_settings_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


