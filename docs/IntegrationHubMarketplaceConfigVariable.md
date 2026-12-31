# IntegrationHubMarketplaceConfigVariable


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the instance configuration variable. | 
**key** | **str** | The key of the configuration variable, used by page elements and when saving values. | 
**data_type** | **str** | The data type of the configuration variable, for example &#x60;STRING&#x60;, &#x60;BOOLEAN&#x60;, &#x60;PICKLIST&#x60; or &#x60;CONNECTION&#x60;. | 
**description** | **str** | The help text of the configuration variable. | [optional] 
**header** | **str** | The heading shown above the configuration variable. | [optional] 
**default_value** | **str** | The default value of the configuration variable. | [optional] 
**collection_type** | **str** | The collection type of the configuration variable, if it holds several values. | [optional] 
**org_only** | **bool** | Indicates whether only the organization can set the configuration variable. | [optional] 
**pick_list** | **List[str]** | The allowed values of a &#x60;PICKLIST&#x60; configuration variable. | [optional] 
**meta** | **object** | Additional display settings of the configuration variable, as defined in the Integration Hub. | [optional] 
**value** | **str** | The current value of the configuration variable. | [optional] 
**status** | **str** | The status of a &#x60;CONNECTION&#x60; configuration variable, for example &#x60;PENDING&#x60; or &#x60;ACTIVE&#x60;. | [optional] 
**authorize_url** | **str** | The URL to open to authorize an OAuth 2.0 connection. | [optional] 
**inputs** | [**List[IntegrationHubMarketplaceInput]**](IntegrationHubMarketplaceInput.md) | The current values of the inputs of a &#x60;CONNECTION&#x60; configuration variable. | [optional] 
**connection** | [**IntegrationHubMarketplaceConnection**](IntegrationHubMarketplaceConnection.md) |  | [optional] 
**customer_connection_id** | **str** | The ID of the customer connection linked to the configuration variable. | [optional] 
**data_source_id** | **str** | The ID of the data source that provides the options of the configuration variable. | [optional] 
**data_source_type** | **str** | The type of content that the data source returns, for example &#x60;picklist&#x60; or &#x60;jsonForm&#x60;. | [optional] 

## Example

```python
from talon_one.models.integration_hub_marketplace_config_variable import IntegrationHubMarketplaceConfigVariable

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConfigVariable from a JSON string
integration_hub_marketplace_config_variable_instance = IntegrationHubMarketplaceConfigVariable.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConfigVariable.to_json())

# convert the object into a dict
integration_hub_marketplace_config_variable_dict = integration_hub_marketplace_config_variable_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConfigVariable from a dict
integration_hub_marketplace_config_variable_from_dict = IntegrationHubMarketplaceConfigVariable.from_dict(integration_hub_marketplace_config_variable_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


