# Documentation for Yomu.Api

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*CommunityApi* | [**communityGet**](CommunityApi#communityget) | **GET** /Community | 
*CommunityApi* | [**communityIdDelete**](CommunityApi#communityiddelete) | **DELETE** /Community/{id} | 
*CommunityApi* | [**communityIdGet**](CommunityApi#communityidget) | **GET** /Community/{id} | 
*CommunityApi* | [**communityIdPatch**](CommunityApi#communityidpatch) | **PATCH** /Community/{id} | 
*CommunityApi* | [**communityIdPostGet**](CommunityApi#communityidpostget) | **GET** /Community/{id}/post | 
*CommunityApi* | [**communityIdPostPost**](CommunityApi#communityidpostpost) | **POST** /Community/{id}/post | 
*CommunityApi* | [**communityIdUserGet**](CommunityApi#communityiduserget) | **GET** /Community/{id}/user | 
*CommunityApi* | [**communityIdUserPost**](CommunityApi#communityiduserpost) | **POST** /Community/{id}/user | 
*CommunityApi* | [**communityIdUserUserIdPatch**](CommunityApi#communityiduseruseridpatch) | **PATCH** /Community/{id}/user/{userId} | 
*CommunityApi* | [**communityPost**](CommunityApi#communitypost) | **POST** /Community | 
*HomeApi* | [**homeGet**](HomeApi#homeget) | **GET** /Home | 
*ImageApi* | [**imageIdGet**](ImageApi#imageidget) | **GET** /Image/{id} | 
*LoginApi* | [**loginEmailPatch**](LoginApi#loginemailpatch) | **PATCH** /Login/{email} | 
*LoginApi* | [**loginPost**](LoginApi#loginpost) | **POST** /Login | 
*MessageApi* | [**messageGet**](MessageApi#messageget) | **GET** /Message | 
*MessageApi* | [**messageUserIdGet**](MessageApi#messageuseridget) | **GET** /Message/userId | 
*MessageApi* | [**messageUserIdPost**](MessageApi#messageuseridpost) | **POST** /Message/userId | 
*PostApi* | [**postIdCommentGet**](PostApi#postidcommentget) | **GET** /Post/{id}/comment | 
*PostApi* | [**postIdCommentPost**](PostApi#postidcommentpost) | **POST** /Post/{id}/comment | 
*PostApi* | [**postIdGet**](PostApi#postidget) | **GET** /Post/{id} | 
*PostApi* | [**postIdImageGet**](PostApi#postidimageget) | **GET** /Post/{id}/image | 
*PostApi* | [**postIdImagePost**](PostApi#postidimagepost) | **POST** /Post/{id}/image | 
*PostApi* | [**postIdRatingDelete**](PostApi#postidratingdelete) | **DELETE** /Post/{id}/rating | 
*PostApi* | [**postIdRatingGet**](PostApi#postidratingget) | **GET** /Post/{id}/rating | 
*PostApi* | [**postIdRatingPost**](PostApi#postidratingpost) | **POST** /Post/{id}/rating | 
*ReportApi* | [**reportGet**](ReportApi#reportget) | **GET** /Report | 
*ReportApi* | [**reportIdCommentGet**](ReportApi#reportidcommentget) | **GET** /Report/{id}/comment | 
*ReportApi* | [**reportIdDelete**](ReportApi#reportiddelete) | **DELETE** /Report/{id} | 
*ReportApi* | [**reportIdPostGet**](ReportApi#reportidpostget) | **GET** /Report/{id}/post | 
*ReportApi* | [**reportIdUserGet**](ReportApi#reportiduserget) | **GET** /Report/{id}/user | 
*ReportApi* | [**reportPost**](ReportApi#reportpost) | **POST** /Report | 
*SearchApi* | [**searchCommunityGet**](SearchApi#searchcommunityget) | **GET** /Search/community | 
*SearchApi* | [**searchPostGet**](SearchApi#searchpostget) | **GET** /Search/post | 
*SearchApi* | [**searchUserGet**](SearchApi#searchuserget) | **GET** /Search/user | 
*UserApi* | [**userGet**](UserApi#userget) | **GET** /User | 
*UserApi* | [**userIdBlockDelete**](UserApi#useridblockdelete) | **DELETE** /User/{id}/block | 
*UserApi* | [**userIdBlockPost**](UserApi#useridblockpost) | **POST** /User/{id}/block | 
*UserApi* | [**userIdCommentGet**](UserApi#useridcommentget) | **GET** /User/{id}/comment | 
*UserApi* | [**userIdFriendDelete**](UserApi#useridfrienddelete) | **DELETE** /User/{id}/friend | 
*UserApi* | [**userIdFriendPost**](UserApi#useridfriendpost) | **POST** /User/{id}/friend | 
*UserApi* | [**userIdGet**](UserApi#useridget) | **GET** /User/{id} | 
*UserApi* | [**userIdPostGet**](UserApi#useridpostget) | **GET** /User/{id}/post | 
*UserApi* | [**userPost**](UserApi#userpost) | **POST** /User | 


<a name="documentation-for-models"></a>
## Documentation for Models

 - [Comment](Comment)
 - [Community](Community)
 - [Image](Image)
 - [Message](Message)
 - [Post](Post)
 - [PostRating](PostRating)
 - [Report](Report)
 - [User](User)
 - [UserCommunity](UserCommunity)


<a name="documentation-for-authorization"></a>
## Documentation for Authorization

<a name="basic"></a>
### basic

- **Type**: HTTP basic authentication

