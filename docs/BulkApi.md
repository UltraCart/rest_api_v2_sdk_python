# ultracart.BulkApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_cancel_job**](BulkApi.md#bulk_cancel_job) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job
[**bulk_generate_upload_url**](BulkApi.md#bulk_generate_upload_url) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload
[**bulk_get_job**](BulkApi.md#bulk_get_job) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts
[**bulk_get_job_records**](BulkApi.md#bulk_get_job_records) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results
[**bulk_list_jobs**](BulkApi.md#bulk_list_jobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant
[**bulk_submit_job**](BulkApi.md#bulk_submit_job) | **POST** /bulk/{object} | Submit a bulk job


# **bulk_cancel_job**
> bulk_cancel_job(object, job_id)

Request cancellation of a bulk job

Queued jobs cancel immediately (200). In-progress jobs finalize as cancelled between records (202); already-processed records stand. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import BulkApi
from samples import api_client

# bulk_cancel_job() requests cancellation of a bulk job.
# WARNING: this changes data.  The job stops processing and cannot be resumed.
#
# Parameters:
#   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
#   job_id  - required.  The job id returned by bulk_submit_job() or bulk_list_jobs().
#
# Behavior:
#   - A queued job is cancelled immediately (HTTP 200).
#   - An in_progress job is finalized as cancelled between records (HTTP 202).  Records that were
#     already processed are NOT rolled back; they stand.
#   - Only queued or in_progress jobs can be cancelled.  A job that already reached a terminal
#     status (succeeded, partial_success, failed, cancelled) cannot be cancelled.
#
# There is no response body.  Call bulk_get_job() afterwards to confirm the job reached 'cancelled'.

bulk_api = BulkApi(api_client())

object_type = 'customer'
# Replace with the id of a queued or in_progress job.  Find one with bulk_list_jobs.py using status='queued'.
job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'

bulk_api.bulk_cancel_job(object_type, job_id)

print("Cancellation requested for job {}".format(job_id))
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **str**| Object type |
 **job_id** | **str**| The bulk job id |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**202** |  |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_generate_upload_url**
> BulkUploadUrlResponse bulk_generate_upload_url(object)

Generate a presigned upload URL for a bulk payload

Returns a presigned S3 PUT URL the merchant uploads NDJSON to, plus the s3_key to pass to submit. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import BulkApi
from samples import api_client

# bulk_generate_upload_url() is step one of every bulk job.  It returns a presigned S3 PUT URL that you
# upload your NDJSON payload to, plus the s3_key you pass to bulk_submit_job() afterwards.
#
# Parameters:
#   object  - required.  The bulk object type the payload will contain: 'order' or 'customer'.
#
# Response fields:
#   upload_url   - presigned S3 URL.  Upload with a plain HTTP PUT (Content-Type: application/x-ndjson).
#                  The URL carries its own auth, so the PUT does NOT go through the SDK.
#   s3_key       - opaque reference to pass back as BulkJobRequest.s3_key on bulk_submit_job().
#   expires_at   - the upload URL stops working after this time.
#   max_records  - the most NDJSON lines a single job may contain.
#
# The payload is NDJSON: one minified JSON object per line, LF separated, UTF-8, no array wrapper.
# Each line also carries a top-level _merchant_record_id used for de-duplication.
#
# Calling this endpoint does not change any data, but it does issue a new upload slot each time.
# See bulk_import_orders.py and bulk_upsert_customers.py for the complete upload, submit and poll flow.

bulk_api = BulkApi(api_client())

object_type = 'customer'

api_response = bulk_api.bulk_generate_upload_url(object_type)

print("upload_url={}".format(api_response.get('upload_url')))
print("s3_key={}".format(api_response.get('s3_key')))
print("expires_at={}".format(api_response.get('expires_at')))
print("max_records={}".format(api_response.get('max_records')))
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **str**| Object type |

### Return type

[**BulkUploadUrlResponse**](BulkUploadUrlResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_get_job**
> BulkJobResponse bulk_get_job(object, job_id)

Retrieve a bulk job's status and counts

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import BulkApi
from samples import api_client

# bulk_get_job() retrieves a single bulk job's status and record counts.  This is a read-only call
# and is what you poll after bulk_submit_job() until the job reaches a terminal status.
#
# Parameters:
#   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
#   job_id  - required.  The job id returned by bulk_submit_job() or bulk_list_jobs().
#
# Job status values: queued, in_progress, succeeded, partial_success, failed, cancelled.
# The last four are terminal.  queue_position is only populated for queued jobs.
# results_summary_url is a short-lived presigned link to the per-record results file once the
# job has finished.  Use bulk_get_job_records() to page through results through the API instead.
#
# Bulk endpoints have their own rate-limit bucket, so polling does not consume your normal REST
# budget, but please still poll politely (every few seconds).

bulk_api = BulkApi(api_client())

object_type = 'customer'
job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'  # replace with your own job id (see bulk_list_jobs.py)

job = bulk_api.bulk_get_job(object_type, job_id).bulk_job

print("Job {} ({} {})".format(job.get('job_id'), job.get('object'), job.get('operation')))
print("  status={}".format(job.get('status')))
print("  submitted_at={} started_at={} completed_at={}".format(
    job.get('submitted_at'), job.get('started_at'), job.get('completed_at')))
print("  total={} processed={} success={} failed={} duplicate={}".format(
    job.get('total_records'), job.get('processed_records'), job.get('success_count'),
    job.get('fail_count'), job.get('duplicate_count')))

if job.get('status') == 'queued':
    print("  queue_position={}".format(job.get('queue_position')))
if job.get('error_code'):
    print("  error_code={}".format(job.get('error_code')))
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **str**| Object type |
 **job_id** | **str**| The bulk job id |

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_get_job_records**
> BulkRecordsResponse bulk_get_job_records(object, job_id)

Paginate a bulk job's per-record results

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import BulkApi
from samples import api_client

# bulk_get_job_records() pages through the per-record results of a bulk job.  This is a read-only call.
#
# Parameters:
#   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
#   job_id  - required.  The job id returned by bulk_submit_job() or bulk_list_jobs().
#   status  - optional.  Filter by per-record result status: success, failed or duplicate.
#   cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
#   limit   - optional.  Page size (default 100, max 1000).
#
# Each BulkRecord reports the NDJSON line_number, your merchant_record_id, the record status,
# the UltraCart id it landed as (uc_id), and for upsert jobs the action taken (inserted or updated).
# Failed records carry an error_code and error_message.
#
# The most common use is listing only the failed records so they can be fixed and resubmitted.
# A job with no matching records returns an empty records list.  That is a success, not an error.

bulk_api = BulkApi(api_client())

object_type = 'customer'
job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'  # replace with your own job id (see bulk_list_jobs.py)

cursor = None
while True:
    kwargs = {'limit': 100}
    # kwargs['status'] = 'failed'  # optional: only show failed records
    if cursor:
        kwargs['cursor'] = cursor

    api_response = bulk_api.bulk_get_job_records(object_type, job_id, **kwargs)
    records = api_response.get('records') or []

    for record in records:
        print("line {} [{}] status={} action={} uc_id={}".format(
            record.get('line_number'), record.get('merchant_record_id'), record.get('status'),
            record.get('action'), record.get('uc_id')))
        if record.get('error_code'):
            print("    {}: {}".format(record.get('error_code'), record.get('error_message')))

    cursor = api_response.get('next_cursor')
    if not cursor:
        break

print("Done listing records for job {}".format(job_id))
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **str**| Object type |
 **job_id** | **str**| The bulk job id |
 **status** | **str**| Filter by per-record result status (success, failed, duplicate) | [optional]
 **cursor** | **str**| Opaque pagination cursor | [optional]
 **limit** | **int**| Page size (default 100, max 1000) | [optional]

### Return type

[**BulkRecordsResponse**](BulkRecordsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_list_jobs**
> BulkJobsResponse bulk_list_jobs(object)

List bulk jobs for the calling merchant

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import BulkApi
from samples import api_client

# bulk_list_jobs() lists the bulk jobs submitted by the calling merchant for one object type.
# This is a read-only call.
#
# Parameters:
#   object  - required.  The bulk object type: 'order' or 'customer'.
#   status  - optional.  Filter by job status: queued, in_progress, succeeded, partial_success,
#             failed or cancelled.
#   cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
#   limit   - optional.  Page size (default 100, max 1000).
#
# Each BulkJob carries its job_id, status, operation (insert or upsert) and the record counts
# (total_records, processed_records, success_count, fail_count, duplicate_count).  A merchant may
# only have one active job at a time; additional submissions queue and report a queue_position.
#
# A merchant with no bulk jobs gets back an empty bulk_jobs list.  That is a success, not an error.

bulk_api = BulkApi(api_client())

object_type = 'customer'

cursor = None
while True:
    kwargs = {'limit': 100}
    # kwargs['status'] = 'succeeded'  # optional status filter
    if cursor:
        kwargs['cursor'] = cursor

    api_response = bulk_api.bulk_list_jobs(object_type, **kwargs)
    jobs = api_response.get('bulk_jobs') or []

    for job in jobs:
        print("{} status={} operation={} submitted_at={}".format(
            job.get('job_id'), job.get('status'), job.get('operation'), job.get('submitted_at')))
        print("    total={} processed={} success={} failed={} duplicate={}".format(
            job.get('total_records'), job.get('processed_records'), job.get('success_count'),
            job.get('fail_count'), job.get('duplicate_count')))

    cursor = api_response.get('next_cursor')
    if not cursor:
        break
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **str**| Object type |
 **status** | **str**| Filter by job status | [optional]
 **cursor** | **str**| Opaque pagination cursor | [optional]
 **limit** | **int**| Page size (default 100, max 1000) | [optional]

### Return type

[**BulkJobsResponse**](BulkJobsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_submit_job**
> BulkJobResponse bulk_submit_job(object, bulk_job)

Submit a bulk job

Submits a job referencing a previously uploaded NDJSON object. One active job per merchant; additional submissions queue. The bulk surface is write-only (insert / upsert); it has no bulk read or export operation. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import BulkApi
from ultracart.models import BulkJobRequest
from samples import api_client

# bulk_submit_job() submits a bulk job that processes an NDJSON file you already uploaded.
# WARNING: this changes data.  Every line in the uploaded file is inserted (or upserted) as a real record.
#
# Parameters:
#   object   - required.  The bulk object type: 'order' or 'customer'.
#   bulk_job - required.  A BulkJobRequest with:
#       s3_key          - required.  The s3_key returned by bulk_generate_upload_url(), after you have PUT
#                         your NDJSON to the matching upload_url.
#       operation       - 'insert' (create only, the default) or 'upsert' (create or replace).
#                         upsert is currently supported for 'customer' only; upsert on 'order' is a 400.
#       webhook_url     - optional.  UltraCart POSTs to this URL once when the job completes.
#       webhook_secret  - optional.  Echoed in the completion POST's Authorization header.
#
# Only one job per merchant is active at a time.  Additional submissions queue and report a
# queue_position.  Poll bulk_get_job() until the status is succeeded, partial_success, failed or
# cancelled, then use bulk_get_job_records() to review per-record results.
#
# The bulk surface is write-only.  There is no bulk read or export operation.
# See bulk_import_orders.py and bulk_upsert_customers.py for the complete upload, submit and poll flow.

bulk_api = BulkApi(api_client())

object_type = 'customer'

# The s3_key comes from bulk_generate_upload_url().  Upload your NDJSON to its upload_url first.
s3_key = 'REPLACE_WITH_S3_KEY_FROM_BULK_GENERATE_UPLOAD_URL'

bulk_job_request = BulkJobRequest(s3_key=s3_key, operation='insert')
# bulk_job_request.webhook_url = 'https://example.com/hooks/bulk'  # optional completion POST
# bulk_job_request.webhook_secret = 'my-shared-secret'             # optional

api_response = bulk_api.bulk_submit_job(object_type, bulk_job_request)
job = api_response.bulk_job

print("Submitted job {} status={} operation={}".format(job.get('job_id'), job.get('status'), job.get('operation')))
if job.get('status') == 'queued':
    print("  queue_position={}".format(job.get('queue_position')))
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **str**| Object type |
 **bulk_job** | [**BulkJobRequest**](BulkJobRequest.md)| Bulk job submission |

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json; charset=UTF-8
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

