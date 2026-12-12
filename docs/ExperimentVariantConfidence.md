# ExperimentVariantConfidence


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**variant_id** | **int** | The ID of the variant. | 
**order** | **int** | The position of this variant in the experiment. Always ≥ 1 since the baseline variant (&#x60;order: 0&#x60;) is excluded from this array. | 
**confidence** | [**ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | The statistical confidence of this variant&#39;s performance relative to the baseline variant (&#x60;order: 0&#x60;). | 

## Example

```python
from talon_one.models.experiment_variant_confidence import ExperimentVariantConfidence

# TODO update the JSON string below
json = "{}"
# create an instance of ExperimentVariantConfidence from a JSON string
experiment_variant_confidence_instance = ExperimentVariantConfidence.from_json(json)
# print the JSON string representation of the object
print(ExperimentVariantConfidence.to_json())

# convert the object into a dict
experiment_variant_confidence_dict = experiment_variant_confidence_instance.to_dict()
# create an instance of ExperimentVariantConfidence from a dict
experiment_variant_confidence_from_dict = ExperimentVariantConfidence.from_dict(experiment_variant_confidence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


