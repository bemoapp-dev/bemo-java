# ConnectApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**connectFacebook**](ConnectApi.md#connectFacebook) | **GET** /v1/connect/facebook | Connect Facebook |
| [**connectFacebookWithHttpInfo**](ConnectApi.md#connectFacebookWithHttpInfo) | **GET** /v1/connect/facebook | Connect Facebook |
| [**connectInstagram**](ConnectApi.md#connectInstagram) | **GET** /v1/connect/instagram | Connect Instagram |
| [**connectInstagramWithHttpInfo**](ConnectApi.md#connectInstagramWithHttpInfo) | **GET** /v1/connect/instagram | Connect Instagram |
| [**connectLinkedin**](ConnectApi.md#connectLinkedin) | **GET** /v1/connect/linkedin | Connect LinkedIn |
| [**connectLinkedinWithHttpInfo**](ConnectApi.md#connectLinkedinWithHttpInfo) | **GET** /v1/connect/linkedin | Connect LinkedIn |
| [**connectTiktok**](ConnectApi.md#connectTiktok) | **GET** /v1/connect/tiktok | Connect TikTok |
| [**connectTiktokWithHttpInfo**](ConnectApi.md#connectTiktokWithHttpInfo) | **GET** /v1/connect/tiktok | Connect TikTok |
| [**connectTwitter**](ConnectApi.md#connectTwitter) | **GET** /v1/connect/twitter | Connect Twitter/X |
| [**connectTwitterWithHttpInfo**](ConnectApi.md#connectTwitterWithHttpInfo) | **GET** /v1/connect/twitter | Connect Twitter/X |
| [**facebookCallback**](ConnectApi.md#facebookCallback) | **GET** /v1/connect/facebook/callback | Facebook OAuth callback |
| [**facebookCallbackWithHttpInfo**](ConnectApi.md#facebookCallbackWithHttpInfo) | **GET** /v1/connect/facebook/callback | Facebook OAuth callback |
| [**instagramCallback**](ConnectApi.md#instagramCallback) | **GET** /v1/connect/instagram/callback | Instagram OAuth callback |
| [**instagramCallbackWithHttpInfo**](ConnectApi.md#instagramCallbackWithHttpInfo) | **GET** /v1/connect/instagram/callback | Instagram OAuth callback |
| [**linkedinCallback**](ConnectApi.md#linkedinCallback) | **GET** /v1/connect/linkedin/callback | LinkedIn OAuth callback |
| [**linkedinCallbackWithHttpInfo**](ConnectApi.md#linkedinCallbackWithHttpInfo) | **GET** /v1/connect/linkedin/callback | LinkedIn OAuth callback |
| [**tiktokCallback**](ConnectApi.md#tiktokCallback) | **GET** /v1/connect/tiktok/callback | TikTok OAuth callback |
| [**tiktokCallbackWithHttpInfo**](ConnectApi.md#tiktokCallbackWithHttpInfo) | **GET** /v1/connect/tiktok/callback | TikTok OAuth callback |
| [**twitterCallback**](ConnectApi.md#twitterCallback) | **GET** /v1/connect/twitter/callback | Twitter OAuth callback |
| [**twitterCallbackWithHttpInfo**](ConnectApi.md#twitterCallbackWithHttpInfo) | **GET** /v1/connect/twitter/callback | Twitter OAuth callback |



## connectFacebook

> ConnectInstagram200Response connectFacebook(connectedAccountId)

Connect Facebook

Initiates the Facebook OAuth flow. Returns an authorization URL. Connects a Facebook Page (not personal profile) for publishing.  **Scopes requested:** &#x60;pages_show_list,pages_read_engagement,pages_manage_posts,pages_manage_metadata,business_management&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ConnectInstagram200Response result = apiInstance.connectFacebook(connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectFacebook");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

[**ConnectInstagram200Response**](ConnectInstagram200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |

## connectFacebookWithHttpInfo

> ApiResponse<ConnectInstagram200Response> connectFacebookWithHttpInfo(connectedAccountId)

Connect Facebook

Initiates the Facebook OAuth flow. Returns an authorization URL. Connects a Facebook Page (not personal profile) for publishing.  **Scopes requested:** &#x60;pages_show_list,pages_read_engagement,pages_manage_posts,pages_manage_metadata,business_management&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<ConnectInstagram200Response> response = apiInstance.connectFacebookWithHttpInfo(connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectFacebook");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

ApiResponse<[**ConnectInstagram200Response**](ConnectInstagram200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |


## connectInstagram

> ConnectInstagram200Response connectInstagram(connectedAccountId)

Connect Instagram

Initiates the Instagram OAuth flow via Facebook. Returns an authorization URL. The user must have an Instagram Business or Creator account linked to a Facebook Page.  **Scopes requested:** &#x60;instagram_basic,instagram_content_publish,instagram_manage_comments,pages_show_list,pages_read_engagement,business_management&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ConnectInstagram200Response result = apiInstance.connectInstagram(connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectInstagram");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

[**ConnectInstagram200Response**](ConnectInstagram200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |

## connectInstagramWithHttpInfo

> ApiResponse<ConnectInstagram200Response> connectInstagramWithHttpInfo(connectedAccountId)

Connect Instagram

Initiates the Instagram OAuth flow via Facebook. Returns an authorization URL. The user must have an Instagram Business or Creator account linked to a Facebook Page.  **Scopes requested:** &#x60;instagram_basic,instagram_content_publish,instagram_manage_comments,pages_show_list,pages_read_engagement,business_management&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<ConnectInstagram200Response> response = apiInstance.connectInstagramWithHttpInfo(connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectInstagram");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

ApiResponse<[**ConnectInstagram200Response**](ConnectInstagram200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |


## connectLinkedin

> ConnectInstagram200Response connectLinkedin(connectedAccountId)

Connect LinkedIn

Initiates the LinkedIn OAuth 2.0 flow. Returns an authorization URL.  **Scopes requested:** &#x60;openid profile email w_member_social&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ConnectInstagram200Response result = apiInstance.connectLinkedin(connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectLinkedin");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

[**ConnectInstagram200Response**](ConnectInstagram200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |

## connectLinkedinWithHttpInfo

> ApiResponse<ConnectInstagram200Response> connectLinkedinWithHttpInfo(connectedAccountId)

Connect LinkedIn

Initiates the LinkedIn OAuth 2.0 flow. Returns an authorization URL.  **Scopes requested:** &#x60;openid profile email w_member_social&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<ConnectInstagram200Response> response = apiInstance.connectLinkedinWithHttpInfo(connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectLinkedin");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

ApiResponse<[**ConnectInstagram200Response**](ConnectInstagram200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |


## connectTiktok

> ConnectInstagram200Response connectTiktok(connectedAccountId)

Connect TikTok

Initiates the TikTok OAuth flow. Returns an authorization URL.  **Scopes requested:** &#x60;user.info.basic,video.publish,video.upload&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ConnectInstagram200Response result = apiInstance.connectTiktok(connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectTiktok");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

[**ConnectInstagram200Response**](ConnectInstagram200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |

## connectTiktokWithHttpInfo

> ApiResponse<ConnectInstagram200Response> connectTiktokWithHttpInfo(connectedAccountId)

Connect TikTok

Initiates the TikTok OAuth flow. Returns an authorization URL.  **Scopes requested:** &#x60;user.info.basic,video.publish,video.upload&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<ConnectInstagram200Response> response = apiInstance.connectTiktokWithHttpInfo(connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectTiktok");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**|  | |

### Return type

ApiResponse<[**ConnectInstagram200Response**](ConnectInstagram200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |


## connectTwitter

> ConnectTwitter200Response connectTwitter(connectedAccountId)

Connect Twitter/X

Initiates the Twitter OAuth 2.0 PKCE flow. Returns an authorization URL to redirect the user to Twitter for authentication. Requires a connected account to link the Twitter account to.  **Scopes requested:** &#x60;tweet.read tweet.write users.read offline.access media.write&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | Connected account to link this Twitter account to
        try {
            ConnectTwitter200Response result = apiInstance.connectTwitter(connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectTwitter");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**| Connected account to link this Twitter account to | |

### Return type

[**ConnectTwitter200Response**](ConnectTwitter200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |

## connectTwitterWithHttpInfo

> ApiResponse<ConnectTwitter200Response> connectTwitterWithHttpInfo(connectedAccountId)

Connect Twitter/X

Initiates the Twitter OAuth 2.0 PKCE flow. Returns an authorization URL to redirect the user to Twitter for authentication. Requires a connected account to link the Twitter account to.  **Scopes requested:** &#x60;tweet.read tweet.write users.read offline.access media.write&#x60; 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | Connected account to link this Twitter account to
        try {
            ApiResponse<ConnectTwitter200Response> response = apiInstance.connectTwitterWithHttpInfo(connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#connectTwitter");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectedAccountId** | **UUID**| Connected account to link this Twitter account to | |

### Return type

ApiResponse<[**ConnectTwitter200Response**](ConnectTwitter200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authorization URL |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |


## facebookCallback

> void facebookCallback(code, state, error)

Facebook OAuth callback

Handles the OAuth callback from Facebook. Exchanges for a long-lived user token, fetches the user&#39;s Pages, and saves the first page with its page-level access token.  **This endpoint is called by Facebook, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            apiInstance.facebookCallback(code, state, error);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#facebookCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


null (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |

## facebookCallbackWithHttpInfo

> ApiResponse<Void> facebookCallbackWithHttpInfo(code, state, error)

Facebook OAuth callback

Handles the OAuth callback from Facebook. Exchanges for a long-lived user token, fetches the user&#39;s Pages, and saves the first page with its page-level access token.  **This endpoint is called by Facebook, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            ApiResponse<Void> response = apiInstance.facebookCallbackWithHttpInfo(code, state, error);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#facebookCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


ApiResponse<Void>

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |


## instagramCallback

> void instagramCallback(code, state, error)

Instagram OAuth callback

Handles the OAuth callback from Instagram/Facebook. Exchanges the code for a long-lived token (60 days), finds the user&#39;s Instagram Business Account, and saves it.  **This endpoint is called by Facebook, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            apiInstance.instagramCallback(code, state, error);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#instagramCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


null (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |

## instagramCallbackWithHttpInfo

> ApiResponse<Void> instagramCallbackWithHttpInfo(code, state, error)

Instagram OAuth callback

Handles the OAuth callback from Instagram/Facebook. Exchanges the code for a long-lived token (60 days), finds the user&#39;s Instagram Business Account, and saves it.  **This endpoint is called by Facebook, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            ApiResponse<Void> response = apiInstance.instagramCallbackWithHttpInfo(code, state, error);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#instagramCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


ApiResponse<Void>

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |


## linkedinCallback

> void linkedinCallback(code, state, error)

LinkedIn OAuth callback

Handles the OAuth callback from LinkedIn. Exchanges the code for tokens, fetches the user profile via OpenID Connect, and saves the social account.  **This endpoint is called by LinkedIn, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            apiInstance.linkedinCallback(code, state, error);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#linkedinCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


null (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |

## linkedinCallbackWithHttpInfo

> ApiResponse<Void> linkedinCallbackWithHttpInfo(code, state, error)

LinkedIn OAuth callback

Handles the OAuth callback from LinkedIn. Exchanges the code for tokens, fetches the user profile via OpenID Connect, and saves the social account.  **This endpoint is called by LinkedIn, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            ApiResponse<Void> response = apiInstance.linkedinCallbackWithHttpInfo(code, state, error);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#linkedinCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


ApiResponse<Void>

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |


## tiktokCallback

> void tiktokCallback(code, state, error)

TikTok OAuth callback

Handles the OAuth callback from TikTok. Exchanges the code for tokens, fetches the user profile, and saves the social account.  **This endpoint is called by TikTok, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            apiInstance.tiktokCallback(code, state, error);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#tiktokCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


null (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |

## tiktokCallbackWithHttpInfo

> ApiResponse<Void> tiktokCallbackWithHttpInfo(code, state, error)

TikTok OAuth callback

Handles the OAuth callback from TikTok. Exchanges the code for tokens, fetches the user profile, and saves the social account.  **This endpoint is called by TikTok, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            ApiResponse<Void> response = apiInstance.tiktokCallbackWithHttpInfo(code, state, error);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#tiktokCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


ApiResponse<Void>

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard |  -  |


## twitterCallback

> void twitterCallback(code, state, error)

Twitter OAuth callback

Handles the OAuth callback from Twitter. Exchanges the authorization code for tokens, fetches the user profile, and saves the social account. Redirects to the dashboard on completion.  **This endpoint is called by Twitter, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            apiInstance.twitterCallback(code, state, error);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#twitterCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


null (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard with success or error query params |  -  |

## twitterCallbackWithHttpInfo

> ApiResponse<Void> twitterCallbackWithHttpInfo(code, state, error)

Twitter OAuth callback

Handles the OAuth callback from Twitter. Exchanges the authorization code for tokens, fetches the user profile, and saves the social account. Redirects to the dashboard on completion.  **This endpoint is called by Twitter, not by your application directly.** 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.ConnectApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        ConnectApi apiInstance = new ConnectApi(defaultClient);
        String code = "code_example"; // String | 
        String state = "state_example"; // String | 
        String error = "error_example"; // String | 
        try {
            ApiResponse<Void> response = apiInstance.twitterCallbackWithHttpInfo(code, state, error);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectApi#twitterCallback");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **code** | **String**|  | |
| **state** | **String**|  | |
| **error** | **String**|  | [optional] |

### Return type


ApiResponse<Void>

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | Redirects to dashboard with success or error query params |  -  |

