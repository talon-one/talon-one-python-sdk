# IntegrationHubMarketplaceInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the input. | 
**value** | **str** | The value of the input. Secret values are never returned. When saving, an empty value keeps the stored value. | [optional] 
**has_value** | **bool** | Indicates whether the input has a stored value, including secret values that are not returned. | [optional] 

## Example

```python
from talon_one.models.integration_hub_marketplace_input import IntegrationHubMarketplaceInput

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceInput from a JSON string
integration_hub_marketplace_input_instance = IntegrationHubMarketplaceInput.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceInput.to_json())

# convert the object into a dict
integration_hub_marketplace_input_dict = integration_hub_marketplace_input_instance.to_dict()
# create an instance of IntegrationHubMarketplaceInput from a dict
integration_hub_marketplace_input_from_dict = IntegrationHubMarketplaceInput.from_dict(integration_hub_marketplace_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


