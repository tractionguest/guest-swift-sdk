# ParkingAPI

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getParkingLotAvailableStalls**](ParkingAPI.md#getparkinglotavailablestalls) | **GET** /parking_lots/{parking_lot_id}/available_stalls | Get available stalls for stall type
[**getParkingLots**](ParkingAPI.md#getparkinglots) | **GET** /parking_lots | Get parking lots
[**getParkingStalls**](ParkingAPI.md#getparkingstalls) | **GET** /parking_lots/{parking_lot_id}/parking_stalls | Get stalls of parking lot


# **getParkingLotAvailableStalls**
```swift
    open class func getParkingLotAvailableStalls(parkingLotId: String, stallType: String, startDate: Date, endDate: Date, timezone: String? = nil, completion: @escaping (_ data: [ParkingLotAvailableStalls]?, _ error: Error?) -> Void)
```

Get available stalls for stall type

Gets a list of [ParkingLotAvailableStalls] entities.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let parkingLotId = "parkingLotId_example" // String | 
let stallType = "stallType_example" // String | The type of stall to filter by. E.g., 'Compact', 'Standard', 'Electric', 'Handicapped'
let startDate = Date() // Date | The start date to filter by. E.g., '2024-06-13T15:30:00'
let endDate = Date() // Date | The end date to filter by. E.g., '2024-06-13T15:30:00'
let timezone = "timezone_example" // String | The IANA timezone to be used if not provided in both start_date and end_date. E.g., 'America/Vancouver' (optional)

// Get available stalls for stall type
ParkingAPI.getParkingLotAvailableStalls(parkingLotId: parkingLotId, stallType: stallType, startDate: startDate, endDate: endDate, timezone: timezone) { (response, error) in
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
 **parkingLotId** | **String** |  | 
 **stallType** | **String** | The type of stall to filter by. E.g., &#39;Compact&#39;, &#39;Standard&#39;, &#39;Electric&#39;, &#39;Handicapped&#39; | 
 **startDate** | **Date** | The start date to filter by. E.g., &#39;2024-06-13T15:30:00&#39; | 
 **endDate** | **Date** | The end date to filter by. E.g., &#39;2024-06-13T15:30:00&#39; | 
 **timezone** | **String** | The IANA timezone to be used if not provided in both start_date and end_date. E.g., &#39;America/Vancouver&#39; | [optional] 

### Return type

[**[ParkingLotAvailableStalls]**](ParkingLotAvailableStalls.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getParkingLots**
```swift
    open class func getParkingLots(limit: Int? = nil, offset: Int? = nil, completion: @escaping (_ data: PaginatedParkingLotsList?, _ error: Error?) -> Void)
```

Get parking lots

Gets a list of [ParkingLot] entities.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let limit = 987 // Int | Limits the results to a specified number, defaults to 50 (optional) (default to 50)
let offset = 987 // Int | Offsets the results to a specified number, defaults to 0 (optional) (default to 0)

// Get parking lots
ParkingAPI.getParkingLots(limit: limit, offset: offset) { (response, error) in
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
 **limit** | **Int** | Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **Int** | Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedParkingLotsList**](PaginatedParkingLotsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getParkingStalls**
```swift
    open class func getParkingStalls(parkingLotId: String, limit: Int? = nil, offset: Int? = nil, completion: @escaping (_ data: PaginatedParkingStallsList?, _ error: Error?) -> Void)
```

Get stalls of parking lot

Gets a list of [ParkingStall] entities.

### Example 
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import GuestSDK

let parkingLotId = "parkingLotId_example" // String | 
let limit = 987 // Int | Limits the results to a specified number, defaults to 50 (optional) (default to 50)
let offset = 987 // Int | Offsets the results to a specified number, defaults to 0 (optional) (default to 0)

// Get stalls of parking lot
ParkingAPI.getParkingStalls(parkingLotId: parkingLotId, limit: limit, offset: offset) { (response, error) in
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
 **parkingLotId** | **String** |  | 
 **limit** | **Int** | Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **Int** | Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedParkingStallsList**](PaginatedParkingStallsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

