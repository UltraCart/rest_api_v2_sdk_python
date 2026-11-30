# SfvbItemTranslationsResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fields** | [**[SfvbItemTranslationField]**](SfvbItemTranslationField.md) | title, then extended_description. | [optional] 
**hash_sha256** | **str** | Over the English and every enabled language of both fields, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] 
**languages** | **[str]** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] 
**merchant_item_id** | **str** | The item&#39;s merchant item id. | [optional] 
**merchant_item_oid** | **int** | The item. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


