# IntegrationHubMarketplaceConfigVariableValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The key of the configuration variable. | 
**value** | **str** | The value of a configuration variable that is not a &#x60;CONNECTION&#x60;. | [optional] 
**connection_inputs** | [**List[IntegrationHubMarketplaceInput]**](IntegrationHubMarketplaceInput.md) | The input values of a &#x60;CONNECTION&#x60; configuration variable. Omit an input to keep its stored value. | [optional] 
**customer_connection_id** | **str** | The ID of the customer connection to link to a &#x60;CONNECTION&#x60; configuration variable whose connection has a &#x60;scopedConfigVariableId&#x60;. Takes precedence over &#x60;connectionInputs&#x60; and &#x60;value&#x60;. | [optional] 

## Example

```python
from talon_one.models.integration_hub_marketplace_config_variable_value import IntegrationHubMarketplaceConfigVariableValue

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConfigVariableValue from a JSON string
integration_hub_marketplace_config_variable_value_instance = IntegrationHubMarketplaceConfigVariableValue.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConfigVariableValue.to_json())

# convert the object into a dict
integration_hub_marketplace_config_variable_value_dict = integration_hub_marketplace_config_variable_value_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConfigVariableValue from a dict
integration_hub_marketplace_config_variable_value_from_dict = IntegrationHubMarketplaceConfigVariableValue.from_dict(integration_hub_marketplace_config_variable_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


