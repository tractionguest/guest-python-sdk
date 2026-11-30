# InviteDetail

The root of the InviteDetail type's schema.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**registration** | [**Registration**](Registration.md) |  | [optional] 
**mobile_number** | **str** | Phone number | [optional] 
**email_template** | [**EmailTemplate**](EmailTemplate.md) |  | [optional] 
**invite_watchlist** | [**InviteWatchlist**](InviteWatchlist.md) |  | [optional] 
**notification_triggers** | [**list[NotificationTrigger]**](NotificationTrigger.md) | List of scheduled notifications for an invite | [optional] 
**custom_fields** | [**list[CustomField]**](CustomField.md) |  | [optional] 
**flex_values** | [**list[FlexValue]**](FlexValue.md) | The invite&#39;s answers to its location&#39;s custom fields (FlexFields). | [optional] 
**watchlist_colour** | **str** |  | [optional] 
**location** | [**Location**](Location.md) |  | [optional] 
**hosts** | [**list[Host]**](Host.md) |  | [optional] 
**start_date** | **datetime** |  | [optional] 
**last_name** | **str** |  | 
**first_name** | **str** |  | 
**end_date** | **datetime** |  | [optional] 
**email** | **str** |  | 
**created_at** | **datetime** |  | [optional] 
**company** | **str** |  | [optional] 
**checked_in** | **bool** |  | [optional] 
**status** | **str** | &#39;registered&#39; once the guest completed the registration portal form, otherwise &#39;invited&#39;. | [optional] 
**group_visit** | [**GroupVisit**](GroupVisit.md) |  | [optional] 
**license_plate** | **str** |  | [optional] 
**assigned_stall** | [**AssignedStall**](AssignedStall.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


