# ScreeningProviderUsage

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**screeningProviderId** | **Int** | The screening provider integration the usage belongs to | 
**typeId** | **Int** | The provider type identifier | 
**available** | **Bool** | Whether usage could be read for this provider | 
**provider** | **String** | Guard Dog&#39;s name for the provider: &#x60;clear&#x60; for Risk Insights, &#x60;checkr&#x60; for Checkr | 
**creditsUsed** | **Int** | Credits consumed in the current contract period | 
**creditsRemaining** | **Int** | Credits left in the current contract period, null when unlimited | 
**creditsPurchased** | **Int** | Credits purchased for the current contract period, null when unlimited | 
**creditsStartDate** | **String** | First day of the current contract period | 
**creditsEndDate** | **String** | Last day of the current contract period | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


