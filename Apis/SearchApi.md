# SearchApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**searchCommunityGet**](SearchApi#searchCommunityGet) | **GET** /Search/community | 
[**searchPostGet**](SearchApi#searchPostGet) | **GET** /Search/post | 
[**searchUserGet**](SearchApi#searchUserGet) | **GET** /Search/user | 


<a name="searchCommunityGet"></a>
# **searchCommunityGet**
> List searchCommunityGet(query)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **String**|  | [optional] [default to null]

### Return type

[**List**](Community)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="searchPostGet"></a>
# **searchPostGet**
> List searchPostGet(community, query)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **community** | **String**|  | [optional] [default to null]
 **query** | **String**|  | [optional] [default to null]

### Return type

[**List**](Post)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="searchUserGet"></a>
# **searchUserGet**
> List searchUserGet(query)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **String**|  | [optional] [default to null]

### Return type

[**List**](User)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

