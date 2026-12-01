# OrderWorkflowTags


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accounts_receivable_tags** | [**[OrderTag]**](OrderTag.md) | Accounts receivable tags.  While the order is in accounts receivable the built-in tags (Bad Transaction, High Fraud Score, Test Order, Capture Authorization) are included.  Built-in tags are ignored on update.  At most one other tag may be specified and it must be configured on the accounts receivable tags screen. | [optional] 
**hold_tags** | [**[OrderTag]**](OrderTag.md) | Hold tags.  While the order is in hold the built-in tags (Bad Transaction, High Fraud Score, Test Order, Capture Authorization) are included.  Built-in tags are ignored on update.  At most one other tag may be specified and it must be configured on the hold tags screen. | [optional] 
**preorder_tags** | [**[OrderTag]**](OrderTag.md) | Preorder tags.  At most one tag may be specified and it must be configured on the preorder tags screen. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


