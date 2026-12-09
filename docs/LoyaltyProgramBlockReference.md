# LoyaltyProgramBlockReference


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The ID of the loyalty program. | 
**name** | **str** | The internal name of the loyalty program. | [optional] [readonly] 
**title** | **str** | The display name of the loyalty program. | [optional] [readonly] 

## Example

```python
from talon_one.models.loyalty_program_block_reference import LoyaltyProgramBlockReference

# TODO update the JSON string below
json = "{}"
# create an instance of LoyaltyProgramBlockReference from a JSON string
loyalty_program_block_reference_instance = LoyaltyProgramBlockReference.from_json(json)
# print the JSON string representation of the object
print(LoyaltyProgramBlockReference.to_json())

# convert the object into a dict
loyalty_program_block_reference_dict = loyalty_program_block_reference_instance.to_dict()
# create an instance of LoyaltyProgramBlockReference from a dict
loyalty_program_block_reference_from_dict = LoyaltyProgramBlockReference.from_dict(loyalty_program_block_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


