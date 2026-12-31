# UpdateIntegrationHubMarketplaceConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**config_variables** | [**List[IntegrationHubMarketplaceConfigVariableValue]**](IntegrationHubMarketplaceConfigVariableValue.md) | The configuration variable values to save. Variables that are not listed keep their values. | 
**complete** | **bool** | Indicates whether this is the last configuration page, so the configuration is complete. | [optional] [default to False]

## Example

```python
from talon_one.models.update_integration_hub_marketplace_configuration import UpdateIntegrationHubMarketplaceConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateIntegrationHubMarketplaceConfiguration from a JSON string
update_integration_hub_marketplace_configuration_instance = UpdateIntegrationHubMarketplaceConfiguration.from_json(json)
# print the JSON string representation of the object
print(UpdateIntegrationHubMarketplaceConfiguration.to_json())

# convert the object into a dict
update_integration_hub_marketplace_configuration_dict = update_integration_hub_marketplace_configuration_instance.to_dict()
# create an instance of UpdateIntegrationHubMarketplaceConfiguration from a dict
update_integration_hub_marketplace_configuration_from_dict = UpdateIntegrationHubMarketplaceConfiguration.from_dict(update_integration_hub_marketplace_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


