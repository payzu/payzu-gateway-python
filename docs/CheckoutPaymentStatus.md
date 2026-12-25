# CheckoutPaymentStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**invoice_id** | **str** |  | 
**status** | **str** |  | 
**method** | **str** |  | 
**amount** | **int** |  | 
**paid_at** | **str** |  | 
**expires_at** | **str** |  | 
**failure_code** | **str** |  | 
**failure_message** | **str** |  | 

## Example

```python
from payzu_gateway.models.checkout_payment_status import CheckoutPaymentStatus

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPaymentStatus from a JSON string
checkout_payment_status_instance = CheckoutPaymentStatus.from_json(json)
# print the JSON string representation of the object
print(CheckoutPaymentStatus.to_json())

# convert the object into a dict
checkout_payment_status_dict = checkout_payment_status_instance.to_dict()
# create an instance of CheckoutPaymentStatus from a dict
checkout_payment_status_from_dict = CheckoutPaymentStatus.from_dict(checkout_payment_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


