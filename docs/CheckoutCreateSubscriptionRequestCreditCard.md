# CheckoutCreateSubscriptionRequestCreditCard

Dados do cartão na adesão pelo checkout (card_token, three_d_secure e fraud_analysis).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card_token** | **str** |  | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) |  | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) |  | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_create_subscription_request_credit_card import CheckoutCreateSubscriptionRequestCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutCreateSubscriptionRequestCreditCard from a JSON string
checkout_create_subscription_request_credit_card_instance = CheckoutCreateSubscriptionRequestCreditCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutCreateSubscriptionRequestCreditCard.to_json())

# convert the object into a dict
checkout_create_subscription_request_credit_card_dict = checkout_create_subscription_request_credit_card_instance.to_dict()
# create an instance of CheckoutCreateSubscriptionRequestCreditCard from a dict
checkout_create_subscription_request_credit_card_from_dict = CheckoutCreateSubscriptionRequestCreditCard.from_dict(checkout_create_subscription_request_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


