# IntegrationHubMarketplaceConnectionStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The key of the &#x60;CONNECTION&#x60; configuration variable. | 
**status** | **str** | The status of the connection, for example &#x60;PENDING&#x60;, &#x60;ACTIVE&#x60; or &#x60;ERROR&#x60;. | 

## Example

```python
from talon_one.models.integration_hub_marketplace_connection_status import IntegrationHubMarketplaceConnectionStatus

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubMarketplaceConnectionStatus from a JSON string
integration_hub_marketplace_connection_status_instance = IntegrationHubMarketplaceConnectionStatus.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubMarketplaceConnectionStatus.to_json())

# convert the object into a dict
integration_hub_marketplace_connection_status_dict = integration_hub_marketplace_connection_status_instance.to_dict()
# create an instance of IntegrationHubMarketplaceConnectionStatus from a dict
integration_hub_marketplace_connection_status_from_dict = IntegrationHubMarketplaceConnectionStatus.from_dict(integration_hub_marketplace_connection_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


