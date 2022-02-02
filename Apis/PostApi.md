# PostApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**postIdCommentGet**](PostApi#postIdCommentGet) | **GET** /Post/{id}/comment | 
[**postIdCommentPost**](PostApi#postIdCommentPost) | **POST** /Post/{id}/comment | 
[**postIdGet**](PostApi#postIdGet) | **GET** /Post/{id} | 
[**postIdImageGet**](PostApi#postIdImageGet) | **GET** /Post/{id}/image | 
[**postIdImagePost**](PostApi#postIdImagePost) | **POST** /Post/{id}/image | 
[**postIdRatingDelete**](PostApi#postIdRatingDelete) | **DELETE** /Post/{id}/rating | 
[**postIdRatingGet**](PostApi#postIdRatingGet) | **GET** /Post/{id}/rating | 
[**postIdRatingPost**](PostApi#postIdRatingPost) | **POST** /Post/{id}/rating | 


<a name="postIdCommentGet"></a>
# **postIdCommentGet**
> List postIdCommentGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Comment)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="postIdCommentPost"></a>
# **postIdCommentPost**
> postIdCommentPost(id, Comment)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Comment** | [**Comment**](Comment)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="postIdGet"></a>
# **postIdGet**
> Post postIdGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**Post**](Post)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="postIdImageGet"></a>
# **postIdImageGet**
> List postIdImageGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Image)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="postIdImagePost"></a>
# **postIdImagePost**
> postIdImagePost(id, file)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **file** | **File**|  | [optional] [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: Not defined

<a name="postIdRatingDelete"></a>
# **postIdRatingDelete**
> postIdRatingDelete(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="postIdRatingGet"></a>
# **postIdRatingGet**
> List postIdRatingGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](PostRating)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="postIdRatingPost"></a>
# **postIdRatingPost**
> postIdRatingPost(id, rating)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **rating** | **Integer**|  | [optional] [default to null] [enum: 0, 1]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

