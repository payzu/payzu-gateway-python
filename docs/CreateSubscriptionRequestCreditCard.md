# CreateSubscriptionRequestCreditCard

Cartão da assinatura.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card_id** | **str** |  | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) |  | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) |  | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.create_subscription_request_credit_card import CreateSubscriptionRequestCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSubscriptionRequestCreditCard from a JSON string
create_subscription_request_credit_card_instance = CreateSubscriptionRequestCreditCard.from_json(json)
# print the JSON string representation of the object
print(CreateSubscriptionRequestCreditCard.to_json())

# convert the object into a dict
create_subscription_request_credit_card_dict = create_subscription_request_credit_card_instance.to_dict()
# create an instance of CreateSubscriptionRequestCreditCard from a dict
create_subscription_request_credit_card_from_dict = CreateSubscriptionRequestCreditCard.from_dict(create_subscription_request_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


