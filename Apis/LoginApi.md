# LoginApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**loginEmailPatch**](LoginApi#loginEmailPatch) | **PATCH** /Login/{email} | 
[**loginPost**](LoginApi#loginPost) | **POST** /Login | 


<a name="loginEmailPatch"></a>
# **loginEmailPatch**
> loginEmailPatch(email, role)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email** | **String**|  | [default to null]
 **role** | **Integer**|  | [optional] [default to null] [enum: 0, 1, 2]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="loginPost"></a>
# **loginPost**
> loginPost(email, password)



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email** | **String**|  | [optional] [default to null]
 **password** | **String**|  | [optional] [default to null]

### Return type

null (empty response body)

### Authorization

[basic](README#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

