# NewIntegrationHubMarketplaceCustomerConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scoped_config_variable_id** | **str** | The ID of the customer connection type, from &#x60;connection.scopedConfigVariableId&#x60; of a configuration variable. | 
**name** | **str** | The name of the customer connection. | [optional] 
**inputs** | [**List[IntegrationHubMarketplaceInput]**](IntegrationHubMarketplaceInput.md) | The input values of the connection. OAuth 2.0 connections usually need none. | [optional] 

## Example

```python
from talon_one.models.new_integration_hub_marketplace_customer_connection import NewIntegrationHubMarketplaceCustomerConnection

# TODO update the JSON string below
json = "{}"
# create an instance of NewIntegrationHubMarketplaceCustomerConnection from a JSON string
new_integration_hub_marketplace_customer_connection_instance = NewIntegrationHubMarketplaceCustomerConnection.from_json(json)
# print the JSON string representation of the object
print(NewIntegrationHubMarketplaceCustomerConnection.to_json())

# convert the object into a dict
new_integration_hub_marketplace_customer_connection_dict = new_integration_hub_marketplace_customer_connection_instance.to_dict()
# create an instance of NewIntegrationHubMarketplaceCustomerConnection from a dict
new_integration_hub_marketplace_customer_connection_from_dict = NewIntegrationHubMarketplaceCustomerConnection.from_dict(new_integration_hub_marketplace_customer_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


