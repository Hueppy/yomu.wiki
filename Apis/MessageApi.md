# MessageApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**messageGet**](MessageApi#messageGet) | **GET** /Message | 
[**messageUserIdGet**](MessageApi#messageUserIdGet) | **GET** /Message/userId | 
[**messageUserIdPost**](MessageApi#messageUserIdPost) | **POST** /Message/userId | 


<a name="messageGet"></a>
# **messageGet**
> Map messageGet()



### Parameters
This endpoint does not need any parameter.

### Return type

[**Map**](array)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="messageUserIdGet"></a>
# **messageUserIdGet**
> List messageUserIdGet(userId)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **String**|  | [optional] [default to null]

### Return type

[**List**](Message)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="messageUserIdPost"></a>
# **messageUserIdPost**
> messageUserIdPost(userId, message)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **String**|  | [optional] [default to null]
 **message** | **String**|  | [optional] [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

