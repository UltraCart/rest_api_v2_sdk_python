# SfvbLibraryEntry


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bookmarked** | **bool** | True when the calling user has bookmarked this entry. | [optional] 
**cjson** | **str** | The fragment&#39;s CJSON.  Omitted from search results to keep them terse; fetch a single entry to get it. | [optional] 
**content_manifest** | [**SfvbLibraryContentManifest**](SfvbLibraryContentManifest.md) |  | [optional] 
**description** | **str** | What this fragment is for. | [optional] 
**dry_run** | **bool** | True when this was a dry run.  Nothing was saved and library_oid is 0. | [optional] 
**external_key** | **str** | The owner&#39;s key for this entry in another system.  Present only for users on the owner&#39;s merchant account. | [optional] 
**hash_sha256** | **str** | Hash of the draft&#39;s writable fields.  Send it back as If-Match to update, delete or publish.  Present only for the owner. | [optional] 
**labels** | **[str]** | The owner&#39;s own labels.  Present only for users on the owner&#39;s merchant account. | [optional] 
**last_modified_dts** | **str** | When the draft was last saved, ISO 8601. | [optional] 
**library_oid** | **int** | Library entry oid. | [optional] 
**name** | **str** | Entry name. | [optional] 
**owned** | **bool** | True when the calling user owns this entry. | [optional] 
**parameters** | [**[SfvbLibraryParameter]**](SfvbLibraryParameter.md) | Named values the fragment expects the installer to supply. | [optional] 
**published_revision_number** | **int** | The latest published revision, or null when the entry has never been published. | [optional] 
**referenced_files** | **[str]** | Storefront file paths this fragment references.  Installing the fragment copies them into the storefront; reading it does not. | [optional] 
**retired** | **bool** | True when the owner deleted an entry that had been published or installed.  It is kept so existing installs still resolve, and it leaves search. | [optional] 
**revision_number** | **int** | The revision returned.  For the owner this is the draft, which every save increments.  For anyone else it is the published revision. | [optional] 
**screenshot_height** | **int** | Screenshot height in pixels. | [optional] 
**screenshot_key** | **str** | S3 listing key for the large screenshot, when one has been generated. | [optional] 
**screenshot_sha256** | **str** | Hash of the uploaded screenshot. | [optional] 
**screenshot_stale** | **bool** | True on an update that changed the fragment of an entry with a screenshot.  Retake it and set it again with the library screenshot endpoint. | [optional] 
**screenshot_width** | **int** | Screenshot width in pixels. | [optional] 
**share_with_account** | **bool** | True when the entry is shared across the merchant account. | [optional] 
**shared_with** | [**[SfvbLibraryShareTarget]**](SfvbLibraryShareTarget.md) | Linked accounts the entry is shared with.  Present only for the owner. | [optional] 
**taxonomy** | [**SfvbLibraryTaxonomy**](SfvbLibraryTaxonomy.md) |  | [optional] 
**thumbnail_key** | **str** | S3 listing key for the medium thumbnail, when one has been generated.  Thumbnails are produced asynchronously and can lag a save by a minute or two. | [optional] 
**visibility** | **str** | private, shared or public. | [optional] 
**widget_type** | **str** | Element type at the root of the fragment. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


