# NewDigitalPassTemplate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the digital pass template. | 
**platform** | **str** | The wallet platform of the digital pass template. | 
**body** | **Dict[str, Optional[object]]** | The digital pass template configuration containing the following required properties:  - &#x60;version&#x60;: The template format version. Currently only &#x60;1&#x60; is supported. - &#x60;variables&#x60;: The dynamic variables used in the template. - &#x60;assets&#x60;: The named static assets available to the template. - &#x60;payload&#x60;: The platform-specific pass configuration.  | 

## Example

```python
from talon_one.models.new_digital_pass_template import NewDigitalPassTemplate

# TODO update the JSON string below
json = "{}"
# create an instance of NewDigitalPassTemplate from a JSON string
new_digital_pass_template_instance = NewDigitalPassTemplate.from_json(json)
# print the JSON string representation of the object
print(NewDigitalPassTemplate.to_json())

# convert the object into a dict
new_digital_pass_template_dict = new_digital_pass_template_instance.to_dict()
# create an instance of NewDigitalPassTemplate from a dict
new_digital_pass_template_from_dict = NewDigitalPassTemplate.from_dict(new_digital_pass_template_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


