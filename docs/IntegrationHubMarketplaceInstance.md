# IntegrationHubMarketplaceInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the instance in the Integration Hub. | 
**name** | **str** | The name of the instance. | 
**enabled** | **bool** | Indicates whether the instance is enabled. | 
**config_state** | **str** | The configuration progress of the instance. | 
**created_at** | **datetime** | Time when the instance was created. | [optional] 
**last_deployed_at** | **datetime** | Time when the instance was last deployed. Absent if it was never deployed. | [optional] 
**integration_id** | **str** | The ID of the integration version that the instance runs. | 
**integration_version_number** | **int** | The version number of the integration that the instance runs. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_instance import IntegrationHubMarketplaceInstance

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceInstance from a JSON string
integration_hub_marketplace_instance_instance = IntegrationHubMarketplaceInstance.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceInstance.to_json())

# convert the object into a dict
integration_hub_marketplace_instance_dict = integration_hub_marketplace_instance_instance.to_dict()
# create an instance of IntegrationHubMarketplaceInstance from a dict
integration_hub_marketplace_instance_from_dict = IntegrationHubMarketplaceInstance.from_dict(integration_hub_marketplace_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


