# ReportApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**reportGet**](ReportApi#reportGet) | **GET** /Report | 
[**reportIdCommentGet**](ReportApi#reportIdCommentGet) | **GET** /Report/{id}/comment | 
[**reportIdDelete**](ReportApi#reportIdDelete) | **DELETE** /Report/{id} | 
[**reportIdPostGet**](ReportApi#reportIdPostGet) | **GET** /Report/{id}/post | 
[**reportIdUserGet**](ReportApi#reportIdUserGet) | **GET** /Report/{id}/user | 
[**reportPost**](ReportApi#reportPost) | **POST** /Report | 


<a name="reportGet"></a>
# **reportGet**
> List reportGet()



### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Report)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="reportIdCommentGet"></a>
# **reportIdCommentGet**
> List reportIdCommentGet(id)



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

<a name="reportIdDelete"></a>
# **reportIdDelete**
> reportIdDelete(id)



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

<a name="reportIdPostGet"></a>
# **reportIdPostGet**
> List reportIdPostGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Post)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="reportIdUserGet"></a>
# **reportIdUserGet**
> List reportIdUserGet(id)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](User)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="reportPost"></a>
# **reportPost**
> Integer reportPost(Report)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Report** | [**Report**](Report)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

