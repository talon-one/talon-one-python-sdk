# DigitalPassTemplateId


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **UUID** | The unique identifier of the created or updated digital pass template. | 

## Example

```python
from talon_one.models.digital_pass_template_id import DigitalPassTemplateId

# TODO update the JSON string below
json = "{}"
# create an instance of DigitalPassTemplateId from a JSON string
digital_pass_template_id_instance = DigitalPassTemplateId.from_json(json)
# print the JSON string representation of the object
print(DigitalPassTemplateId.to_json())

# convert the object into a dict
digital_pass_template_id_dict = digital_pass_template_id_instance.to_dict()
# create an instance of DigitalPassTemplateId from a dict
digital_pass_template_id_from_dict = DigitalPassTemplateId.from_dict(digital_pass_template_id_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


