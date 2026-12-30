# SfvbCouponItemBatchCouponResult


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**after** | [**[SfvbCouponItemGroup]**](SfvbCouponItemGroup.md) | The discount groups after this batch, or as they would be. | [optional] 
**before** | [**[SfvbCouponItemGroup]**](SfvbCouponItemGroup.md) | The coupon&#39;s discount groups before this batch. | [optional] 
**coupon_oid** | **int** | The coupon. | [optional] 
**coupon_type** | **str** | The coupon&#39;s type. | [optional] 
**current_sha256** | **str** | The hash of the coupon before this batch.  Send it back to apply. | [optional] 
**expired** | **bool** | True when the coupon&#39;s expiration date has passed.  A batch still changes it. | [optional] 
**merchant_code** | **str** | The coupon&#39;s code. | [optional] 
**message** | **str** | Why a coupon is missing_items, different_structure, invalid, stale or error. | [optional] 
**not_started** | **bool** | True when the coupon&#39;s start date is still ahead.  A batch still changes it. | [optional] 
**result** | **str** | change or unchanged from a dry run, updated after an apply, different_structure (not a multiple amounts off items coupon, or it lacks a group the operations name), missing_items (an item to replace or remove is not in its group), invalid, stale (changed since the dry run, so not written), or error. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


