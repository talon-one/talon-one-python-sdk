# UpdateDigitalPassTemplate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the digital pass template. | 
**body** | **Dict[str, Optional[object]]** | The complete digital pass template configuration replacing the existing body. It contains the following required properties:  - &#x60;version&#x60;: The template format version. Currently only &#x60;1&#x60; is supported. - &#x60;variables&#x60;: The dynamic variables used in the template. - &#x60;assets&#x60;: The named static assets available to the template. - &#x60;payload&#x60;: The platform-specific pass configuration.  | 

## Example

```python
from talon_one.models.update_digital_pass_template import UpdateDigitalPassTemplate

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateDigitalPassTemplate from a JSON string
update_digital_pass_template_instance = UpdateDigitalPassTemplate.from_json(json)
# print the JSON string representation of the object
print(UpdateDigitalPassTemplate.to_json())

# convert the object into a dict
update_digital_pass_template_dict = update_digital_pass_template_instance.to_dict()
# create an instance of UpdateDigitalPassTemplate from a dict
update_digital_pass_template_from_dict = UpdateDigitalPassTemplate.from_dict(update_digital_pass_template_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


