# SfvbOrderPageViewHistorySummary


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capi_count** | **int** | Events with a server to server leg, including errors and skips. | [optional] 
**entry_source** | **str** | The first utm_source seen, or Direct. | [optional] 
**error_count** | **int** | Events whose server to server send failed. | [optional] 
**event_count** | **int** | Analytics provider events. | [optional] 
**identity_mismatch_count** | **int** | Identity values sent that do not match the order. | [optional] 
**pages_viewed** | **int** | Pages viewed, not counting upsell closer rows. | [optional] 
**platforms** | **[str]** | The providers with at least one event. | [optional] 
**referrer_host** | **str** | The host the session came from, or null for a direct visit. | [optional] 
**session_span_seconds** | **int** | Seconds from the first row to the last. | [optional] 
**skip_count** | **int** | Events whose server to server send was deliberately skipped. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


