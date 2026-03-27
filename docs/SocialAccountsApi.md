# SocialAccountsApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**disconnectSocialAccount**](SocialAccountsApi.md#disconnectSocialAccount) | **DELETE** /v1/social-accounts/{id} | Disconnect social account |
| [**disconnectSocialAccountWithHttpInfo**](SocialAccountsApi.md#disconnectSocialAccountWithHttpInfo) | **DELETE** /v1/social-accounts/{id} | Disconnect social account |
| [**listSocialAccounts**](SocialAccountsApi.md#listSocialAccounts) | **GET** /v1/social-accounts | List social accounts |
| [**listSocialAccountsWithHttpInfo**](SocialAccountsApi.md#listSocialAccountsWithHttpInfo) | **GET** /v1/social-accounts | List social accounts |



## disconnectSocialAccount

> DisconnectSocialAccount200Response disconnectSocialAccount(id)

Disconnect social account

Soft-deletes a social account by setting it as inactive. The account can no longer be used for publishing.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.SocialAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        SocialAccountsApi apiInstance = new SocialAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            DisconnectSocialAccount200Response result = apiInstance.disconnectSocialAccount(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling SocialAccountsApi#disconnectSocialAccount");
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
| **id** | **UUID**|  | |

### Return type

[**DisconnectSocialAccount200Response**](DisconnectSocialAccount200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Disconnected |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## disconnectSocialAccountWithHttpInfo

> ApiResponse<DisconnectSocialAccount200Response> disconnectSocialAccountWithHttpInfo(id)

Disconnect social account

Soft-deletes a social account by setting it as inactive. The account can no longer be used for publishing.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.SocialAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        SocialAccountsApi apiInstance = new SocialAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<DisconnectSocialAccount200Response> response = apiInstance.disconnectSocialAccountWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling SocialAccountsApi#disconnectSocialAccount");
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
| **id** | **UUID**|  | |

### Return type

ApiResponse<[**DisconnectSocialAccount200Response**](DisconnectSocialAccount200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Disconnected |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## listSocialAccounts

> ListSocialAccounts200Response listSocialAccounts(connectedAccountId)

List social accounts

Returns all active social accounts. Optionally filter by connected account.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.SocialAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        SocialAccountsApi apiInstance = new SocialAccountsApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | Filter by connected account ID
        try {
            ListSocialAccounts200Response result = apiInstance.listSocialAccounts(connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling SocialAccountsApi#listSocialAccounts");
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
| **connectedAccountId** | **UUID**| Filter by connected account ID | [optional] |

### Return type

[**ListSocialAccounts200Response**](ListSocialAccounts200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of active social accounts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## listSocialAccountsWithHttpInfo

> ApiResponse<ListSocialAccounts200Response> listSocialAccountsWithHttpInfo(connectedAccountId)

List social accounts

Returns all active social accounts. Optionally filter by connected account.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.SocialAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        SocialAccountsApi apiInstance = new SocialAccountsApi(defaultClient);
        UUID connectedAccountId = UUID.randomUUID(); // UUID | Filter by connected account ID
        try {
            ApiResponse<ListSocialAccounts200Response> response = apiInstance.listSocialAccountsWithHttpInfo(connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling SocialAccountsApi#listSocialAccounts");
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
| **connectedAccountId** | **UUID**| Filter by connected account ID | [optional] |

### Return type

ApiResponse<[**ListSocialAccounts200Response**](ListSocialAccounts200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of active social accounts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

