# ExportJobDestination

Identifies where an export job writes its output. The `type` field selects the destination.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Identifies a local file destination. | 
**compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional] [default to ExportJobDestinationCompression.NONE]
**path** | **str** | Directory on the exporter host where the file is written. | 
**bucket** | **str** | Amazon S3 bucket where the export is written. | 

## Example

```python
from talon_one.models.export_job_destination import ExportJobDestination

# TODO update the JSON string below
json = "{}"
# create an instance of ExportJobDestination from a JSON string
export_job_destination_instance = ExportJobDestination.from_json(json)
# print the JSON string representation of the object
print(ExportJobDestination.to_json())

# convert the object into a dict
export_job_destination_dict = export_job_destination_instance.to_dict()
# create an instance of ExportJobDestination from a dict
export_job_destination_from_dict = ExportJobDestination.from_dict(export_job_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


