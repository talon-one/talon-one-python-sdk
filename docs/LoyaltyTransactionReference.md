# LoyaltyTransactionReference

An addition transaction referenced by a deduction, with the points taken from it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transaction_uuid** | **UUID** | The identifier of the addition transaction in the loyalty ledger. | 
**amount** | **float** | The number of points deducted from this addition transaction. | 
**created** | **datetime** | The timestamp when the addition transaction was created. | 
**expiry_date** | **datetime** | The expiry date of the points in the addition transaction. This property is  returned only when the points have an expiry date.  | [optional] 

## Example

```python
from talon_one.models.loyalty_transaction_reference import LoyaltyTransactionReference

# TODO update the JSON string below
json = "{}"
# create an instance of LoyaltyTransactionReference from a JSON string
loyalty_transaction_reference_instance = LoyaltyTransactionReference.from_json(json)
# print the JSON string representation of the object
print(LoyaltyTransactionReference.to_json())

# convert the object into a dict
loyalty_transaction_reference_dict = loyalty_transaction_reference_instance.to_dict()
# create an instance of LoyaltyTransactionReference from a dict
loyalty_transaction_reference_from_dict = LoyaltyTransactionReference.from_dict(loyalty_transaction_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


