# SfvbCouponItemCheck


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exact** | **bool** | True when the stored id is exactly the one sent, case included.  A batch with any inexact item cannot be applied. | [optional] 
**exists** | **bool** | True when an item with this id exists, in any case. | [optional] 
**item** | **str** | The item id as sent. | [optional] 
**stored_item_id** | **str** | The item id as the item stores it.  Absent when it does not exist. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


