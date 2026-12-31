# IntegrationHubMarketplaceConnectionInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The key of the input. | 
**label** | **str** | The label of the input. | 
**type** | **str** | The type of the input, for example &#x60;string&#x60; or &#x60;password&#x60;. | 
**required** | **bool** | Indicates whether the input is required. | 
**default** | **str** | The default value of the input. | [optional] 
**placeholder** | **str** | The placeholder of the input. | [optional] 
**comments** | **str** | The help text of the input. | [optional] 

## Example

```python
from talon_one.models.integration_hub_marketplace_connection_input import IntegrationHubMarketplaceConnectionInput

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConnectionInput from a JSON string
integration_hub_marketplace_connection_input_instance = IntegrationHubMarketplaceConnectionInput.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConnectionInput.to_json())

# convert the object into a dict
integration_hub_marketplace_connection_input_dict = integration_hub_marketplace_connection_input_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConnectionInput from a dict
integration_hub_marketplace_connection_input_from_dict = IntegrationHubMarketplaceConnectionInput.from_dict(integration_hub_marketplace_connection_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


