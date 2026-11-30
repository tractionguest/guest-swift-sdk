# FlexField

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Int** |  | 
**flexEntityType** | **String** |  | 
**flexEntityId** | **Int** |  | 
**sequence** | **Int** | The field&#39;s position on the form, ascending. | 
**_required** | **Bool** | Whether the location requires an answer. | 
**requiredCondition** | **String** | Makes the field required only while the condition is true, e.g. &#x60;flexFields[&#39;vehicle_type&#39;] &#x3D;&#x3D; &#39;Truck&#39;&#x60;. Conditions are joined with &#x60;&amp;&amp;&#x60; or &#x60;||&#x60;. Not evaluated by the server. | [optional] 
**hidden** | **Bool** | A hidden field shows only while its &#x60;required_condition&#x60; is true; with no condition it never shows. | [optional] 
**allowedOptions** | **[String]** | The options the current user may choose under their Audience Rules. Null allows every option. | 
**requiredByRule** | **Bool** | Whether an Audience Rule requires the current user to answer, on top of &#x60;required&#x60;. | 
**flexDefinition** | [**FlexDefinition**](FlexDefinition.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


