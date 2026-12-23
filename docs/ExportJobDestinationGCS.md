# ExportJobDestinationGCS


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Identifies a Google Cloud Storage destination. | 
**compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional] [default to ExportJobDestinationCompression.NONE]
**bucket** | **str** | Google Cloud Storage bucket where the export is written. | 

## Example

```python
from talon_one.models.export_job_destination_gcs import ExportJobDestinationGCS

# TODO update the JSON string below
json = "{}"
# create an instance of ExportJobDestinationGCS from a JSON string
export_job_destination_gcs_instance = ExportJobDestinationGCS.from_json(json)
# print the JSON string representation of the object
print(ExportJobDestinationGCS.to_json())

# convert the object into a dict
export_job_destination_gcs_dict = export_job_destination_gcs_instance.to_dict()
# create an instance of ExportJobDestinationGCS from a dict
export_job_destination_gcs_from_dict = ExportJobDestinationGCS.from_dict(export_job_destination_gcs_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


