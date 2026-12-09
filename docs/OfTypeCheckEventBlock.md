# OfTypeCheckEventBlock

A variant of `CheckEventBlock` for the `ofType` operator, which checks the type of the event.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operator** | **str** | The operator applied to the event. Must be &#x60;ofType&#x60;. | [optional] 
**event_type** | **str** | The event type to check against. | 
**matchers** | [**List[Block]**](Block.md) | Conditions on the event&#39;s attributes. All must pass. A bare &#x60;attribute&#x60; name refers to an event attribute. In requests, each must be a &#x60;checkAttribute&#x60; block without &#x60;onFailure&#x60;. | [optional] 

## Example

```python
from talon_one.models.of_type_check_event_block import OfTypeCheckEventBlock

# TODO update the JSON string below
json = "{}"
# create an instance of OfTypeCheckEventBlock from a JSON string
of_type_check_event_block_instance = OfTypeCheckEventBlock.from_json(json)
# print the JSON string representation of the object
print(OfTypeCheckEventBlock.to_json())

# convert the object into a dict
of_type_check_event_block_dict = of_type_check_event_block_instance.to_dict()
# create an instance of OfTypeCheckEventBlock from a dict
of_type_check_event_block_from_dict = OfTypeCheckEventBlock.from_dict(of_type_check_event_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


