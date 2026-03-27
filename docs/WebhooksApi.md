# WebhooksApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createWebhook**](WebhooksApi.md#createWebhook) | **POST** /v1/webhooks | Create webhook |
| [**createWebhookWithHttpInfo**](WebhooksApi.md#createWebhookWithHttpInfo) | **POST** /v1/webhooks | Create webhook |
| [**deleteWebhook**](WebhooksApi.md#deleteWebhook) | **DELETE** /v1/webhooks/{id} | Delete webhook |
| [**deleteWebhookWithHttpInfo**](WebhooksApi.md#deleteWebhookWithHttpInfo) | **DELETE** /v1/webhooks/{id} | Delete webhook |
| [**listWebhooks**](WebhooksApi.md#listWebhooks) | **GET** /v1/webhooks | List webhooks |
| [**listWebhooksWithHttpInfo**](WebhooksApi.md#listWebhooksWithHttpInfo) | **GET** /v1/webhooks | List webhooks |



## createWebhook

> CreateWebhook201Response createWebhook(createWebhookRequest)

Create webhook

Create a new webhook subscription. The signing secret is returned **only once** in the response. Store it securely to verify webhook signatures.  **Available events:** - &#x60;post.published&#x60; - A post was successfully published to all platforms - &#x60;post.failed&#x60; - A post failed to publish to any platform - &#x60;post.partial&#x60; - A post published to some platforms but not all - &#x60;social_account.connected&#x60; - A new social account was connected - &#x60;social_account.disconnected&#x60; - A social account was disconnected - &#x60;social_account.token_refreshed&#x60; - A social account&#39;s OAuth token was refreshed  **Webhook delivery:** Payloads are signed with HMAC-SHA256 using your webhook secret. Verify the &#x60;X-Bemo-Signature&#x60; header to ensure authenticity. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.WebhooksApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        CreateWebhookRequest createWebhookRequest = new CreateWebhookRequest(); // CreateWebhookRequest | 
        try {
            CreateWebhook201Response result = apiInstance.createWebhook(createWebhookRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#createWebhook");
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
| **createWebhookRequest** | [**CreateWebhookRequest**](CreateWebhookRequest.md)|  | |

### Return type

[**CreateWebhook201Response**](CreateWebhook201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Webhook created (includes signing secret) |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## createWebhookWithHttpInfo

> ApiResponse<CreateWebhook201Response> createWebhookWithHttpInfo(createWebhookRequest)

Create webhook

Create a new webhook subscription. The signing secret is returned **only once** in the response. Store it securely to verify webhook signatures.  **Available events:** - &#x60;post.published&#x60; - A post was successfully published to all platforms - &#x60;post.failed&#x60; - A post failed to publish to any platform - &#x60;post.partial&#x60; - A post published to some platforms but not all - &#x60;social_account.connected&#x60; - A new social account was connected - &#x60;social_account.disconnected&#x60; - A social account was disconnected - &#x60;social_account.token_refreshed&#x60; - A social account&#39;s OAuth token was refreshed  **Webhook delivery:** Payloads are signed with HMAC-SHA256 using your webhook secret. Verify the &#x60;X-Bemo-Signature&#x60; header to ensure authenticity. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.WebhooksApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        CreateWebhookRequest createWebhookRequest = new CreateWebhookRequest(); // CreateWebhookRequest | 
        try {
            ApiResponse<CreateWebhook201Response> response = apiInstance.createWebhookWithHttpInfo(createWebhookRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#createWebhook");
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
| **createWebhookRequest** | [**CreateWebhookRequest**](CreateWebhookRequest.md)|  | |

### Return type

ApiResponse<[**CreateWebhook201Response**](CreateWebhook201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Webhook created (includes signing secret) |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## deleteWebhook

> DeleteWebhook200Response deleteWebhook(id)

Delete webhook

Permanently delete a webhook. No further events will be delivered to this URL.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.WebhooksApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            DeleteWebhook200Response result = apiInstance.deleteWebhook(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#deleteWebhook");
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

[**DeleteWebhook200Response**](DeleteWebhook200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## deleteWebhookWithHttpInfo

> ApiResponse<DeleteWebhook200Response> deleteWebhookWithHttpInfo(id)

Delete webhook

Permanently delete a webhook. No further events will be delivered to this URL.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.WebhooksApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<DeleteWebhook200Response> response = apiInstance.deleteWebhookWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#deleteWebhook");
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

ApiResponse<[**DeleteWebhook200Response**](DeleteWebhook200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## listWebhooks

> ListWebhooks200Response listWebhooks()

List webhooks

Returns all webhooks for the authenticated user. The signing secret is not included (only shown at creation).

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.WebhooksApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            ListWebhooks200Response result = apiInstance.listWebhooks();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#listWebhooks");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ListWebhooks200Response**](ListWebhooks200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of webhooks |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## listWebhooksWithHttpInfo

> ApiResponse<ListWebhooks200Response> listWebhooksWithHttpInfo()

List webhooks

Returns all webhooks for the authenticated user. The signing secret is not included (only shown at creation).

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.WebhooksApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            ApiResponse<ListWebhooks200Response> response = apiInstance.listWebhooksWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#listWebhooks");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

ApiResponse<[**ListWebhooks200Response**](ListWebhooks200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of webhooks |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

