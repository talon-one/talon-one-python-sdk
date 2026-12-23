# UpdateTierBlock1Program

The loyalty program of the tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The ID of the loyalty program. | 
**name** | **str** | The internal name of the loyalty program. | [optional] [readonly] 
**title** | **str** | The display name of the loyalty program. | [optional] [readonly] 

## Example

```python
from talon_one.models.update_tier_block1_program import UpdateTierBlock1Program

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateTierBlock1Program from a JSON string
update_tier_block1_program_instance = UpdateTierBlock1Program.from_json(json)
# print the JSON string representation of the object
print(UpdateTierBlock1Program.to_json())

# convert the object into a dict
update_tier_block1_program_dict = update_tier_block1_program_instance.to_dict()
# create an instance of UpdateTierBlock1Program from a dict
update_tier_block1_program_from_dict = UpdateTierBlock1Program.from_dict(update_tier_block1_program_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


