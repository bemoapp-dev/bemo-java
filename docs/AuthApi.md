# AuthApi

All URIs are relative to *https://api.bemo.dev*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**login**](AuthApi.md#login) | **POST** /v1/auth/login | Log in |
| [**loginWithHttpInfo**](AuthApi.md#loginWithHttpInfo) | **POST** /v1/auth/login | Log in |
| [**refreshToken**](AuthApi.md#refreshToken) | **POST** /v1/auth/refresh | Refresh token |
| [**refreshTokenWithHttpInfo**](AuthApi.md#refreshTokenWithHttpInfo) | **POST** /v1/auth/refresh | Refresh token |
| [**signup**](AuthApi.md#signup) | **POST** /v1/auth/signup | Sign up |
| [**signupWithHttpInfo**](AuthApi.md#signupWithHttpInfo) | **POST** /v1/auth/signup | Sign up |



## login

> Signup201Response login(loginRequest)

Log in

Authenticate with email and password. Returns a session with access and refresh tokens.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.AuthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        AuthApi apiInstance = new AuthApi(defaultClient);
        LoginRequest loginRequest = new LoginRequest(); // LoginRequest | 
        try {
            Signup201Response result = apiInstance.login(loginRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthApi#login");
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
| **loginRequest** | [**LoginRequest**](LoginRequest.md)|  | |

### Return type

[**Signup201Response**](Signup201Response.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authenticated |  -  |
| **401** | Invalid credentials |  -  |

## loginWithHttpInfo

> ApiResponse<Signup201Response> loginWithHttpInfo(loginRequest)

Log in

Authenticate with email and password. Returns a session with access and refresh tokens.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.AuthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        AuthApi apiInstance = new AuthApi(defaultClient);
        LoginRequest loginRequest = new LoginRequest(); // LoginRequest | 
        try {
            ApiResponse<Signup201Response> response = apiInstance.loginWithHttpInfo(loginRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthApi#login");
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
| **loginRequest** | [**LoginRequest**](LoginRequest.md)|  | |

### Return type

ApiResponse<[**Signup201Response**](Signup201Response.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authenticated |  -  |
| **401** | Invalid credentials |  -  |


## refreshToken

> RefreshToken200Response refreshToken(refreshTokenRequest)

Refresh token

Exchange a refresh token for a new session. Use this when the access token expires.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.AuthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        AuthApi apiInstance = new AuthApi(defaultClient);
        RefreshTokenRequest refreshTokenRequest = new RefreshTokenRequest(); // RefreshTokenRequest | 
        try {
            RefreshToken200Response result = apiInstance.refreshToken(refreshTokenRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthApi#refreshToken");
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
| **refreshTokenRequest** | [**RefreshTokenRequest**](RefreshTokenRequest.md)|  | |

### Return type

[**RefreshToken200Response**](RefreshToken200Response.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Token refreshed |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |

## refreshTokenWithHttpInfo

> ApiResponse<RefreshToken200Response> refreshTokenWithHttpInfo(refreshTokenRequest)

Refresh token

Exchange a refresh token for a new session. Use this when the access token expires.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.AuthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        AuthApi apiInstance = new AuthApi(defaultClient);
        RefreshTokenRequest refreshTokenRequest = new RefreshTokenRequest(); // RefreshTokenRequest | 
        try {
            ApiResponse<RefreshToken200Response> response = apiInstance.refreshTokenWithHttpInfo(refreshTokenRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthApi#refreshToken");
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
| **refreshTokenRequest** | [**RefreshTokenRequest**](RefreshTokenRequest.md)|  | |

### Return type

ApiResponse<[**RefreshToken200Response**](RefreshToken200Response.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Token refreshed |  -  |
| **400** | Request body validation failed |  -  |
| **401** | Missing or invalid authentication token |  -  |


## signup

> Signup201Response signup(signupRequest)

Sign up

Create a new user account with email and password.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.AuthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        AuthApi apiInstance = new AuthApi(defaultClient);
        SignupRequest signupRequest = new SignupRequest(); // SignupRequest | 
        try {
            Signup201Response result = apiInstance.signup(signupRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthApi#signup");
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
| **signupRequest** | [**SignupRequest**](SignupRequest.md)|  | |

### Return type

[**Signup201Response**](Signup201Response.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Account created |  -  |
| **400** | Request body validation failed |  -  |

## signupWithHttpInfo

> ApiResponse<Signup201Response> signupWithHttpInfo(signupRequest)

Sign up

Create a new user account with email and password.

### Example

```java
// Import classes:
import dev.bemo.ApiClient;
import dev.bemo.ApiException;
import dev.bemo.ApiResponse;
import dev.bemo.Configuration;
import dev.bemo.models.*;
import dev.bemo.api.AuthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.bemo.dev");

        AuthApi apiInstance = new AuthApi(defaultClient);
        SignupRequest signupRequest = new SignupRequest(); // SignupRequest | 
        try {
            ApiResponse<Signup201Response> response = apiInstance.signupWithHttpInfo(signupRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthApi#signup");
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
| **signupRequest** | [**SignupRequest**](SignupRequest.md)|  | |

### Return type

ApiResponse<[**Signup201Response**](Signup201Response.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Account created |  -  |
| **400** | Request body validation failed |  -  |

