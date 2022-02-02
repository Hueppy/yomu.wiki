# UserApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**userGet**](UserApi#userGet) | **GET** /User | 
[**userIdBlockDelete**](UserApi#userIdBlockDelete) | **DELETE** /User/{id}/block | 
[**userIdBlockPost**](UserApi#userIdBlockPost) | **POST** /User/{id}/block | 
[**userIdCommentGet**](UserApi#userIdCommentGet) | **GET** /User/{id}/comment | 
[**userIdFriendDelete**](UserApi#userIdFriendDelete) | **DELETE** /User/{id}/friend | 
[**userIdFriendPost**](UserApi#userIdFriendPost) | **POST** /User/{id}/friend | 
[**userIdGet**](UserApi#userIdGet) | **GET** /User/{id} | 
[**userIdPostGet**](UserApi#userIdPostGet) | **GET** /User/{id}/post | 
[**userPost**](UserApi#userPost) | **POST** /User | 


<a name="userGet"></a>
# **userGet**
> List userGet()



### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](User)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="userIdBlockDelete"></a>
# **userIdBlockDelete**
> userIdBlockDelete(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="userIdBlockPost"></a>
# **userIdBlockPost**
> userIdBlockPost(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="userIdCommentGet"></a>
# **userIdCommentGet**
> List userIdCommentGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

[**List**](Comment)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="userIdFriendDelete"></a>
# **userIdFriendDelete**
> userIdFriendDelete(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="userIdFriendPost"></a>
# **userIdFriendPost**
> userIdFriendPost(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="userIdGet"></a>
# **userIdGet**
> User userIdGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

[**User**](User)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="userIdPostGet"></a>
# **userIdPostGet**
> List userIdPostGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

[**List**](Post)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="userPost"></a>
# **userPost**
> userPost(User)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **User** | [**User**](User)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

