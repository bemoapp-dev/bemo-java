# PostsApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createPost**](PostsApi.md#createPost) | **POST** /v1/posts | Create post |
| [**createPostWithHttpInfo**](PostsApi.md#createPostWithHttpInfo) | **POST** /v1/posts | Create post |
| [**deletePost**](PostsApi.md#deletePost) | **DELETE** /v1/posts/{id} | Delete post |
| [**deletePostWithHttpInfo**](PostsApi.md#deletePostWithHttpInfo) | **DELETE** /v1/posts/{id} | Delete post |
| [**getPost**](PostsApi.md#getPost) | **GET** /v1/posts/{id} | Get post |
| [**getPostWithHttpInfo**](PostsApi.md#getPostWithHttpInfo) | **GET** /v1/posts/{id} | Get post |
| [**listPosts**](PostsApi.md#listPosts) | **GET** /v1/posts | List posts |
| [**listPostsWithHttpInfo**](PostsApi.md#listPostsWithHttpInfo) | **GET** /v1/posts | List posts |
| [**publishPost**](PostsApi.md#publishPost) | **POST** /v1/posts/{id}/publish | Publish post now |
| [**publishPostWithHttpInfo**](PostsApi.md#publishPostWithHttpInfo) | **POST** /v1/posts/{id}/publish | Publish post now |
| [**updatePost**](PostsApi.md#updatePost) | **PUT** /v1/posts/{id} | Update post |
| [**updatePostWithHttpInfo**](PostsApi.md#updatePostWithHttpInfo) | **PUT** /v1/posts/{id} | Update post |



## createPost

> CreatePost201Response createPost(createPostRequest)

Create post

Create a new post. The post will be saved as a draft unless &#x60;scheduledFor&#x60; is provided, in which case it will be scheduled for publishing at that time.  **Platform character limits:** - Twitter: 280 characters - Instagram: 2,200 characters - Facebook: 63,206 characters - TikTok: 2,200 characters - LinkedIn: 3,000 characters 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        CreatePostRequest createPostRequest = new CreatePostRequest(); // CreatePostRequest | 
        try {
            CreatePost201Response result = apiInstance.createPost(createPostRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#createPost");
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
| **createPostRequest** | [**CreatePostRequest**](CreatePostRequest.md)|  | |

### Return type

[**CreatePost201Response**](CreatePost201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Post created |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## createPostWithHttpInfo

> ApiResponse<CreatePost201Response> createPostWithHttpInfo(createPostRequest)

Create post

Create a new post. The post will be saved as a draft unless &#x60;scheduledFor&#x60; is provided, in which case it will be scheduled for publishing at that time.  **Platform character limits:** - Twitter: 280 characters - Instagram: 2,200 characters - Facebook: 63,206 characters - TikTok: 2,200 characters - LinkedIn: 3,000 characters 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        CreatePostRequest createPostRequest = new CreatePostRequest(); // CreatePostRequest | 
        try {
            ApiResponse<CreatePost201Response> response = apiInstance.createPostWithHttpInfo(createPostRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#createPost");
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
| **createPostRequest** | [**CreatePostRequest**](CreatePostRequest.md)|  | |

### Return type

ApiResponse<[**CreatePost201Response**](CreatePost201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Post created |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## deletePost

> DeletePost200Response deletePost(id)

Delete post

Permanently delete a post.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            DeletePost200Response result = apiInstance.deletePost(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#deletePost");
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

[**DeletePost200Response**](DeletePost200Response.md)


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

## deletePostWithHttpInfo

> ApiResponse<DeletePost200Response> deletePostWithHttpInfo(id)

Delete post

Permanently delete a post.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<DeletePost200Response> response = apiInstance.deletePostWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#deletePost");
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

ApiResponse<[**DeletePost200Response**](DeletePost200Response.md)>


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


## getPost

> CreatePost201Response getPost(id)

Get post

Returns a single post with full details including per-platform publishing status.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            CreatePost201Response result = apiInstance.getPost(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#getPost");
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

[**CreatePost201Response**](CreatePost201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Post details |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## getPostWithHttpInfo

> ApiResponse<CreatePost201Response> getPostWithHttpInfo(id)

Get post

Returns a single post with full details including per-platform publishing status.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<CreatePost201Response> response = apiInstance.getPostWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#getPost");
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

ApiResponse<[**CreatePost201Response**](CreatePost201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Post details |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## listPosts

> ListPosts200Response listPosts(page, limit, status, connectedAccountId)

List posts

Returns a paginated list of posts, ordered by creation date (newest first). Supports filtering by status and connected account.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        Integer page = 1; // Integer | Page number (1-based)
        Integer limit = 20; // Integer | Results per page
        PostStatus status = PostStatus.fromValue("draft"); // PostStatus | Filter by post status
        UUID connectedAccountId = UUID.randomUUID(); // UUID | Filter by connected account
        try {
            ListPosts200Response result = apiInstance.listPosts(page, limit, status, connectedAccountId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#listPosts");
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
| **status** | [**PostStatus**](.md)| Filter by post status | [optional] [enum: draft, scheduled, publishing, published, partial, failed] |
| **connectedAccountId** | **UUID**| Filter by connected account | [optional] |

### Return type

[**ListPosts200Response**](ListPosts200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated list of posts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## listPostsWithHttpInfo

> ApiResponse<ListPosts200Response> listPostsWithHttpInfo(page, limit, status, connectedAccountId)

List posts

Returns a paginated list of posts, ordered by creation date (newest first). Supports filtering by status and connected account.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        Integer page = 1; // Integer | Page number (1-based)
        Integer limit = 20; // Integer | Results per page
        PostStatus status = PostStatus.fromValue("draft"); // PostStatus | Filter by post status
        UUID connectedAccountId = UUID.randomUUID(); // UUID | Filter by connected account
        try {
            ApiResponse<ListPosts200Response> response = apiInstance.listPostsWithHttpInfo(page, limit, status, connectedAccountId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#listPosts");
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
| **status** | [**PostStatus**](.md)| Filter by post status | [optional] [enum: draft, scheduled, publishing, published, partial, failed] |
| **connectedAccountId** | **UUID**| Filter by connected account | [optional] |

### Return type

ApiResponse<[**ListPosts200Response**](ListPosts200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated list of posts |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## publishPost

> PublishPost200Response publishPost(id)

Publish post now

Immediately queue a draft post for publishing. The post must be in &#x60;draft&#x60; status. Sets the scheduled time to now and enqueues the post for processing. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            PublishPost200Response result = apiInstance.publishPost(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#publishPost");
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

[**PublishPost200Response**](PublishPost200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Queued for publishing |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Post not found or not in draft status |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## publishPostWithHttpInfo

> ApiResponse<PublishPost200Response> publishPostWithHttpInfo(id)

Publish post now

Immediately queue a draft post for publishing. The post must be in &#x60;draft&#x60; status. Sets the scheduled time to now and enqueues the post for processing. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        try {
            ApiResponse<PublishPost200Response> response = apiInstance.publishPostWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#publishPost");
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

ApiResponse<[**PublishPost200Response**](PublishPost200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Queued for publishing |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Post not found or not in draft status |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |


## updatePost

> CreatePost201Response updatePost(id, updatePostRequest)

Update post

Update a post&#39;s content, media, target accounts, or schedule. Only posts in &#x60;draft&#x60; or &#x60;scheduled&#x60; status can be updated. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        UpdatePostRequest updatePostRequest = new UpdatePostRequest(); // UpdatePostRequest | 
        try {
            CreatePost201Response result = apiInstance.updatePost(id, updatePostRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#updatePost");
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
| **updatePostRequest** | [**UpdatePostRequest**](UpdatePostRequest.md)|  | |

### Return type

[**CreatePost201Response**](CreatePost201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Updated |  -  |
| **400** | Post cannot be updated (not in draft/scheduled status) or validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

## updatePostWithHttpInfo

> ApiResponse<CreatePost201Response> updatePostWithHttpInfo(id, updatePostRequest)

Update post

Update a post&#39;s content, media, target accounts, or schedule. Only posts in &#x60;draft&#x60; or &#x60;scheduled&#x60; status can be updated. 

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.auth.*;
import dev.bemo.models.*;
import dev.bemo.api.PostsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        PostsApi apiInstance = new PostsApi(defaultClient);
        UUID id = UUID.randomUUID(); // UUID | 
        UpdatePostRequest updatePostRequest = new UpdatePostRequest(); // UpdatePostRequest | 
        try {
            ApiResponse<CreatePost201Response> response = apiInstance.updatePostWithHttpInfo(id, updatePostRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PostsApi#updatePost");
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
| **updatePostRequest** | [**UpdatePostRequest**](UpdatePostRequest.md)|  | |

### Return type

ApiResponse<[**CreatePost201Response**](CreatePost201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Updated |  -  |
| **400** | Post cannot be updated (not in draft/scheduled status) or validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |
| **404** | Resource not found |  -  |
| **429** | Rate limit exceeded |  * Retry-After - Seconds until the rate limit resets <br>  * X-RateLimit-Limit -  <br>  * X-RateLimit-Remaining -  <br>  |

