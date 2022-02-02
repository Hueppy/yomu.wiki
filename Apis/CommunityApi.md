# CommunityApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**communityGet**](CommunityApi#communityGet) | **GET** /Community | 
[**communityIdDelete**](CommunityApi#communityIdDelete) | **DELETE** /Community/{id} | 
[**communityIdGet**](CommunityApi#communityIdGet) | **GET** /Community/{id} | 
[**communityIdPatch**](CommunityApi#communityIdPatch) | **PATCH** /Community/{id} | 
[**communityIdPostGet**](CommunityApi#communityIdPostGet) | **GET** /Community/{id}/post | 
[**communityIdPostPost**](CommunityApi#communityIdPostPost) | **POST** /Community/{id}/post | 
[**communityIdUserGet**](CommunityApi#communityIdUserGet) | **GET** /Community/{id}/user | 
[**communityIdUserPost**](CommunityApi#communityIdUserPost) | **POST** /Community/{id}/user | 
[**communityIdUserUserIdPatch**](CommunityApi#communityIdUserUserIdPatch) | **PATCH** /Community/{id}/user/{userId} | 
[**communityPost**](CommunityApi#communityPost) | **POST** /Community | 


<a name="communityGet"></a>
# **communityGet**
> List communityGet()



### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Community)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="communityIdDelete"></a>
# **communityIdDelete**
> communityIdDelete(id)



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

<a name="communityIdGet"></a>
# **communityIdGet**
> Community communityIdGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

[**Community**](Community)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="communityIdPatch"></a>
# **communityIdPatch**
> communityIdPatch(id, Community)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]
 **Community** | [**Community**](Community)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="communityIdPostGet"></a>
# **communityIdPostGet**
> List communityIdPostGet(id)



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

<a name="communityIdPostPost"></a>
# **communityIdPostPost**
> communityIdPostPost(id, Post)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]
 **Post** | [**Post**](Post)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="communityIdUserGet"></a>
# **communityIdUserGet**
> List communityIdUserGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]

### Return type

[**List**](UserCommunity)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="communityIdUserPost"></a>
# **communityIdUserPost**
> communityIdUserPost(id)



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

<a name="communityIdUserUserIdPatch"></a>
# **communityIdUserUserIdPatch**
> communityIdUserUserIdPatch(id, userId, role)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  | [default to null]
 **userId** | **String**|  | [default to null]
 **role** | **Integer**|  | [optional] [default to null] [enum: 0, 1, 2]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="communityPost"></a>
# **communityPost**
> communityPost(Community)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Community** | [**Community**](Community)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

