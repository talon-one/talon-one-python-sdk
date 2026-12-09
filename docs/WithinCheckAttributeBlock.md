# WithinCheckAttributeBlock


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique identifier for this block. | [optional] [readonly] 
**type** | **str** | A block discriminator of type &#x60;checkAttribute&#x60;. | 
**tags** | **List[str]** | Semantic labels attached to this block. | [optional] [readonly] 
**operator** | **str** | The range comparison operator. Must be &#x60;within&#x60; or &#x60;not(within)&#x60;. | 
**attribute** | **object** | The attribute path identifier (e.g. \&quot;$Session.Total\&quot;), or a &#x60;MaskedTime&#x60; object for a day-of-week check. | 
**value** | **object** | The comparison value for scalar operators. To compare only some parts of a time, use a &#x60;MaskedTime&#x60; object with &#x60;equals&#x60; or &#x60;not(equals)&#x60;, or a list of them with &#x60;oneOf&#x60; or &#x60;not(oneOf)&#x60;. With &#x60;equals&#x60; or &#x60;not(equals)&#x60;, an RFC3339 timestamp matches on the date only. | [optional] 
**min** | **object** | The minimum value allowed for the &#x60;between&#x60; operator. | [optional] 
**max** | **object** | The maximum value allowed for the &#x60;between&#x60; operator. | [optional] 
**start** | [**WithinCheckAttributeBlock1Start**](WithinCheckAttributeBlock1Start.md) |  | 
**end** | [**WithinCheckAttributeBlock1End**](WithinCheckAttributeBlock1End.md) |  | 
**start_inclusive** | **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**end_inclusive** | **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**timezone_insensitive** | **bool** | Only &#x60;false&#x60; is valid for &#x60;within&#x60; and &#x60;not(within)&#x60;. Omitting it has the same effect. | [optional] 
**values** | **object** | The set of values to match against for list operators. For location operators (&#x60;in&#x60;, &#x60;not(in)&#x60;), an array of objects with a &#x60;geometry&#x60; (see &#x60;GeoJSONGeometry&#x60;) and an optional &#x60;name&#x60;, or a string reference to a list attribute. For &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60;, a list of &#x60;MaskedTime&#x60; objects with the same components. | [optional] 
**count** | **object** | The count threshold for &#x60;containsAtLeast&#x60; and &#x60;containsExactly&#x60; operators. | [optional] 
**on_failure** | [**List[Block]**](Block.md) | Promotion blocks evaluated when this block fails or returns false. | [optional] 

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


