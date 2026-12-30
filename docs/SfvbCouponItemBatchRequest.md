# SfvbCouponItemBatchRequest


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupons** | [**[SfvbCouponItemBatchRow]**](SfvbCouponItemBatchRow.md) | For a dry run, optionally just these coupons (coupon_oid only), to check a few first.  To apply, exactly the coupons the dry run answered as change, with current_sha256.  Up to 1,000. | [optional] 
**merchant_code_prefix** | **str** | Every coupon whose code starts with this, matched without regard to case.  At least 2 characters. | [optional] 
**operations** | [**[SfvbCouponItemBatchOperation]**](SfvbCouponItemBatchOperation.md) | The changes, applied in order to every coupon.  Up to 50. | [optional] 
**plan_hash** | **str** | To apply, the plan_hash the dry run answered for exactly these coupons and operations. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


