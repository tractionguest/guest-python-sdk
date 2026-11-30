# FlexDefinition

A custom question an admin defines for the account. A FlexField places it on a location's invite form.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**key_name** | **str** | The unique name of the definition within the account. | 
**label** | **str** | The question as shown on the form. Falls back to &#x60;key_name&#x60; when blank. | [optional] 
**description** | **str** |  | [optional] 
**active** | **bool** |  | 
**field_type** | **str** | &#x60;text_input&#x60; takes free text; &#x60;select_input&#x60; takes one of &#x60;configuration.options&#x60;. | [optional] 
**configuration** | [**FlexDefinitionConfiguration**](FlexDefinitionConfiguration.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


