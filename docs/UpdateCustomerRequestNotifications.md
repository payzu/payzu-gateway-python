# UpdateCustomerRequestNotifications

Avisos ao pagador deste cliente.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 

## Example

```python
from payzu_gateway.models.update_customer_request_notifications import UpdateCustomerRequestNotifications

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateCustomerRequestNotifications from a JSON string
update_customer_request_notifications_instance = UpdateCustomerRequestNotifications.from_json(json)
# print the JSON string representation of the object
print(UpdateCustomerRequestNotifications.to_json())

# convert the object into a dict
update_customer_request_notifications_dict = update_customer_request_notifications_instance.to_dict()
# create an instance of UpdateCustomerRequestNotifications from a dict
update_customer_request_notifications_from_dict = UpdateCustomerRequestNotifications.from_dict(update_customer_request_notifications_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


