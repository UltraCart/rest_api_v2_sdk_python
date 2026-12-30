# SfvbCouponItemBatchOperation


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group** | **float** | The discount group, by its discount amount (20.00 for the 20 dollar group). | [optional] 
**item** | **str** | The item id to add, remove, or replace.  Compared exactly, case included. | [optional] 
**op** | **str** | replace, add or remove. | [optional] 
**replacement** | **str** | For replace, the item id that takes its place.  Must name an existing item exactly. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


