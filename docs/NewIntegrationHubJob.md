# NewIntegrationHubJob

The parameters of an asynchronous integration hub delivery job. The `type` field picks the job type and the shape of `params`. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The type of integration hub job. | 
**batch_size** | **int** | The number of events processed per batch. | [optional] [default to 1000]
**params** | [**IntegrationHubExpiringPointsJobParams**](IntegrationHubExpiringPointsJobParams.md) |  | 

## Example

```python
from talon_one.models.new_integration_hub_job import NewIntegrationHubJob

# TODO update the JSON string below
json = "{}"
# create an instance of NewIntegrationHubJob from a JSON string
new_integration_hub_job_instance = NewIntegrationHubJob.from_json(json)
# print the JSON string representation of the object
print(NewIntegrationHubJob.to_json())

# convert the object into a dict
new_integration_hub_job_dict = new_integration_hub_job_instance.to_dict()
# create an instance of NewIntegrationHubJob from a dict
new_integration_hub_job_from_dict = NewIntegrationHubJob.from_dict(new_integration_hub_job_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


