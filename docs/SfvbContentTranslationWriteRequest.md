# SfvbContentTranslationWriteRequest


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **int** | The blog post, on the batch for blog posts. | [optional] 
**field** | **str** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional] 
**language** | **str** | The language code, such as FRE, or its two-letter code.  Must be enabled on the storefront. | [optional] 
**path** | **str** | The page path, such as /shop/, when writing a page. | [optional] 
**text** | **str** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


