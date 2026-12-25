# InvoicePaymentResult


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
from payzu_gateway.models.invoice_payment_result import InvoicePaymentResult

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePaymentResult from a JSON string
invoice_payment_result_instance = InvoicePaymentResult.from_json(json)
# print the JSON string representation of the object
print(InvoicePaymentResult.to_json())

# convert the object into a dict
invoice_payment_result_dict = invoice_payment_result_instance.to_dict()
# create an instance of InvoicePaymentResult from a dict
invoice_payment_result_from_dict = InvoicePaymentResult.from_dict(invoice_payment_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


