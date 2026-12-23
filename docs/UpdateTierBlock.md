# UpdateTierBlock


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique identifier for this block. | [optional] [readonly] 
**type** | **str** | Identifies the block variant and determines which additional properties are present in it. | 
**tags** | **List[str]** | Semantic labels attached to this block. | [optional] [readonly] 
**operator** | **str** | The action to perform. | 
**program** | [**UpdateTierBlock1Program**](UpdateTierBlock1Program.md) |  | [optional] 
**subledger** | **str** | The name of the subledger to update the tier in, if subledgers are enabled for the loyalty program. Can be empty if this block boosts the tier in the loyalty program&#39;s main ledger instead of a subledger. | 
**tier** | [**TierBlockReference**](TierBlockReference.md) | The tier to update. | 
**reason** | **str** | The reason for the tier update.  | 
**expiry_date** | **object** | Expiration date of the loyalty tier boost. | 

## Example

```python
from talon_one.models.update_tier_block import UpdateTierBlock

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateTierBlock from a JSON string
update_tier_block_instance = UpdateTierBlock.from_json(json)
# print the JSON string representation of the object
print(UpdateTierBlock.to_json())

# convert the object into a dict
update_tier_block_dict = update_tier_block_instance.to_dict()
# create an instance of UpdateTierBlock from a dict
update_tier_block_from_dict = UpdateTierBlock.from_dict(update_tier_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


