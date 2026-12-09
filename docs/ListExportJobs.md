# ListExportJobs


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_result_size** | **int** | The total number of items. | [optional] 
**has_more** | **bool** |  | [optional] 
**data** | [**List[ExportJob]**](ExportJob.md) |  | 

## Example

```python
from talon_one.models.list_export_jobs import ListExportJobs

# TODO update the JSON string below
json = "{}"
# create an instance of ListExportJobs from a JSON string
list_export_jobs_instance = ListExportJobs.from_json(json)
# print the JSON string representation of the object
print(ListExportJobs.to_json())

# convert the object into a dict
list_export_jobs_dict = list_export_jobs_instance.to_dict()
# create an instance of ListExportJobs from a dict
list_export_jobs_from_dict = ListExportJobs.from_dict(list_export_jobs_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


