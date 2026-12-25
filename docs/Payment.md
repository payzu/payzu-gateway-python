# Payment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**invoice_id** | **str** |  | 
**customer_id** | **str** |  | 
**charge_id** | **str** |  | 
**amount** | **int** |  | 
**currency** | **str** |  | 
**currency_conversion** | [**PaymentCurrencyConversion**](PaymentCurrencyConversion.md) |  | 
**fraud_analysis** | [**PaymentFraudAnalysis**](PaymentFraudAnalysis.md) |  | 
**status** | **str** |  | 
**method** | **str** |  | 
**installments** | **int** |  | 
**card_brand** | **str** |  | 
**saved_card_id** | **str** |  | 
**expires_at** | **str** |  | 
**paid_at** | **str** |  | 
**failed_at** | **str** |  | 
**canceled_at** | **str** |  | 
**failure_code** | **str** |  | 
**failure_message** | **str** |  | 
**failure** | [**PaymentFailure**](PaymentFailure.md) |  | 
**pix** | [**PaymentPix**](PaymentPix.md) |  | [optional] 
**credit_card** | [**PaymentCreditCard**](PaymentCreditCard.md) |  | [optional] 
**boleto** | [**PaymentBoleto**](PaymentBoleto.md) |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment import Payment

# TODO update the JSON string below
json = "{}"
# create an instance of Payment from a JSON string
payment_instance = Payment.from_json(json)
# print the JSON string representation of the object
print(Payment.to_json())

# convert the object into a dict
payment_dict = payment_instance.to_dict()
# create an instance of Payment from a dict
payment_from_dict = Payment.from_dict(payment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


