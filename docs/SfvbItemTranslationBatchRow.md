# SfvbItemTranslationBatchRow


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_sha256** | **str** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional] 
**field** | **str** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional] 
**language** | **str** | The language code.  To apply, send the code the dry run answered. | [optional] 
**merchant_item_id** | **str** | The item by its merchant item id, for a dry run.  Send this or merchant_item_oid, not both. | [optional] 
**merchant_item_oid** | **int** | The item.  Required to apply; the dry run answers it for a row that named merchant_item_id. | [optional] 
**text** | **str** | The hand translation.  Must not be empty. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


