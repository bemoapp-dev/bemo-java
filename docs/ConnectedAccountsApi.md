# ConnectedAccountsApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createConnectedAccount**](ConnectedAccountsApi.md#createConnectedAccount) | **POST** /v1/connected-accounts | Create connected account |
| [**createConnectedAccountWithHttpInfo**](ConnectedAccountsApi.md#createConnectedAccountWithHttpInfo) | **POST** /v1/connected-accounts | Create connected account |
| [**deleteConnectedAccount**](ConnectedAccountsApi.md#deleteConnectedAccount) | **DELETE** /v1/connected-accounts/{id} | Delete connected account |
| [**deleteConnectedAccountWithHttpInfo**](ConnectedAccountsApi.md#deleteConnectedAccountWithHttpInfo) | **DELETE** /v1/connected-accounts/{id} | Delete connected account |
| [**getConnectedAccount**](ConnectedAccountsApi.md#getConnectedAccount) | **GET** /v1/connected-accounts/{id} | Get connected account |
| [**getConnectedAccountWithHttpInfo**](ConnectedAccountsApi.md#getConnectedAccountWithHttpInfo) | **GET** /v1/connected-accounts/{id} | Get connected account |
| [**listConnectedAccounts**](ConnectedAccountsApi.md#listConnectedAccounts) | **GET** /v1/connected-accounts | List connected accounts |
| [**listConnectedAccountsWithHttpInfo**](ConnectedAccountsApi.md#listConnectedAccountsWithHttpInfo) | **GET** /v1/connected-accounts | List connected accounts |
| [**updateConnectedAccount**](ConnectedAccountsApi.md#updateConnectedAccount) | **PUT** /v1/connected-accounts/{id} | Update connected account |
| [**updateConnectedAccountWithHttpInfo**](ConnectedAccountsApi.md#updateConnectedAccountWithHttpInfo) | **PUT** /v1/connected-accounts/{id} | Update connected account |



## createConnectedAccount

> CreateConnectedAccount201Response createConnectedAccount(createConnectedAccountRequest)

Create connected account

Create a new connected account. Connected accounts are containers that group social accounts together. The &#x60;external_id&#x60; must be unique per user. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        CreateConnectedAccountRequest createConnectedAccountRequest = new CreateConnectedAccountRequest(); // CreateConnectedAccountRequest | 
        try {
            CreateConnectedAccount201Response result = apiInstance.createConnectedAccount(createConnectedAccountRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#createConnectedAccount");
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
| **createConnectedAccountRequest** | [**CreateConnectedAccountRequest**](CreateConnectedAccountRequest.md)|  | |

### Return type

[**CreateConnectedAccount201Response**](CreateConnectedAccount201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Connected account created |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **409** | Duplicate external_id |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## createConnectedAccountWithHttpInfo

> ApiResponse<CreateConnectedAccount201Response> createConnectedAccountWithHttpInfo(createConnectedAccountRequest)

Create connected account

Create a new connected account. Connected accounts are containers that group social accounts together. The &#x60;external_id&#x60; must be unique per user. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        CreateConnectedAccountRequest createConnectedAccountRequest = new CreateConnectedAccountRequest(); // CreateConnectedAccountRequest | 
        try {
            ApiResponse<CreateConnectedAccount201Response> response = apiInstance.createConnectedAccountWithHttpInfo(createConnectedAccountRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#createConnectedAccount");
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
| **createConnectedAccountRequest** | [**CreateConnectedAccountRequest**](CreateConnectedAccountRequest.md)|  | |

### Return type

ApiResponse<[**CreateConnectedAccount201Response**](CreateConnectedAccount201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Connected account created |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **409** | Duplicate external_id |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## deleteConnectedAccount

> DeleteConnectedAccount200Response deleteConnectedAccount(id)

Delete connected account

Delete a connected account and deactivate all its social accounts.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            DeleteConnectedAccount200Response result = apiInstance.deleteConnectedAccount(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#deleteConnectedAccount");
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

[**DeleteConnectedAccount200Response**](DeleteConnectedAccount200Response.md)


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

## deleteConnectedAccountWithHttpInfo

> ApiResponse<DeleteConnectedAccount200Response> deleteConnectedAccountWithHttpInfo(id)

Delete connected account

Delete a connected account and deactivate all its social accounts.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<DeleteConnectedAccount200Response> response = apiInstance.deleteConnectedAccountWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#deleteConnectedAccount");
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

ApiResponse<[**DeleteConnectedAccount200Response**](DeleteConnectedAccount200Response.md)>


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


## getConnectedAccount

> GetConnectedAccount200Response getConnectedAccount(id)

Get connected account

Returns a single connected account with its linked social accounts.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            GetConnectedAccount200Response result = apiInstance.getConnectedAccount(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#getConnectedAccount");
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

[**GetConnectedAccount200Response**](GetConnectedAccount200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Connected account with social accounts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## getConnectedAccountWithHttpInfo

> ApiResponse<GetConnectedAccount200Response> getConnectedAccountWithHttpInfo(id)

Get connected account

Returns a single connected account with its linked social accounts.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<GetConnectedAccount200Response> response = apiInstance.getConnectedAccountWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#getConnectedAccount");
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

ApiResponse<[**GetConnectedAccount200Response**](GetConnectedAccount200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Connected account with social accounts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## listConnectedAccounts

> ListConnectedAccounts200Response listConnectedAccounts(page, limit)

List connected accounts

Returns a paginated list of connected accounts for the authenticated user.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        Integer page = 1; // Integer | Page number (1-based)
        Integer limit = 20; // Integer | Results per page
        try {
            ListConnectedAccounts200Response result = apiInstance.listConnectedAccounts(page, limit);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#listConnectedAccounts");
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
| **page** | **Integer**| Page number (1-based) | [optional] [default to 1] |
| **limit** | **Integer**| Results per page | [optional] [default to 20] |

### Return type

[**ListConnectedAccounts200Response**](ListConnectedAccounts200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated list of connected accounts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## listConnectedAccountsWithHttpInfo

> ApiResponse<ListConnectedAccounts200Response> listConnectedAccountsWithHttpInfo(page, limit)

List connected accounts

Returns a paginated list of connected accounts for the authenticated user.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        Integer page = 1; // Integer | Page number (1-based)
        Integer limit = 20; // Integer | Results per page
        try {
            ApiResponse<ListConnectedAccounts200Response> response = apiInstance.listConnectedAccountsWithHttpInfo(page, limit);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#listConnectedAccounts");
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
| **page** | **Integer**| Page number (1-based) | [optional] [default to 1] |
| **limit** | **Integer**| Results per page | [optional] [default to 20] |

### Return type

ApiResponse<[**ListConnectedAccounts200Response**](ListConnectedAccounts200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated list of connected accounts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## updateConnectedAccount

> CreateConnectedAccount201Response updateConnectedAccount(id, updateConnectedAccountRequest)

Update connected account

Update the label or metadata of a connected account.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        UpdateConnectedAccountRequest updateConnectedAccountRequest = new UpdateConnectedAccountRequest(); // UpdateConnectedAccountRequest | 
        try {
            CreateConnectedAccount201Response result = apiInstance.updateConnectedAccount(id, updateConnectedAccountRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#updateConnectedAccount");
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
| **updateConnectedAccountRequest** | [**UpdateConnectedAccountRequest**](UpdateConnectedAccountRequest.md)|  | |

### Return type

[**CreateConnectedAccount201Response**](CreateConnectedAccount201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Updated |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## updateConnectedAccountWithHttpInfo

> ApiResponse<CreateConnectedAccount201Response> updateConnectedAccountWithHttpInfo(id, updateConnectedAccountRequest)

Update connected account

Update the label or metadata of a connected account.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.ConnectedAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        ConnectedAccountsApi apiInstance = new ConnectedAccountsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        UpdateConnectedAccountRequest updateConnectedAccountRequest = new UpdateConnectedAccountRequest(); // UpdateConnectedAccountRequest | 
        try {
            ApiResponse<CreateConnectedAccount201Response> response = apiInstance.updateConnectedAccountWithHttpInfo(id, updateConnectedAccountRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ConnectedAccountsApi#updateConnectedAccount");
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
| **updateConnectedAccountRequest** | [**UpdateConnectedAccountRequest**](UpdateConnectedAccountRequest.md)|  | |

### Return type

ApiResponse<[**CreateConnectedAccount201Response**](CreateConnectedAccount201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Updated |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

