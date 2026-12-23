# IntegrationHubJobCreated


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**job_id** | **int** | The ID of the created job. Use it to check the status of the job. | 

## Example

```python
from talon_one.models.integration_hub_job_created import IntegrationHubJobCreated

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubJobCreated from a JSON string
integration_hub_job_created_instance = IntegrationHubJobCreated.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubJobCreated.to_json())

# convert the object into a dict
integration_hub_job_created_dict = integration_hub_job_created_instance.to_dict()
# create an instance of IntegrationHubJobCreated from a dict
integration_hub_job_created_from_dict = IntegrationHubJobCreated.from_dict(integration_hub_job_created_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


