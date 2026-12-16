# SfvbOrderPageViewHistoryResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analytics_events** | [**[SfvbOrderAnalyticsEvent]**](SfvbOrderAnalyticsEvent.md) | One per platform and event id. | [optional] 
**analytics_events_available** | **bool** | False when analytics provider events are not recorded completely for this session, which is the case for sessions that started before December 1 2026 (America New York time). | [optional] 
**approval_expires_dts** | **str** | When that approval stops covering reads, as an ISO 8601 date and time. | [optional] 
**approval_id** | **str** | The approval that covered this read, when pii_included is true. | [optional] 
**customer_email** | **str** | The order&#39;s email.  Only with a customer details approval. | [optional] 
**hint** | **str** | What to read next, or why something is missing. | [optional] 
**order_id** | **str** | The order. | [optional] 
**page_views** | [**[SfvbOrderPageView]**](SfvbOrderPageView.md) | Pages in time order, then any upsell closer rows. | [optional] 
**pii_included** | **bool** | True when a customer details approval covered this read, so URLs, the referrer, meta data and payloads are exactly as recorded and customer_email is set. | [optional] 
**referrer** | **str** | The full referring URL.  Only with a customer details approval; summary.referrer_host has the host. | [optional] 
**session_found** | **bool** | False when no analytics session could be found for the order, for example an order placed without the storefront&#39;s tracking or one whose session has not been processed yet. | [optional] 
**session_start_dts** | **str** | When the session started, as an ISO 8601 date and time. | [optional] 
**storefront_oid** | **int** | The storefront the order belongs to. | [optional] 
**summary** | [**SfvbOrderPageViewHistorySummary**](SfvbOrderPageViewHistorySummary.md) |  | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


