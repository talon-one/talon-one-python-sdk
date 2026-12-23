# ExportJobDestinationS3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Identifies an Amazon S3 destination. | 
**compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional] [default to ExportJobDestinationCompression.NONE]
**bucket** | **str** | Amazon S3 bucket where the export is written. | 

## Example

```python
from talon_one.models.export_job_destination_s3 import ExportJobDestinationS3

# TODO update the JSON string below
json = "{}"
# create an instance of ExportJobDestinationS3 from a JSON string
export_job_destination_s3_instance = ExportJobDestinationS3.from_json(json)
# print the JSON string representation of the object
print(ExportJobDestinationS3.to_json())

# convert the object into a dict
export_job_destination_s3_dict = export_job_destination_s3_instance.to_dict()
# create an instance of ExportJobDestinationS3 from a dict
export_job_destination_s3_from_dict = ExportJobDestinationS3.from_dict(export_job_destination_s3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


