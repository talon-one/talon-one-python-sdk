# WithinCheckAttributeBlock

Variant of `CheckAttributeBlock` for the `within` and `not(within)` operators, which require both a start and end value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operator** | **str** | The range comparison operator. Must be &#x60;within&#x60; or &#x60;not(within)&#x60;. | [optional] 
**start** | [**WithinCheckAttributeBlockStart**](WithinCheckAttributeBlockStart.md) |  | 
**end** | [**WithinCheckAttributeBlockEnd**](WithinCheckAttributeBlockEnd.md) |  | 
**start_inclusive** | **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**end_inclusive** | **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**timezone_insensitive** | **bool** | Only &#x60;false&#x60; is valid for &#x60;within&#x60; and &#x60;not(within)&#x60;. Omitting it has the same effect. | [optional] 

## Example

```python
from talon_one.models.within_check_attribute_block import WithinCheckAttributeBlock

# TODO update the JSON string below
json = "{}"
# create an instance of WithinCheckAttributeBlock from a JSON string
within_check_attribute_block_instance = WithinCheckAttributeBlock.from_json(json)
# print the JSON string representation of the object
print(WithinCheckAttributeBlock.to_json())

# convert the object into a dict
within_check_attribute_block_dict = within_check_attribute_block_instance.to_dict()
# create an instance of WithinCheckAttributeBlock from a dict
within_check_attribute_block_from_dict = WithinCheckAttributeBlock.from_dict(within_check_attribute_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


