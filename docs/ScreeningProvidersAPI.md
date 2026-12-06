# ScreeningProvidersAPI

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createScreeningProvider**](ScreeningProvidersAPI.md#createscreeningprovider) | **POST** /screening_providers | Connect a ScreeningProvider
[**deleteScreeningProvider**](ScreeningProvidersAPI.md#deletescreeningprovider) | **DELETE** /screening_providers/{screening_provider_id} | Disconnect a ScreeningProvider
[**getScreeningProvider**](ScreeningProvidersAPI.md#getscreeningprovider) | **GET** /screening_providers/{screening_provider_id} | Get a ScreeningProvider
[**getScreeningProviders**](ScreeningProvidersAPI.md#getscreeningproviders) | **GET** /screening_providers | List all ScreeningProviders
[**getScreeningProvidersUsage**](ScreeningProvidersAPI.md#getscreeningprovidersusage) | **GET** /screening_providers/usage | Read ScreeningProvider credit usage
[**updateScreeningProvider**](ScreeningProvidersAPI.md#updatescreeningprovider) | **PUT** /screening_providers/{screening_provider_id} | Update a ScreeningProvider


# **createScreeningProvider**
```swift
    open class func createScreeningProvider(screeningProviderCreateParams: ScreeningProviderCreateParams, idempotencyKey: String? = nil, completion: @escaping (_ data: ScreeningProvider?, _ error: Error?) -> Void)
```

Connect a ScreeningProvider

Connects a `ScreeningProvider` by creating the integration with its settings. Only the supported screening provider `type_id` values are accepted.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let screeningProviderCreateParams = ScreeningProviderCreateParams(typeId: 123, integrationSettings: [ScreeningProviderSetting(fieldName: "fieldName_example", fieldValue: "fieldValue_example")]) // ScreeningProviderCreateParams | The `ScreeningProvider` to connect
let idempotencyKey = "idempotencyKey_example" // String | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it's submitted. We store idempotency keys for only 24 hours. Any `Idempotency-Key` shorter than 10 characters will be ignored (optional)

// Connect a ScreeningProvider
ScreeningProvidersAPI.createScreeningProvider(screeningProviderCreateParams: screeningProviderCreateParams, idempotencyKey: idempotencyKey) { (response, error) in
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
 **screeningProviderCreateParams** | [**ScreeningProviderCreateParams**](ScreeningProviderCreateParams.md) | The &#x60;ScreeningProvider&#x60; to connect | 
 **idempotencyKey** | **String** | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it&#39;s submitted. We store idempotency keys for only 24 hours. Any &#x60;Idempotency-Key&#x60; shorter than 10 characters will be ignored | [optional] 

### Return type

[**ScreeningProvider**](ScreeningProvider.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteScreeningProvider**
```swift
    open class func deleteScreeningProvider(screeningProviderId: String, idempotencyKey: String? = nil, completion: @escaping (_ data: Void?, _ error: Error?) -> Void)
```

Disconnect a ScreeningProvider

Disconnects a `ScreeningProvider`, removing the integration and its settings.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let screeningProviderId = "screeningProviderId_example" // String | 
let idempotencyKey = "idempotencyKey_example" // String | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it's submitted. We store idempotency keys for only 24 hours. Any `Idempotency-Key` shorter than 10 characters will be ignored (optional)

// Disconnect a ScreeningProvider
ScreeningProvidersAPI.deleteScreeningProvider(screeningProviderId: screeningProviderId, idempotencyKey: idempotencyKey) { (response, error) in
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
 **screeningProviderId** | **String** |  | 
 **idempotencyKey** | **String** | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it&#39;s submitted. We store idempotency keys for only 24 hours. Any &#x60;Idempotency-Key&#x60; shorter than 10 characters will be ignored | [optional] 

### Return type

Void (empty response body)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getScreeningProvider**
```swift
    open class func getScreeningProvider(screeningProviderId: String, completion: @escaping (_ data: ScreeningProvider?, _ error: Error?) -> Void)
```

Get a ScreeningProvider

Gets the details of a single instance of a `ScreeningProvider`.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let screeningProviderId = "screeningProviderId_example" // String | 

// Get a ScreeningProvider
ScreeningProvidersAPI.getScreeningProvider(screeningProviderId: screeningProviderId) { (response, error) in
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
 **screeningProviderId** | **String** |  | 

### Return type

[**ScreeningProvider**](ScreeningProvider.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getScreeningProviders**
```swift
    open class func getScreeningProviders(limit: Int? = nil, offset: Int? = nil, completion: @escaping (_ data: PaginatedScreeningProvidersList?, _ error: Error?) -> Void)
```

List all ScreeningProviders

Gets a list of the account's connected `ScreeningProvider` entities.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let limit = 987 // Int | Limits the results to a specified number, defaults to 50 (optional)
let offset = 987 // Int | Offsets the results to a specified number, defaults to 0 (optional)

// List all ScreeningProviders
ScreeningProvidersAPI.getScreeningProviders(limit: limit, offset: offset) { (response, error) in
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
 **limit** | **Int** | Limits the results to a specified number, defaults to 50 | [optional] 
 **offset** | **Int** | Offsets the results to a specified number, defaults to 0 | [optional] 

### Return type

[**PaginatedScreeningProvidersList**](PaginatedScreeningProvidersList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getScreeningProvidersUsage**
```swift
    open class func getScreeningProvidersUsage(completion: @escaping (_ data: ScreeningProvidersUsageList?, _ error: Error?) -> Void)
```

Read ScreeningProvider credit usage

Reads Guard Dog credit usage for each of the account's connected credit-consuming `ScreeningProvider` entities. Credits are billed against a contract-level pool shared by every provider on the same credential, so providers sharing one credential report identical figures. Not paginated.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK


// Read ScreeningProvider credit usage
ScreeningProvidersAPI.getScreeningProvidersUsage() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**ScreeningProvidersUsageList**](ScreeningProvidersUsageList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateScreeningProvider**
```swift
    open class func updateScreeningProvider(screeningProviderId: String, screeningProviderUpdateParams: ScreeningProviderUpdateParams, idempotencyKey: String? = nil, completion: @escaping (_ data: ScreeningProvider?, _ error: Error?) -> Void)
```

Update a ScreeningProvider

Updates the settings of a connected `ScreeningProvider`.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let screeningProviderId = "screeningProviderId_example" // String | 
let screeningProviderUpdateParams = ScreeningProviderUpdateParams(integrationSettings: [ScreeningProviderSetting(fieldName: "fieldName_example", fieldValue: "fieldValue_example")]) // ScreeningProviderUpdateParams | The screening provider settings to update
let idempotencyKey = "idempotencyKey_example" // String | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it's submitted. We store idempotency keys for only 24 hours. Any `Idempotency-Key` shorter than 10 characters will be ignored (optional)

// Update a ScreeningProvider
ScreeningProvidersAPI.updateScreeningProvider(screeningProviderId: screeningProviderId, screeningProviderUpdateParams: screeningProviderUpdateParams, idempotencyKey: idempotencyKey) { (response, error) in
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
 **screeningProviderId** | **String** |  | 
 **screeningProviderUpdateParams** | [**ScreeningProviderUpdateParams**](ScreeningProviderUpdateParams.md) | The screening provider settings to update | 
 **idempotencyKey** | **String** | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it&#39;s submitted. We store idempotency keys for only 24 hours. Any &#x60;Idempotency-Key&#x60; shorter than 10 characters will be ignored | [optional] 

### Return type

[**ScreeningProvider**](ScreeningProvider.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

