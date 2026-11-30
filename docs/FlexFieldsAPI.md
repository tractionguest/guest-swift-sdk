# FlexFieldsAPI

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getFlexFields**](FlexFieldsAPI.md#getflexfields) | **GET** /flex_fields | Get flex fields


# **getFlexFields**
```swift
    open class func getFlexFields(flexEntityTypes: String? = nil, flexEntityIds: String? = nil, limit: Int? = nil, offset: Int? = nil, completion: @escaping (_ data: PaginatedFlexFieldsList?, _ error: Error?) -> Void)
```

Get flex fields

Gets a list of [FlexField] entities, ordered by `sequence`. Empty unless the account has custom fields enabled and the user is an admin or may create invites. For a location's invite form, filter with `flex_entity_types=DeviceConfiguration` and `flex_entity_ids=<location id>`.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let flexEntityTypes = "flexEntityTypes_example" // String | Comma-separated entity types to filter by: `DeviceConfiguration` (a location's invite form) or `ActivityPreference`. (optional)
let flexEntityIds = "flexEntityIds_example" // String | Comma-separated IDs of the entities to filter by. (optional)
let limit = 987 // Int | Limits the results to a specified number, defaults to 50 (optional) (default to 50)
let offset = 987 // Int | Offsets the results to a specified number, defaults to 0 (optional) (default to 0)

// Get flex fields
FlexFieldsAPI.getFlexFields(flexEntityTypes: flexEntityTypes, flexEntityIds: flexEntityIds, limit: limit, offset: offset) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flexEntityTypes** | **String** | Comma-separated entity types to filter by: &#x60;DeviceConfiguration&#x60; (a location&#39;s invite form) or &#x60;ActivityPreference&#x60;. | [optional] 
 **flexEntityIds** | **String** | Comma-separated IDs of the entities to filter by. | [optional] 
 **limit** | **Int** | Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **Int** | Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedFlexFieldsList**](PaginatedFlexFieldsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

