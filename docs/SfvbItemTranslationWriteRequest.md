# SfvbItemTranslationWriteRequest


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **str** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional] 
**language** | **str** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. | [optional] 
**merchant_item_id** | **str** | The item by its merchant item id. | [optional] 
**merchant_item_oid** | **int** | The item.  Send this or merchant_item_id, not both. | [optional] 
**text** | **str** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


