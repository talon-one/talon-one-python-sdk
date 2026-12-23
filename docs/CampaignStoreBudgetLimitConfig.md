# CampaignStoreBudgetLimitConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** | The limitable action to which this [budget limit](https://docs.talon.one/docs/product/campaigns/settings/manage-campaign-budgets) applies. For example: - &#x60;setDiscount&#x60; - &#x60;setDiscountEffect&#x60; - &#x60;createCoupon&#x60; - &#x60;redeemCoupon&#x60; - &#x60;createReferral&#x60; - &#x60;redeemReferral&#x60; - &#x60;createLoyaltyPoints&#x60; - &#x60;createLoyaltyPointsEffect&#x60; - &#x60;redeemLoyaltyPoints&#x60; - &#x60;redeemLoyaltyPointsEffect&#x60; - &#x60;awardGiveaway&#x60; - &#x60;customEffect&#x60; - &#x60;callApi&#x60; - &#x60;addFreeItemEffect&#x60;  | 
**limit** | **float** | The value to set for the limit. | 
**period** | **str** | The period on which the budget limit recurs. | [optional] 
**entities** | **List[str]** | The entity that this limit applies to. | 
**imported** | **bool** | Indicates whether this limit configuration is managed via a CSV file. | 

## Example

```python
from talon_one.models.campaign_store_budget_limit_config import CampaignStoreBudgetLimitConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignStoreBudgetLimitConfig from a JSON string
campaign_store_budget_limit_config_instance = CampaignStoreBudgetLimitConfig.from_json(json)
# print the JSON string representation of the object
print(CampaignStoreBudgetLimitConfig.to_json())

# convert the object into a dict
campaign_store_budget_limit_config_dict = campaign_store_budget_limit_config_instance.to_dict()
# create an instance of CampaignStoreBudgetLimitConfig from a dict
campaign_store_budget_limit_config_from_dict = CampaignStoreBudgetLimitConfig.from_dict(campaign_store_budget_limit_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


