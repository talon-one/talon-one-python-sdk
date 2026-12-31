# IntegrationHubMarketplaceConfigPageElement


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The type of the element. &#x60;configVar&#x60; elements reference a configuration variable by key. &#x60;htmlElement&#x60; elements contain HTML to display. | 
**value** | **str** | The key of the configuration variable, or the HTML to display. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_config_page_element import IntegrationHubMarketplaceConfigPageElement

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConfigPageElement from a JSON string
integration_hub_marketplace_config_page_element_instance = IntegrationHubMarketplaceConfigPageElement.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConfigPageElement.to_json())

# convert the object into a dict
integration_hub_marketplace_config_page_element_dict = integration_hub_marketplace_config_page_element_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConfigPageElement from a dict
integration_hub_marketplace_config_page_element_from_dict = IntegrationHubMarketplaceConfigPageElement.from_dict(integration_hub_marketplace_config_page_element_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


