# SfvbTransactionalEmailUpdateRequest


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_options** | [**[SfvbTransactionalDeliveryOption]**](SfvbTransactionalDeliveryOption.md) | Options to turn on or off, each by name with selected. | [optional] 
**dry_run** | **bool** | True to check the change and show it without writing anything or using an approval. | [optional] 
**sending_domain_uuid** | **str** | A sending domain on this account. | [optional] 
**sending_name** | **str** | The from name. | [optional] 
**sending_user** | **str** | The part of the from address before the at sign. | [optional] 
**sms_content** | **str** | The text message, using only this notification&#39;s tokens. | [optional] 
**sms_enabled** | **bool** | True to send the text message, false to stop.  Turning it on with no number uses the storefront&#39;s SMS number, and with no message saves the stock one. | [optional] 
**sms_phone_number** | **str** | A phone number (E.164) on the account&#39;s Twilio account to send the text from. | [optional] 
**subject** | **str** | The subject line, 1 to 150 characters. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


