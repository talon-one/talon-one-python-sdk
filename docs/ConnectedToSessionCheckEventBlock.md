# ConnectedToSessionCheckEventBlock

A variant of `CheckEventBlock` for the `connectedToSession` operator, which checks whether the event has a connected session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operator** | **str** | The operator applied to the event. Must be &#x60;connectedToSession&#x60;. | [optional] 

## Example

```python
from talon_one.models.connected_to_session_check_event_block import ConnectedToSessionCheckEventBlock

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectedToSessionCheckEventBlock from a JSON string
connected_to_session_check_event_block_instance = ConnectedToSessionCheckEventBlock.from_json(json)
# print the JSON string representation of the object
print(ConnectedToSessionCheckEventBlock.to_json())

# convert the object into a dict
connected_to_session_check_event_block_dict = connected_to_session_check_event_block_instance.to_dict()
# create an instance of ConnectedToSessionCheckEventBlock from a dict
connected_to_session_check_event_block_from_dict = ConnectedToSessionCheckEventBlock.from_dict(connected_to_session_check_event_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


