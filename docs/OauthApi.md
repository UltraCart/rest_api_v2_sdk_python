# ultracart.OauthApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**oauth_access_token**](OauthApi.md#oauth_access_token) | **POST** /oauth/token | Exchange authorization code for access token.
[**oauth_device_authorize**](OauthApi.md#oauth_device_authorize) | **POST** /oauth/device/authorize | Initiate a device authorization flow.
[**oauth_me**](OauthApi.md#oauth_me) | **GET** /oauth/me | Identify the merchant account this access token belongs to.
[**oauth_revoke**](OauthApi.md#oauth_revoke) | **POST** /oauth/revoke | Revoke this OAuth application.


# **oauth_access_token**
> OauthTokenResponse oauth_access_token(client_id, grant_type)

Exchange authorization code for access token.

The final leg in the OAuth process which exchanges the specified access token for the access code needed to make API calls. 

### Example

* Api Key Authentication (ultraCartBrowserApiKey):
* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
from ultracart.apis import OauthApi
from flask import request
from samples import api_client

"""
The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application

The second step is to construct an authorize url for your customers to follow and authorize your application.
See the oauthAuthorize.php for an example on constructing that url.

This method, OAuth.oauthAccessToken() will be called from within your redirect script, i.e. that web page the
customer is redirected to by UltraCart after successfully authorizing your application.

This example illustrates how to retrieve the code parameter and exchange it for an access_token and refresh_token.

Once you have your Client ID and Secret created, our OAuth security follows the industry standards.
1. Construct an authorize url for your customers.
2. Your customers will follow the link and authorize your application.
3. Store their oauth credentials as best fits your application.

Parameters this script should expect:
code -> used to exchange for an access token
state -> whatever you passed in your authorize url
error -> if you have a problem with your application configure.  Possible values are:
    invalid_request -> your authorize url has expired
    access_denied -> user said 'no' and did not grant access.

Parameters you will use to retrieve a token:
code -> the value provided as a query parameter from UltraCart, required if grant_type is 'authorization_code'
client_id -> your client id (see doc link at top of this file)
grant_type -> 'authorization_code' or 'refresh_token'
redirect_url -> The URI that you redirect the browser to start the authorization process
refresh_token -> if grant_type = 'refresh_token', you have to provide the refresh token.  makes sense, yes?

See OauthTokenResponse for fields that are returned from this call.
All SDKs have the same field names with slight differences in capitalization and underscores.
https://github.com/UltraCart/rest_api_v2_sdk_csharp/blob/master/src/com.ultracart.admin.v2/Model/OauthTokenResponse.cs
"""

# this is given to you when you create your application (see the doc link above)
client_id = "5e31ce86e17f02015a35257c47151544"
grant_type = "authorization_code"
redirect_url = "https://www.mywebsite.com/oauth/redirect_here.php"
state = "denmark"  # this is whatever you used when you created your authorize url (see oauthAuthorize.php)

# Get the code from the request
code = request.args.get('code')
refresh_token = None

# Create OAuth API instance
oauth_api = OauthApi(api_client())

# Call the OAuth access token method
api_response = oauth_api.oauth_access_token(client_id=client_id, grant_type=grant_type,
                                            code=code, redirect_url=redirect_url,
                                            refresh_token=refresh_token)

# api_response is an OauthTokenResponse object.
print(api_response)

# Extract refresh token and expiration
refresh_token = api_response.refresh_token
expires_in = api_response.expires_in
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **str**| The OAuth application client_id. |
 **grant_type** | **str**| Type of grant |
 **code** | **str**| Authorization code received back from the browser redirect | [optional]
 **redirect_uri** | **str**| The URI that you redirect the browser to start the authorization process | [optional]
 **refresh_token** | **str**| The refresh token received during the original grant_type&#x3D;authorization_code that can be used to return a new access token | [optional]
 **device_code** | **str**| The device code received from /oauth/device/authorize | [optional]

### Return type

[**OauthTokenResponse**](OauthTokenResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauth_device_authorize**
> OauthDeviceAuthorizationResponse oauth_device_authorize(client_id, scope)

Initiate a device authorization flow.

Initiates the device authorization flow by returning a device code and user code. The device displays the user code to the merchant, who visits the verification URI to approve the request. RFC 8628. 

### Example

* Api Key Authentication (ultraCartBrowserApiKey):
* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
oauth_device_authorize starts an RFC 8628 device authorization flow for your UltraCart Developer
Application.  Use it for devices or tools that cannot host a browser redirect (command line tools,
desktop apps, hardware).

1. oauth_device_authorize -> returns a device_code and a user_code.
2. Display the user_code to the merchant, who visits verification_uri (or verification_uri_complete)
   and approves the request.
3. Poll oauth_access_token with grant_type 'urn:ietf:params:oauth:grant-type:device_code' and the
   device_code, waiting 'interval' seconds between attempts, until an access token is issued.

Parameters:
client_id -> your OAuth application client_id (see the doc link below).
scope -> the application-level scope, for example 'crm' or 'ultraship'.

Caveats:
- This call creates a pending device authorization on the server.  The device_code and user_code
  expire after expires_in seconds.

The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
"""

from ultracart.apis import OauthApi
from samples import api_client

# this is given to you when you create your application (see the doc link above)
client_id = "5e31ce86e17f02015a35257c47151544"
scope = "crm"

oauth_api = OauthApi(api_client())

api_response = oauth_api.oauth_device_authorize(client_id, scope)

# api_response is an OauthDeviceAuthorizationResponse object.
device_code = api_response.device_code  # keep this private, you poll oauth_access_token with it
user_code = api_response.user_code  # show this to the merchant
verification_uri = api_response.verification_uri
verification_uri_complete = api_response.verification_uri_complete  # the uri with the user code pre-filled
expires_in = api_response.expires_in  # seconds until the codes expire
interval = api_response.interval  # minimum seconds to wait between polling requests

print(f"Visit {verification_uri} and enter the code {user_code}")
print(f"Or visit {verification_uri_complete}")
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **str**| The OAuth application client_id. |
 **scope** | **str**| The application-level scope (e.g., crm, ultraship). |

### Return type

[**OauthDeviceAuthorizationResponse**](OauthDeviceAuthorizationResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauth_me**
> oauth_me()

Identify the merchant account this access token belongs to.

Returns the UltraCart merchant account that authorized your application, along with the permissions that were granted.  Call it immediately after exchanging your authorization code so you can display the connected account to your user and map it within your own system.  Any OAuth access token may call this endpoint regardless of the permissions it holds.  The granted permissions are the ones the merchant approved, which may be narrower than the permissions your application currently requests, because permissions are recorded when the merchant authorizes and do not change afterwards.  If you add a permission to your application, already connected merchants keep the permissions they originally approved until they authorize again, so read this list rather than assuming your application's configured permissions. 

### Example

* OAuth Authentication (ultraCartOauth):

```python
"""
oauth_me identifies the UltraCart merchant account that authorized your Developer Application, along
with the permissions that were granted.  Call it right after exchanging your authorization code (see
oauth_access_token.py) so you can show the connected account to your user and map it in your system.

This call takes no parameters and is read-only.

Caveats:
- This endpoint requires an OAuth access token.  Any OAuth access token may call it regardless of the
  permissions it holds.  A simple API key is not accepted, so configure your api client with the
  access token returned by oauth_access_token before calling it.
- The granted permissions are the ones the merchant approved when they authorized your application.
  They may be narrower than what your application requests today, so read this list rather than
  assuming your configured permissions.
- The SDK declares no response model for this call, so the method returns None.  The JSON body is only
  visible in the raw HTTP response.

The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
"""

from ultracart.apis import OauthApi
from samples import api_client

oauth_api = OauthApi(api_client())

oauth_api.oauth_me()

print("oauth_me call succeeded.")
```



### Parameters
This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
**410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
**429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauth_revoke**
> OauthRevokeSuccessResponse oauth_revoke(client_id, token)

Revoke this OAuth application.

Revokes the OAuth application associated with the specified client_id and token. 

### Example

* Api Key Authentication (ultraCartBrowserApiKey):
* OAuth Authentication (ultraCartOauth):
* Api Key Authentication (ultraCartSimpleApiKey):

```python
"""
This is a last feature of the UltraCart OAuth Security Implementation.
oauthRevoke is used to kill an access token.
Call this method when a customer desires to terminate using your Developer Application.

The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
"""

from ultracart.apis import OauthApi
from samples import api_client

# this is given to you when you create your application (see the doc link above)
client_id = "5e31ce86e17f02015a35257c47151544"
# this is stored by your application somewhere somehow.
access_token = "123456789012345678901234567890"

# Create OAuth API instance
oauth_api = OauthApi(api_client())

# Call the OAuth revoke method
api_response = oauth_api.oauth_revoke(client_id=client_id, access_token=access_token)

# api_response is an OauthRevokeSuccessResponse object.
print(api_response)

# Extract success status and message
successful = api_response.successful
message = api_response.message
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **str**| The OAuth application client_id. |
 **token** | **str**| The OAuth access token or refresh token that is to be revoked. |

### Return type

[**OauthRevokeSuccessResponse**](OauthRevokeSuccessResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
**500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

