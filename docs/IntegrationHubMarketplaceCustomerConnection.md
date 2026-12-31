# IntegrationHubMarketplaceCustomerConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the customer connection. | 
**name** | **str** | The name of the customer connection. | 
**scoped_config_variable_id** | **str** | The ID of the customer connection type. | 
**scoped_config_variable_key** | **str** | The name of the customer connection type. | [optional] 
**status** | **str** | The status of an OAuth 2.0 connection, for example &#x60;PENDING&#x60; or &#x60;ACTIVE&#x60;. | [optional] 
**authorize_url** | **str** | The URL to open to authorize an OAuth 2.0 connection. | [optional] 
**inputs** | [**List[IntegrationHubMarketplaceInput]**](IntegrationHubMarketplaceInput.md) | The current values of the inputs of the connection. Secret values are never returned. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_customer_connection import IntegrationHubMarketplaceCustomerConnection

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceCustomerConnection from a JSON string
integration_hub_marketplace_customer_connection_instance = IntegrationHubMarketplaceCustomerConnection.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceCustomerConnection.to_json())

# convert the object into a dict
integration_hub_marketplace_customer_connection_dict = integration_hub_marketplace_customer_connection_instance.to_dict()
# create an instance of IntegrationHubMarketplaceCustomerConnection from a dict
integration_hub_marketplace_customer_connection_from_dict = IntegrationHubMarketplaceCustomerConnection.from_dict(integration_hub_marketplace_customer_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


