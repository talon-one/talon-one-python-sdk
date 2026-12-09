# WithinCheckAttributeBlock1Start

The start of the range for `within` and `not(within)`. A time (RFC3339 timestamp, attribute reference, or relative or rounded time object) or a `MaskedTime` object. The values for `start` and `end` must both be times, or both be `MaskedTime` objects with the same `components`, either `[\"month\", \"day\"]` or `[\"hour\", \"minute\"]`. With `[\"hour\", \"minute\"]`, `time` must be an RFC3339 timestamp.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **object** | The time to compare. | 
**components** | **List[str]** | The parts of &#x60;time&#x60; to compare: &#x60;year&#x60;, &#x60;month&#x60;, &#x60;day&#x60;, &#x60;hour&#x60; or &#x60;minute&#x60;. &#x60;equals&#x60; and &#x60;not(equals)&#x60; also accept &#x60;second&#x60; unless &#x60;timezoneInsensitive&#x60; is &#x60;true&#x60;. A day-of-week &#x60;attribute&#x60; uses &#x60;dayOfWeek&#x60;. | 

## Example

```python
from talon_one.models.within_check_attribute_block1_start import WithinCheckAttributeBlock1Start

# TODO update the JSON string below
json = "{}"
# create an instance of WithinCheckAttributeBlock1Start from a JSON string
within_check_attribute_block1_start_instance = WithinCheckAttributeBlock1Start.from_json(json)
# print the JSON string representation of the object
print(WithinCheckAttributeBlock1Start.to_json())

# convert the object into a dict
within_check_attribute_block1_start_dict = within_check_attribute_block1_start_instance.to_dict()
# create an instance of WithinCheckAttributeBlock1Start from a dict
within_check_attribute_block1_start_from_dict = WithinCheckAttributeBlock1Start.from_dict(within_check_attribute_block1_start_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


