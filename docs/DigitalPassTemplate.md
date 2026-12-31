# DigitalPassTemplate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **UUID** | The ID of the digital pass template. | 
**loyalty_program_id** | **int** | The ID of the loyalty program the digital pass template belongs to. | 
**name** | **str** | The name of the digital pass template. | 
**platform** | **str** | The wallet platform of the digital pass template. | 
**status** | **str** | The status of the digital pass template.  An archived template cannot be used to generate new digital passes.  | 
**body** | **Dict[str, Optional[object]]** | The digital pass template configuration, including its version, variables, assets, and platform-specific payload.  | 
**created_at** | **datetime** | The date and time the digital pass template was created. | 
**updated_at** | **datetime** | The date and time the digital pass template was last updated. | 

## Example

```python
from talon_one.models.digital_pass_template import DigitalPassTemplate

# TODO update the JSON string below
json = "{}"
# create an instance of DigitalPassTemplate from a JSON string
digital_pass_template_instance = DigitalPassTemplate.from_json(json)
# print the JSON string representation of the object
print(DigitalPassTemplate.to_json())

# convert the object into a dict
digital_pass_template_dict = digital_pass_template_instance.to_dict()
# create an instance of DigitalPassTemplate from a dict
digital_pass_template_from_dict = DigitalPassTemplate.from_dict(digital_pass_template_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


