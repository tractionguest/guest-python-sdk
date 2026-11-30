# FlexField

A FlexDefinition placed on an entity's form, such as a location's invite form (flex_entity_type `DeviceConfiguration`).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**flex_entity_type** | **str** |  | 
**flex_entity_id** | **int** |  | 
**sequence** | **int** | The field&#39;s position on the form, ascending. | 
**required** | **bool** | Whether the location requires an answer. | 
**required_condition** | **str** | Makes the field required only while the condition is true, e.g. &#x60;flexFields[&#39;vehicle_type&#39;] &#x3D;&#x3D; &#39;Truck&#39;&#x60;. Conditions are joined with &#x60;&amp;&amp;&#x60; or &#x60;||&#x60;. Not evaluated by the server. | [optional] 
**hidden** | **bool** | A hidden field shows only while its &#x60;required_condition&#x60; is true; with no condition it never shows. | [optional] 
**allowed_options** | **list[str]** | The options the current user may choose under their Audience Rules. Null allows every option. | 
**required_by_rule** | **bool** | Whether an Audience Rule requires the current user to answer, on top of &#x60;required&#x60;. | 
**flex_definition** | [**FlexDefinition**](FlexDefinition.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


