# SfvbOrderIdentityCheck


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **str** | Where in the payload, as a dotted path. | [optional] 
**form** | **str** | hashed (SHA-256) or plain. | [optional] 
**kind** | **str** | email or phone. | [optional] 
**leg** | **str** | pixel for the browser pixel payload, capi for the server to server payload. | [optional] 
**matches_order** | **bool** | True when the value is the order&#39;s own email or phone (hashed values are compared with the hash of the order&#39;s), false when it is not, null when the order has no value of that kind. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


