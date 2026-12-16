# SfvbOrderPageView


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** | The host name of the page.  Null on an upsell_closer row. | [optional] 
**kind** | **str** | page, checkout, receipt or upsell_closer.  An upsell_closer row is the abandoned cart closer turning the cart into this order (or failing to), not a page. | [optional] 
**meta_data** | [**[SfvbOrderPageViewParam]**](SfvbOrderPageViewParam.md) | Meta data recorded with the page view, or the upsell closer&#39;s payment, route and error. | [optional] 
**params** | [**[SfvbOrderPageViewParam]**](SfvbOrderPageViewParam.md) | The query string parameters.  Sign in and cart tokens are always hidden. | [optional] 
**path** | **str** | The path of the page, without the query string.  On an upsell_closer row, what the closer did. | [optional] 
**time_on_page_seconds** | **int** | Seconds on the page, when the browser reported it. | [optional] 
**url** | **str** | The whole URL as recorded, with its query string.  Only with a customer details approval; null otherwise. | [optional] 
**view_dts** | **str** | When, as an ISO 8601 date and time. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


