# ArchiveDigitalPassTemplateResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **UUID** | The unique identifier of the archived digital pass template. | 
**status** | **str** | The status of the digital pass template after archiving. | 

## Example

```python
from talon_one.models.archive_digital_pass_template_response import ArchiveDigitalPassTemplateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ArchiveDigitalPassTemplateResponse from a JSON string
archive_digital_pass_template_response_instance = ArchiveDigitalPassTemplateResponse.from_json(json)
# print the JSON string representation of the object
print(ArchiveDigitalPassTemplateResponse.to_json())

# convert the object into a dict
archive_digital_pass_template_response_dict = archive_digital_pass_template_response_instance.to_dict()
# create an instance of ArchiveDigitalPassTemplateResponse from a dict
archive_digital_pass_template_response_from_dict = ArchiveDigitalPassTemplateResponse.from_dict(archive_digital_pass_template_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


