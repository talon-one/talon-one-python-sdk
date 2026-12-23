# ExportJobDestinationFile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Identifies a local file destination. | 
**compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional] [default to ExportJobDestinationCompression.NONE]
**path** | **str** | Directory on the exporter host where the file is written. | 

## Example

```python
from talon_one.models.export_job_destination_file import ExportJobDestinationFile

# TODO update the JSON string below
json = "{}"
# create an instance of ExportJobDestinationFile from a JSON string
export_job_destination_file_instance = ExportJobDestinationFile.from_json(json)
# print the JSON string representation of the object
print(ExportJobDestinationFile.to_json())

# convert the object into a dict
export_job_destination_file_dict = export_job_destination_file_instance.to_dict()
# create an instance of ExportJobDestinationFile from a dict
export_job_destination_file_from_dict = ExportJobDestinationFile.from_dict(export_job_destination_file_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


