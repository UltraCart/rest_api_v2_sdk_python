# SfvbCoupon


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupon** | [**Coupon**](Coupon.md) |  | [optional] 
**hash_sha256** | **str** | The hash of the coupon as stored now.  Send it back with an update or delete; a coupon changed since is refused with version_conflict. | [optional] 
**warnings** | **[str]** | What to know before changing this coupon, such as that auto order rebills apply it as it is at the time of the rebill. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


