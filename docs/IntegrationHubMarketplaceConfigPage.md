# IntegrationHubMarketplaceConfigPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the configuration page. | 
**tagline** | **str** | The subtitle of the configuration page. | [optional] 
**elements** | [**List[IntegrationHubMarketplaceConfigPageElement]**](IntegrationHubMarketplaceConfigPageElement.md) | The elements of the page in display order. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_config_page import IntegrationHubMarketplaceConfigPage

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConfigPage from a JSON string
integration_hub_marketplace_config_page_instance = IntegrationHubMarketplaceConfigPage.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConfigPage.to_json())

# convert the object into a dict
integration_hub_marketplace_config_page_dict = integration_hub_marketplace_config_page_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConfigPage from a dict
integration_hub_marketplace_config_page_from_dict = IntegrationHubMarketplaceConfigPage.from_dict(integration_hub_marketplace_config_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


