# IntegrationHubMarketplaceConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | **str** | The ID of the configured instance. | 
**instance_name** | **str** | The name of the configured instance. | 
**integration_id** | **str** | The ID of the integration version that the instance runs. | 
**integration_name** | **str** | The name of the integration. | 
**pages** | [**List[IntegrationHubMarketplaceConfigPage]**](IntegrationHubMarketplaceConfigPage.md) | The configuration pages in the order in which they must be completed. | 
**config_variables** | [**List[IntegrationHubMarketplaceConfigVariable]**](IntegrationHubMarketplaceConfigVariable.md) | The configuration variables of the instance, with their definitions and current values. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_configuration import IntegrationHubMarketplaceConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConfiguration from a JSON string
integration_hub_marketplace_configuration_instance = IntegrationHubMarketplaceConfiguration.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConfiguration.to_json())

# convert the object into a dict
integration_hub_marketplace_configuration_dict = integration_hub_marketplace_configuration_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConfiguration from a dict
integration_hub_marketplace_configuration_from_dict = IntegrationHubMarketplaceConfiguration.from_dict(integration_hub_marketplace_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


