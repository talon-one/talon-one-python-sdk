# ListExportJobLogs


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_result_size** | **int** | The total number of items. | [optional] 
**has_more** | **bool** |  | [optional] 
**data** | [**List[ExportJobLog]**](ExportJobLog.md) |  | 

## Example

```python
from talon_one.models.list_export_job_logs import ListExportJobLogs

# TODO update the JSON string below
json = "{}"
# create an instance of ListExportJobLogs from a JSON string
list_export_job_logs_instance = ListExportJobLogs.from_json(json)
# print the JSON string representation of the object
print(ListExportJobLogs.to_json())

# convert the object into a dict
list_export_job_logs_dict = list_export_job_logs_instance.to_dict()
# create an instance of ListExportJobLogs from a dict
list_export_job_logs_from_dict = ListExportJobLogs.from_dict(list_export_job_logs_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


