# RisksConfig

Read-only deployment configuration for the Risks dashboard, managed by Talon.One support.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_period_days** | **int** | The number of days detected risks are retained before the daily cleanup removes them. Configured per deployment via environment settings, in hours. The value must be a positive multiple of 24.  | 

## Example

```python
from talon_one.models.risks_config import RisksConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RisksConfig from a JSON string
risks_config_instance = RisksConfig.from_json(json)
# print the JSON string representation of the object
print(RisksConfig.to_json())

# convert the object into a dict
risks_config_dict = risks_config_instance.to_dict()
# create an instance of RisksConfig from a dict
risks_config_from_dict = RisksConfig.from_dict(risks_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


