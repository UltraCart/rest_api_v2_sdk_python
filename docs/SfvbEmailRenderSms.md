# SfvbEmailRenderSms


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draft** | **bool** | True when sms_content was rendered instead of the saved message. | [optional] 
**empty_tokens** | **[str]** | Tokens the message uses that came out empty for this order. | [optional] 
**encoding** | **str** | GSM-7, or UCS-2 when a character isn&#39;t in the GSM alphabet (fewer characters fit in each message). | [optional] 
**length** | **int** | Its length in characters. | [optional] 
**notes** | **[str]** | What to know about this preview. | [optional] 
**segments** | **int** | How many messages it is sent as; carriers bill each. | [optional] 
**text** | **str** | The message with its tokens filled in.  Links are shown in full; a send shortens them. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


