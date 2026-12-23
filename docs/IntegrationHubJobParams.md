# IntegrationHubJobParams

The job type specific parameters. The `type` of the job picks the shape of the parameters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**loyalty_program_id** | **int** | The ID of the loyalty program the job runs for. | 
**subledger_id** | **str** | The ID of the subledger the job runs for. When not set, the job runs for all subledgers. An empty string selects the main ledger.  | [optional] 
**minimum_points** | **float** | Only ledger entries with more than this number of points are included. Defaults to 0.  | [optional] [default to 0]
**after** | **datetime** | The exclusive lower bound of the event window. | 
**before** | **datetime** | The inclusive upper bound of the event window. Must be later than &#x60;after&#x60;.  | 

## Example

```python
from talon_one.models.integration_hub_job_params import IntegrationHubJobParams

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationHubJobParams from a JSON string
integration_hub_job_params_instance = IntegrationHubJobParams.from_json(json)
# print the JSON string representation of the object
print(IntegrationHubJobParams.to_json())

# convert the object into a dict
integration_hub_job_params_dict = integration_hub_job_params_instance.to_dict()
# create an instance of IntegrationHubJobParams from a dict
integration_hub_job_params_from_dict = IntegrationHubJobParams.from_dict(integration_hub_job_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


