# TractionGuest.FlexFieldsApi

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_flex_fields**](FlexFieldsApi.md#get_flex_fields) | **GET** /flex_fields | Get flex fields


# **get_flex_fields**
> PaginatedFlexFieldsList get_flex_fields(flex_entity_types=flex_entity_types, flex_entity_ids=flex_entity_ids, limit=limit, offset=offset)

Get flex fields

Gets a list of [FlexField] entities, ordered by `sequence`. Empty unless the account has custom fields enabled and the user is an admin or may create invites. For a location's invite form, filter with `flex_entity_types=DeviceConfiguration` and `flex_entity_ids=<location id>`.

### Example

```python
from __future__ import print_function
import time
import TractionGuest
from TractionGuest.rest import ApiException
from pprint import pprint
configuration = TractionGuest.Configuration()

# Defining host is optional and default to https://us.tractionguest.com/api/v3
configuration.host = "https://us.tractionguest.com/api/v3"

# Enter a context with an instance of the API client
with TractionGuest.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = TractionGuest.FlexFieldsApi(api_client)
    flex_entity_types = 'flex_entity_types_example' # str | Comma-separated entity types to filter by: `DeviceConfiguration` (a location's invite form) or `ActivityPreference`. (optional)
flex_entity_ids = 'flex_entity_ids_example' # str | Comma-separated IDs of the entities to filter by. (optional)
limit = 50 # int | Limits the results to a specified number, defaults to 50 (optional) (default to 50)
offset = 0 # int | Offsets the results to a specified number, defaults to 0 (optional) (default to 0)

    try:
        # Get flex fields
        api_response = api_instance.get_flex_fields(flex_entity_types=flex_entity_types, flex_entity_ids=flex_entity_ids, limit=limit, offset=offset)
        pprint(api_response)
    except ApiException as e:
        print("Exception when calling FlexFieldsApi->get_flex_fields: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flex_entity_types** | **str**| Comma-separated entity types to filter by: &#x60;DeviceConfiguration&#x60; (a location&#39;s invite form) or &#x60;ActivityPreference&#x60;. | [optional] 
 **flex_entity_ids** | **str**| Comma-separated IDs of the entities to filter by. | [optional] 
 **limit** | **int**| Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **int**| Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedFlexFieldsList**](PaginatedFlexFieldsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**4XX** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

