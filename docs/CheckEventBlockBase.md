# CheckEventBlockBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique identifier for this block. | [optional] [readonly] 
**type** | **str** | Identifies the block variant and determines which additional properties are present in it. | 
**tags** | **List[str]** | Semantic labels attached to this block. | [optional] [readonly] 
**operator** | **str** | The operator applied to the event. | 
**event_type** | **str** | The event type to check against. Required for &#x60;ofType&#x60; and not allowed for &#x60;connectedToSession&#x60;. | [optional] 
**matchers** | [**List[Block]**](Block.md) | Conditions on the event&#39;s attributes. All must pass. A bare &#x60;attribute&#x60; name refers to an event attribute. Not allowed for &#x60;connectedToSession&#x60;. In requests, each must be a &#x60;checkAttribute&#x60; block without &#x60;onFailure&#x60;. | [optional] 
**on_failure** | [**List[Block]**](Block.md) | Promotion blocks evaluated when this block fails or returns false. | [optional] 

## Example

```python
from talon_one.models.check_event_block_base import CheckEventBlockBase

# TODO update the JSON string below
json = "{}"
# create an instance of CheckEventBlockBase from a JSON string
check_event_block_base_instance = CheckEventBlockBase.from_json(json)
# print the JSON string representation of the object
print(CheckEventBlockBase.to_json())

# convert the object into a dict
check_event_block_base_dict = check_event_block_base_instance.to_dict()
# create an instance of CheckEventBlockBase from a dict
check_event_block_base_from_dict = CheckEventBlockBase.from_dict(check_event_block_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


