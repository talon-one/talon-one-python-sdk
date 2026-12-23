# RuleFailureReason

Details about why a rule failed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **int** | The ID of the campaign that contains the rule that failed. | 
**campaign_name** | **str** | The name of the campaign that contains the rule that failed. | 
**ruleset_id** | **int** | The ID of the ruleset that contains the rule that failed. | 
**coupon_id** | **int** | The ID of the coupon that was being evaluated at the time of the rule failure. | [optional] 
**coupon_value** | **str** | The code of the coupon that was being evaluated at the time of the rule failure. | [optional] 
**referral_id** | **int** | The ID of the referral that was being evaluated at the time of the rule failure. | [optional] 
**referral_value** | **str** | The code of the referral that was being evaluated at the time of the rule failure. | [optional] 
**reward_id** | **int** | The ID of the reward that was being evaluated at the time of the rule failure. | [optional] 
**reward_integration_id** | **str** | The integration ID of the reward that was being evaluated at the time of the rule failure. | [optional] 
**rule_index** | **int** | The index of the rule that failed within the ruleset. | 
**rule_name** | **str** | The name of the rule that failed within the ruleset. | 
**condition_index** | **int** | The index of the condition that failed. | [optional] 
**effect_index** | **int** | The index of the effect that failed. | [optional] 
**details** | **str** | More details about the failure. | [optional] 
**evaluation_group_id** | **int** | The ID of the evaluation group. For more information, see [Managing campaign evaluation](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation). | [optional] 
**evaluation_group_mode** | **str** | The evaluation mode of the evaluation group. For more information, see [Managing campaign evaluation](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation). | [optional] 
**budget_action** | **str** | The limitable action of the budget limit that was reached. For example: - &#x60;setDiscount&#x60; - &#x60;setDiscountEffect&#x60; - &#x60;createCoupon&#x60; - &#x60;redeemCoupon&#x60; - &#x60;createReferral&#x60; - &#x60;redeemReferral&#x60; - &#x60;createLoyaltyPoints&#x60; - &#x60;createLoyaltyPointsEffect&#x60; - &#x60;redeemLoyaltyPoints&#x60; - &#x60;redeemLoyaltyPointsEffect&#x60; - &#x60;awardGiveaway&#x60; - &#x60;customEffect&#x60; - &#x60;callApi&#x60; - &#x60;addFreeItemEffect&#x60;  | [optional] 
**budget_limit** | **float** | The configured budget limit that was reached. | [optional] 
**budget_counter** | **float** | The value of the budget counter at the time the limit was reached. | [optional] 
**budget_delta** | **float** | The value that the budget counter was about to be increased by when the budget limit was reached. Adding this value to &#x60;budgetCounter&#x60; will exceed &#x60;budgetLimit&#x60;. | [optional] 
**budget_entities** | **List[str]** | The entities that the reached budget limit applies to. | [optional] 

## Example

```python
from talon_one.models.rule_failure_reason import RuleFailureReason

# TODO update the JSON string below
json = "{}"
# create an instance of RuleFailureReason from a JSON string
rule_failure_reason_instance = RuleFailureReason.from_json(json)
# print the JSON string representation of the object
print(RuleFailureReason.to_json())

# convert the object into a dict
rule_failure_reason_dict = rule_failure_reason_instance.to_dict()
# create an instance of RuleFailureReason from a dict
rule_failure_reason_from_dict = RuleFailureReason.from_dict(rule_failure_reason_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


