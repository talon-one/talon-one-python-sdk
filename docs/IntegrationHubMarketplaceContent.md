# IntegrationHubMarketplaceContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **object** | The content computed by the Integration Hub, for example the options of a picklist or the schema of a JSON form. | [optional] 
**config_variables** | [**List[IntegrationHubMarketplaceConfigVariable]**](IntegrationHubMarketplaceConfigVariable.md) | The current values of the instance configuration variables. | [optional] 

## Example

```python
from talon_one.models.integration_hub_marketplace_content import IntegrationHubMarketplaceContent

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceContent from a JSON string
integration_hub_marketplace_content_instance = IntegrationHubMarketplaceContent.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceContent.to_json())

# convert the object into a dict
integration_hub_marketplace_content_dict = integration_hub_marketplace_content_instance.to_dict()
# create an instance of IntegrationHubMarketplaceContent from a dict
integration_hub_marketplace_content_from_dict = IntegrationHubMarketplaceContent.from_dict(integration_hub_marketplace_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


