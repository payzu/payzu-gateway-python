# CheckoutInvoicePaymentFraudAnalysis


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da análise antifraude. | [optional] 
**status_code** | **int** | Código do resultado da análise. | [optional] 
**status_description** | **str** | Descrição do resultado da análise. | [optional] 
**reason_code** | **int** | Código do motivo da análise. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_fraud_analysis import CheckoutInvoicePaymentFraudAnalysis

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentFraudAnalysis from a JSON string
checkout_invoice_payment_fraud_analysis_instance = CheckoutInvoicePaymentFraudAnalysis.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentFraudAnalysis.to_json())

# convert the object into a dict
checkout_invoice_payment_fraud_analysis_dict = checkout_invoice_payment_fraud_analysis_instance.to_dict()
# create an instance of CheckoutInvoicePaymentFraudAnalysis from a dict
checkout_invoice_payment_fraud_analysis_from_dict = CheckoutInvoicePaymentFraudAnalysis.from_dict(checkout_invoice_payment_fraud_analysis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


