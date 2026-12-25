# PaymentPix


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**qr_code_text** | **str** |  | 
**qr_code_url** | **str** |  | 
**expires_at** | **str** |  | 
**end_to_end_id** | **str** |  | 
**qr_code** | **str** |  | 
**copy_paste** | **str** |  | 

## Example

```python
from payzu_gateway.models.payment_pix import PaymentPix

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPix from a JSON string
payment_pix_instance = PaymentPix.from_json(json)
# print the JSON string representation of the object
print(PaymentPix.to_json())

# convert the object into a dict
payment_pix_dict = payment_pix_instance.to_dict()
# create an instance of PaymentPix from a dict
payment_pix_from_dict = PaymentPix.from_dict(payment_pix_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


