# SfvbItemTranslationBatchRowResult


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_sha256** | **str** | The state of this field and language now.  Send it back to apply. | [optional] 
**current_source** | **str** | What shoppers see now in this language. | [optional] 
**field** | **str** | The field, normalized. | [optional] 
**language** | **str** | The language code. | [optional] 
**merchant_item_id** | **str** | The item&#39;s merchant item id. | [optional] 
**merchant_item_oid** | **int** | The item.  Absent when not_found. | [optional] 
**message** | **str** | Why a row is invalid, skipped, stale, error or deferred. | [optional] 
**result** | **str** | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). | [optional] 
**row** | **int** | The row&#39;s position in the request, from 1. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


