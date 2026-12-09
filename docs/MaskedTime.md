# MaskedTime

A time and the parts of it to compare. Use it as the `value` of `equals` or `not(equals)`, as list items with the same components for `oneOf` or `not(oneOf)`, or as both bounds of `within` or `not(within)`. For a day-of-week check, use it as the `attribute` of `oneOf` or `not(oneOf)`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **object** | The time to compare. | 
**components** | **List[str]** | The parts of &#x60;time&#x60; to compare: &#x60;year&#x60;, &#x60;month&#x60;, &#x60;day&#x60;, &#x60;hour&#x60; or &#x60;minute&#x60;. &#x60;equals&#x60; and &#x60;not(equals)&#x60; also accept &#x60;second&#x60; unless &#x60;timezoneInsensitive&#x60; is &#x60;true&#x60;. A day-of-week &#x60;attribute&#x60; uses &#x60;dayOfWeek&#x60;. | 

## Example

```python
from talon_one.models.masked_time import MaskedTime

# TODO update the JSON string below
json = "{}"
# create an instance of MaskedTime from a JSON string
masked_time_instance = MaskedTime.from_json(json)
# print the JSON string representation of the object
print(MaskedTime.to_json())

# convert the object into a dict
masked_time_dict = masked_time_instance.to_dict()
# create an instance of MaskedTime from a dict
masked_time_from_dict = MaskedTime.from_dict(masked_time_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


