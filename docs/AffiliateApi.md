# ultracart.AffiliateApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_affiliate**](AffiliateApi.md#delete_affiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate
[**get_affiliate**](AffiliateApi.md#get_affiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate
[**get_affiliates_by_query**](AffiliateApi.md#get_affiliates_by_query) | **POST** /affiliate/affiliates/query | Retrieve affiliates
[**get_clicks_by_query**](AffiliateApi.md#get_clicks_by_query) | **POST** /affiliate/clicks/query | Retrieve clicks
[**get_ledgers_by_query**](AffiliateApi.md#get_ledgers_by_query) | **POST** /affiliate/ledgers/query | Retrieve ledger entries
[**insert_affiliate**](AffiliateApi.md#insert_affiliate) | **POST** /affiliate/affiliates | Insert an affiliate
[**send_affiliate_welcome_email**](AffiliateApi.md#send_affiliate_welcome_email) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate
[**update_affiliate**](AffiliateApi.md#update_affiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate


# **delete_affiliate**
> delete_affiliate(affiliate_oid)

Delete an affiliate

Delete an affiliate on the UltraCart account.  The affiliate is disabled within the active affiliate program; their ledger and click history is preserved. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
delete_affiliate disables an affiliate within the active affiliate program (a soft delete). The
affiliate's click and ledger history is preserved; they simply stop appearing in the default
active-only listings.

To stay self-contained this sample first inserts a throwaway affiliate, then deletes it using the
oid returned from the insert. In your own code you would already have the oid.
This call changes data. Requires the affiliate_write permission.
"""
from ultracart.apis import AffiliateApi
from ultracart.models import Affiliate
from ultracart import ApiException
from samples import api_client


def main():
    print('--- delete_affiliate ---')

    affiliate_api = AffiliateApi(api_client())

    try:
        # Insert an affiliate so we have something to delete.
        affiliate = Affiliate(
            first_name='Delete',
            last_name='Sample',
            email='delete.sample@example.com',
            status='Active'
        )
        insert_response = affiliate_api.insert_affiliate(affiliate)
        affiliate_oid = insert_response.affiliate.affiliate_oid
        print(f'Inserted temporary affiliate, oid = {affiliate_oid}')

        # Now disable (soft delete) it.
        affiliate_api.delete_affiliate(affiliate_oid)
        print(f'Deleted (disabled) affiliate oid = {affiliate_oid}')
    except ApiException as e:
        print(f'Error: {e}')


if __name__ == '__main__':
    main()
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to delete. |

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
**204** | No Content |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_affiliate**
> AffiliateResponse get_affiliate(affiliate_oid)

Retrieve an affiliate

Retrieves a single affiliate using the specified affiliate oid. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
get_affiliate retrieves a single affiliate by its oid. Use the optional expand parameter to
control which child objects are returned.

To stay self-contained this sample first queries for an affiliate, then re-reads it by oid. In
your own code you would already have the oid.
Requires the affiliate_read permission.
"""
from ultracart.apis import AffiliateApi
from ultracart.models import AffiliateQuery
from ultracart import ApiException
from samples import api_client


def main():
    print('--- get_affiliate ---')

    affiliate_api = AffiliateApi(api_client())

    try:
        query_response = affiliate_api.get_affiliates_by_query(AffiliateQuery(status='Active'), limit=1,
                                                               offset=0, sort='affiliate_oid')

        affiliates = query_response.get('affiliates', [])
        if len(affiliates) == 0:
            print('No affiliates found to retrieve. Run insert_affiliate.py first.')
            return

        affiliate_oid = affiliates[0].affiliate_oid
        api_response = affiliate_api.get_affiliate(affiliate_oid)
        affiliate = api_response.affiliate

        print(f'Affiliate oid {affiliate.get("affiliate_oid")}')
        print(f'  Name:   {affiliate.get("first_name")} {affiliate.get("last_name")}')
        print(f'  Email:  {affiliate.get("email")}')
        print(f'  Status: {affiliate.get("status")}')
    except ApiException as e:
        print(f'Error: {e}')


if __name__ == '__main__':
    main()
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to retrieve. |
 **expand** | **str**| The object expansion to perform on the result.  See documentation for examples | [optional]

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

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

# **get_affiliates_by_query**
> AffiliatesResponse get_affiliates_by_query(affiliate_query)

Retrieve affiliates

Retrieves a group of affiliates from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the affiliates returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
get_affiliates_by_query returns the affiliates that match the supplied criteria. Every field on the
AffiliateQuery is optional, but you must supply at least one; an empty query returns a 400 bad
request. Pagination and sort are passed as the limit, offset, and sort parameters
(maximum limit is 200, default 100).

This sample searches for active affiliates and prints the first page of results.
Requires the affiliate_read permission.
"""
from ultracart.apis import AffiliateApi
from ultracart.models import AffiliateQuery
from ultracart import ApiException
from samples import api_client


def main():
    print('--- get_affiliates_by_query ---')

    affiliate_api = AffiliateApi(api_client())

    affiliate_query = AffiliateQuery(status='Active')

    try:
        api_response = affiliate_api.get_affiliates_by_query(affiliate_query, limit=100, offset=0,
                                                             sort='affiliate_oid')

        affiliates = api_response.get('affiliates', [])
        print(f'Found {len(affiliates)} active affiliate(s)')
        for affiliate in affiliates:
            print(f'  oid {affiliate.get("affiliate_oid")} - {affiliate.get("first_name")} '
                  f'{affiliate.get("last_name")} <{affiliate.get("email")}>')
    except ApiException as e:
        print(f'Error: {e}')


if __name__ == '__main__':
    main()
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_query** | [**AffiliateQuery**](AffiliateQuery.md)| Affiliate query |
 **limit** | **int**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] if omitted the server will use the default value of 100
 **offset** | **int**| Pagination of the record set.  Offset is a zero based index. | [optional] if omitted the server will use the default value of 0
 **sort** | **str**| The sort order of the affiliates.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional]

### Return type

[**AffiliatesResponse**](AffiliatesResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json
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

# **get_clicks_by_query**
> AffiliateClicksResponse get_clicks_by_query(click_query)

Retrieve clicks

Retrieves a group of clicks from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the clicks returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
# Please see the README.md in this directory for an explanation on why there are no samples here.
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **click_query** | [**AffiliateClickQuery**](AffiliateClickQuery.md)| Click query |
 **limit** | **int**| The maximum number of records to return on this one API call. (Maximum 10000) | [optional] if omitted the server will use the default value of 10000
 **offset** | **int**| Pagination of the record set.  Offset is a zero based index. | [optional] if omitted the server will use the default value of 0
 **expand** | **str**| The object expansion to perform on the result.  Only option is link. | [optional]

### Return type

[**AffiliateClicksResponse**](AffiliateClicksResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json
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

# **get_ledgers_by_query**
> AffiliateLedgersResponse get_ledgers_by_query(ledger_query)

Retrieve ledger entries

Retrieves a group of ledger entries from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the ledgers returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
# Please see the README.md in this directory for an explanation on why there are no samples here.
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ledger_query** | [**AffiliateLedgerQuery**](AffiliateLedgerQuery.md)| Ledger query |
 **limit** | **int**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] if omitted the server will use the default value of 100
 **offset** | **int**| Pagination of the record set.  Offset is a zero based index. | [optional] if omitted the server will use the default value of 0
 **expand** | **str**| The object expansion to perform on the result.  Only option is link. | [optional]

### Return type

[**AffiliateLedgersResponse**](AffiliateLedgersResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json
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

# **insert_affiliate**
> AffiliateResponse insert_affiliate(affiliate)

Insert an affiliate

Insert an affiliate on the UltraCart account.  The affiliate is created within the merchant's active affiliate program. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
insert_affiliate creates a single affiliate within the merchant's active affiliate program. Only
a handful of fields are required to get started; the rest default sensibly (status defaults to
Active). The optional send_welcome_email parameter (default False) also emails the affiliate the
program's welcome letter.

This sample inserts a new affiliate and prints the oid assigned by the server.
This call creates data. Requires the affiliate_write permission.
"""
from ultracart.apis import AffiliateApi
from ultracart.models import Affiliate
from ultracart import ApiException
from samples import api_client


def main():
    print('--- insert_affiliate ---')

    affiliate_api = AffiliateApi(api_client())

    affiliate = Affiliate(
        first_name='Sample',
        last_name='Affiliate',
        company_name='Sample Affiliate LLC',
        email='sample.affiliate@example.com',
        city='Atlanta',
        state='GA',
        postal_code='30303',
        country_code='US',
        status='Active'
    )

    try:
        api_response = affiliate_api.insert_affiliate(affiliate)
        created = api_response.affiliate
        print(f'Inserted affiliate, oid = {created.affiliate_oid}')
        print(f'  {created.get("first_name")} {created.get("last_name")} <{created.get("email")}>')
    except ApiException as e:
        print(f'Error: {e}')


if __name__ == '__main__':
    main()
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to insert |
 **send_welcome_email** | **bool**| Whether to send a welcome email to the affiliate after it is created.  Defaults to false. | [optional] if omitted the server will use the default value of False
 **expand** | **str**| The object expansion to perform on the result.  See documentation for examples | [optional]

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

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

# **send_affiliate_welcome_email**
> send_affiliate_welcome_email(affiliate_oid)

Send a welcome email to an affiliate

Sends a welcome email to the specified affiliate using the welcome letter configured on the merchant's active affiliate program. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
send_affiliate_welcome_email sends a welcome email to the specified affiliate using the welcome letter
configured on the merchant's active affiliate program. The only parameter is the affiliate oid.
Nothing is returned on success.

Caveats:
- This sends a real email to the affiliate's email address every time it is called.
- Requires the affiliate_write permission.
- If you are creating a new affiliate, insert_affiliate accepts an optional send_welcome_email flag
  that does the same thing as part of the insert.

Replace the affiliate oid below with one of your own. To find one, call get_affiliates_by_query.
"""
from ultracart.apis import AffiliateApi
from ultracart import ApiException
from samples import api_client


def main():
    print('--- send_affiliate_welcome_email ---')

    affiliate_api = AffiliateApi(api_client())

    affiliate_oid = 94822

    try:
        affiliate_api.send_affiliate_welcome_email(affiliate_oid)
        print(f'Welcome email sent to affiliate oid = {affiliate_oid}')
    except ApiException as e:
        print(f'Error: {e}')


if __name__ == '__main__':
    main()
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to send the welcome email to. |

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
**204** | No Content |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_affiliate**
> AffiliateResponse update_affiliate(affiliate_oid, affiliate)

Update an affiliate

Update an affiliate on the UltraCart account.  This is a full replacement of the affiliate; omitted fields are reset to their defaults, with the exception of password which is only changed when supplied. 

### Example

* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
update_affiliate replaces an existing affiliate. This is a full replacement (PUT): any field you
omit is reset to its default, with the single exception of password, which is left unchanged when
not supplied. The safe pattern is therefore get -> modify -> update.

To stay self-contained this sample first inserts an affiliate, then updates its company name.
This call changes data. Requires the affiliate_write permission.
"""
from ultracart.apis import AffiliateApi
from ultracart.models import Affiliate
from ultracart import ApiException
from samples import api_client


def main():
    print('--- update_affiliate ---')

    affiliate_api = AffiliateApi(api_client())

    try:
        # Insert one so we have something to update.
        new_affiliate = Affiliate(
            first_name='Update',
            last_name='Sample',
            email='update.sample@example.com',
            status='Active'
        )
        insert_response = affiliate_api.insert_affiliate(new_affiliate)
        affiliate_oid = insert_response.affiliate.affiliate_oid
        print(f'Inserted affiliate oid = {affiliate_oid}')

        # Re-read it, change a field, and write the whole object back.
        existing = affiliate_api.get_affiliate(affiliate_oid).affiliate
        existing.company_name = 'Updated Company Name LLC'

        updated = affiliate_api.update_affiliate(affiliate_oid, existing).affiliate
        print(f'Updated affiliate oid = {updated.affiliate_oid}')
        print(f'  Company is now: {updated.get("company_name")}')
    except ApiException as e:
        print(f'Error: {e}')


if __name__ == '__main__':
    main()
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to update. |
 **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to update |
 **expand** | **str**| The object expansion to perform on the result.  See documentation for examples | [optional]

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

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

