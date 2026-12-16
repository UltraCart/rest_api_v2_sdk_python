# SfvbContentTranslationBatchResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**applied** | **bool** | True after an apply. | [optional] 
**change** | **int** | Rows that would be stored, from a dry run. | [optional] 
**deferred** | **int** | Rows the apply ran out of time for.  Nothing about them changed; send them again as a new batch. | [optional] 
**error** | **int** | Rows that could not be stored, after an apply. | [optional] 
**fields** | **[str]** | The fields of the rows that would be stored, or were. | [optional] 
**invalid** | **int** | Rows refused by the checks. | [optional] 
**languages** | **[str]** | The languages of the rows that would be stored, or were. | [optional] 
**not_found** | **int** | Rows naming a blog post or page that does not exist on this storefront. | [optional] 
**plan_hash** | **str** | The hash of the rows answered as change, with their current_sha256.  Apply exactly those rows with this hash. | [optional] 
**rows** | [**[SfvbContentTranslationBatchRowResult]**](SfvbContentTranslationBatchRowResult.md) | One result per row, in request order. | [optional] 
**skipped_hand** | **int** | Rows left alone because a hand translation is already there. | [optional] 
**stale** | **int** | Rows skipped because the translation changed since the dry run. | [optional] 
**subject_count** | **int** | Distinct blog posts or pages with at least one row that would be stored, or was. | [optional] 
**total** | **int** | Rows checked. | [optional] 
**updated** | **int** | Rows stored, after an apply. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


