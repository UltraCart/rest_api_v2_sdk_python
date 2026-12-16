# SfvbContentTranslationsResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **int** | The blog post, when reading a blog post. | [optional] 
**catalog_group_oid** | **int** | The page&#39;s catalog group oid, when reading a page. | [optional] 
**fields** | [**[SfvbContentTranslationField]**](SfvbContentTranslationField.md) | A blog post&#39;s title, body and excerpt, or a page&#39;s title, description and each text or HTML attribute with a value. | [optional] 
**hash_sha256** | **str** | Over the English and every enabled language of every field, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] 
**languages** | **[str]** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] 
**path** | **str** | The page path, when reading a page. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


