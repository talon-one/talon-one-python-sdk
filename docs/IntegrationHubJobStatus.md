# IntegrationHubJobStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | The status of the job. | 
**event_count** | **int** | The number of events the job emitted. Only set when &#x60;status&#x60; is &#x60;done&#x60;, and &#x60;0&#x60; when the job found no events.  | [optional] 

## Example

```python
from talon_one.models.integration_hub_job_status import IntegrationHubJobStatus

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubJobStatus from a JSON string
integration_hub_job_status_instance = IntegrationHubJobStatus.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubJobStatus.to_json())

# convert the object into a dict
integration_hub_job_status_dict = integration_hub_job_status_instance.to_dict()
# create an instance of IntegrationHubJobStatus from a dict
integration_hub_job_status_from_dict = IntegrationHubJobStatus.from_dict(integration_hub_job_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


