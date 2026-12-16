# SfvbContentTranslationBatchRow


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **int** | The blog post, on the batch for blog posts. | [optional] 
**current_sha256** | **str** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional] 
**field** | **str** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional] 
**language** | **str** | The language code.  To apply, send the code the dry run answered. | [optional] 
**path** | **str** | The page path, such as /shop/, on the batch for pages. | [optional] 
**text** | **str** | The hand translation.  Must not be empty. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


