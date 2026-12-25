# CheckoutPayInvoiceRequestCreditCard

Dados do cartão usado na operação.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card** | [**CheckoutPayInvoiceRequestCard**](CheckoutPayInvoiceRequestCard.md) |  | [optional] 
**card_token** | **str** |  | [optional] 
**installments** | **int** |  | [optional] 
**three_d_secure** | [**PayInvoiceRequestThreeDSecure**](PayInvoiceRequestThreeDSecure.md) |  | [optional] 
**fraud_analysis** | [**FraudAnalysisInput**](FraudAnalysisInput.md) |  | [optional] 
**payment_token** | **str** | PaymentToken efêmero de uso único emitido pela tokenização na adquirente, no navegador. Mutuamente exclusivo com card_token, saved_card_id, provider_card_token e card. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_pay_invoice_request_credit_card import CheckoutPayInvoiceRequestCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPayInvoiceRequestCreditCard from a JSON string
checkout_pay_invoice_request_credit_card_instance = CheckoutPayInvoiceRequestCreditCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutPayInvoiceRequestCreditCard.to_json())

# convert the object into a dict
checkout_pay_invoice_request_credit_card_dict = checkout_pay_invoice_request_credit_card_instance.to_dict()
# create an instance of CheckoutPayInvoiceRequestCreditCard from a dict
checkout_pay_invoice_request_credit_card_from_dict = CheckoutPayInvoiceRequestCreditCard.from_dict(checkout_pay_invoice_request_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


