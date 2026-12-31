# IntegrationHubMarketplaceConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The key of the connection type. | 
**label** | **str** | The label of the connection type. | 
**oauth2_type** | **str** | The OAuth 2.0 grant type. Absent for connections that do not use OAuth 2.0. | [optional] 
**inputs** | [**List[IntegrationHubMarketplaceConnectionInput]**](IntegrationHubMarketplaceConnectionInput.md) | The inputs that the user fills in for the connection. | 
**scoped_config_variable_id** | **str** | The ID of the customer connection type. Set when the configuration variable takes a customer connection, which the customer creates once and links to any number of instances with &#x60;customerConnectionId&#x60;. | [optional] 
**scope** | **str** | The scope of a customer connection type, for example &#x60;CUSTOMER&#x60;. | [optional] 
**managed_by** | **str** | Who manages the connections of a customer connection type, for example &#x60;CUSTOMER&#x60; or &#x60;ORG&#x60;. | [optional] 

## Example

```python
from talon_one.models.integration_hub_marketplace_connection import IntegrationHubMarketplaceConnection

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConnection from a JSON string
integration_hub_marketplace_connection_instance = IntegrationHubMarketplaceConnection.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConnection.to_json())

# convert the object into a dict
integration_hub_marketplace_connection_dict = integration_hub_marketplace_connection_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConnection from a dict
integration_hub_marketplace_connection_from_dict = IntegrationHubMarketplaceConnection.from_dict(integration_hub_marketplace_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


