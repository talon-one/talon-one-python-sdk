# ExperimentResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**variants** | [**List[ExperimentVariantResult]**](ExperimentVariantResult.md) |  | 
**confidence** | [**ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | **Deprecated.** Use the &#x60;confidence&#x60; property of each &#x60;ExperimentVariantResult&#x60; instead. Still returned for backwards compatibility, but only contains the confidence of the variant with &#x60;order: 1&#x60; relative to the baseline variant (&#x60;order: 0&#x60;). Confidence for any other variants is not included. | 
**experiment_id** | **int** |  | 

## Example

```python
from talon_one.models.experiment_result import ExperimentResult

# TODO update the JSON string below
json = "{}"
# create an instance of ExperimentResult from a JSON string
experiment_result_instance = ExperimentResult.from_json(json)
# print the JSON string representation of the object
print(ExperimentResult.to_json())

# convert the object into a dict
experiment_result_dict = experiment_result_instance.to_dict()
# create an instance of ExperimentResult from a dict
experiment_result_from_dict = ExperimentResult.from_dict(experiment_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


