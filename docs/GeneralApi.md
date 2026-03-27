# GeneralApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getHealth**](GeneralApi.md#getHealth) | **GET** /health | Health check |
| [**getHealthWithHttpInfo**](GeneralApi.md#getHealthWithHttpInfo) | **GET** /health | Health check |
| [**getRoot**](GeneralApi.md#getRoot) | **GET** / | API info |
| [**getRootWithHttpInfo**](GeneralApi.md#getRootWithHttpInfo) | **GET** / | API info |



## getHealth

> GetHealth200Response getHealth()

Health check

Simple health check endpoint.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.GeneralApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        GeneralApi apiInstance = new GeneralApi(defaultClient);
        try {
            GetHealth200Response result = apiInstance.getHealth();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling GeneralApi#getHealth");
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

[**GetHealth200Response**](GetHealth200Response.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Healthy |  -  |

## getHealthWithHttpInfo

> ApiResponse<GetHealth200Response> getHealthWithHttpInfo()

Health check

Simple health check endpoint.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.GeneralApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        GeneralApi apiInstance = new GeneralApi(defaultClient);
        try {
            ApiResponse<GetHealth200Response> response = apiInstance.getHealthWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling GeneralApi#getHealth");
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

ApiResponse<[**GetHealth200Response**](GetHealth200Response.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Healthy |  -  |


## getRoot

> GetRoot200Response getRoot()

API info

Returns API name, version, and status.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.GeneralApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        GeneralApi apiInstance = new GeneralApi(defaultClient);
        try {
            GetRoot200Response result = apiInstance.getRoot();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling GeneralApi#getRoot");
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

[**GetRoot200Response**](GetRoot200Response.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | API info |  -  |

## getRootWithHttpInfo

> ApiResponse<GetRoot200Response> getRootWithHttpInfo()

API info

Returns API name, version, and status.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.GeneralApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        GeneralApi apiInstance = new GeneralApi(defaultClient);
        try {
            ApiResponse<GetRoot200Response> response = apiInstance.getRootWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling GeneralApi#getRoot");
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

ApiResponse<[**GetRoot200Response**](GetRoot200Response.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | API info |  -  |

