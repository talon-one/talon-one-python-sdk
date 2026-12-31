# IntegrationHubMarketplaceIntegration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the latest marketplace version of the integration in the Integration Hub. | 
**name** | **str** | The name of the integration. | 
**description** | **str** | The description of the integration shown in the marketplace. | 
**category** | **str** | The marketplace category of the integration. | 
**avatar_url** | **str** | The relative URL of the integration&#39;s avatar in the Integration Hub. | [optional] 
**allow_multiple_instances** | **bool** | Indicates whether the integration can be activated more than once. | 
**version_sequence_id** | **str** | The identifier shared by all versions of the integration. | 
**instances** | [**List[IntegrationHubMarketplaceInstance]**](IntegrationHubMarketplaceInstance.md) | The instances of this integration that exist for the current deployment. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_integration import IntegrationHubMarketplaceIntegration

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceIntegration from a JSON string
integration_hub_marketplace_integration_instance = IntegrationHubMarketplaceIntegration.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceIntegration.to_json())

# convert the object into a dict
integration_hub_marketplace_integration_dict = integration_hub_marketplace_integration_instance.to_dict()
# create an instance of IntegrationHubMarketplaceIntegration from a dict
integration_hub_marketplace_integration_from_dict = IntegrationHubMarketplaceIntegration.from_dict(integration_hub_marketplace_integration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


