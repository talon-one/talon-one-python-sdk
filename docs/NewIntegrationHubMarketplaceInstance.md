# NewIntegrationHubMarketplaceInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration_id** | **str** | The ID of the marketplace integration to create an instance of. | 
**name** | **str** | The name of the new instance. | 

## Example

```python
from talon_one.models.new_integration_hub_marketplace_instance import NewIntegrationHubMarketplaceInstance

# TODO update the JSON string below
json = "{}"
# create an instance of NewIntegrationHubMarketplaceInstance from a JSON string
new_integration_hub_marketplace_instance_instance = NewIntegrationHubMarketplaceInstance.from_json(json)
# print the JSON string representation of the object
print(NewIntegrationHubMarketplaceInstance.to_json())

# convert the object into a dict
new_integration_hub_marketplace_instance_dict = new_integration_hub_marketplace_instance_instance.to_dict()
# create an instance of NewIntegrationHubMarketplaceInstance from a dict
new_integration_hub_marketplace_instance_from_dict = NewIntegrationHubMarketplaceInstance.from_dict(new_integration_hub_marketplace_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


