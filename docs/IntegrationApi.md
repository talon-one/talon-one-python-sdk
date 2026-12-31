# talon_one.IntegrationApi

All URIs are relative to *https://yourbaseurl.talon.one*

Method | HTTP request | Description
------------- | ------------- | -------------
[**activate_loyalty_points**](IntegrationApi.md#activate_loyalty_points) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/activate_points | Activate loyalty points
[**best_prior_price**](IntegrationApi.md#best_prior_price) | **POST** /v1/best_prior_price | Fetch best prior price
[**create_audience_v2**](IntegrationApi.md#create_audience_v2) | **POST** /v2/audiences | Create audience
[**create_coupon_reservation**](IntegrationApi.md#create_coupon_reservation) | **POST** /v1/coupon_reservations/{couponValue} | Create coupon reservation
[**create_referral**](IntegrationApi.md#create_referral) | **POST** /v1/referrals | Create referral code for an advocate
[**create_referrals_for_multiple_advocates**](IntegrationApi.md#create_referrals_for_multiple_advocates) | **POST** /v1/referrals_for_multiple_advocates | Create referral codes for multiple advocates
[**delete_audience_memberships_v2**](IntegrationApi.md#delete_audience_memberships_v2) | **DELETE** /v2/audiences/{audienceId}/memberships | Delete audience memberships
[**delete_audience_v2**](IntegrationApi.md#delete_audience_v2) | **DELETE** /v2/audiences/{audienceId} | Delete audience
[**delete_coupon_reservation**](IntegrationApi.md#delete_coupon_reservation) | **DELETE** /v1/coupon_reservations/{couponValue} | Delete coupon reservations
[**delete_customer_data**](IntegrationApi.md#delete_customer_data) | **DELETE** /v1/customer_data/{integrationId} | Delete customer&#39;s personal data
[**delete_loyalty_transactions_from_ledgers**](IntegrationApi.md#delete_loyalty_transactions_from_ledgers) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/delete_transactions | Delete customer&#39;s transactions from loyalty ledgers
[**generate_loyalty_card**](IntegrationApi.md#generate_loyalty_card) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/cards | Generate loyalty card
[**get_customer_achievement_history**](IntegrationApi.md#get_customer_achievement_history) | **GET** /v1/customer_profiles/{integrationId}/achievements/{achievementId} | List customer&#39;s achievement history
[**get_customer_achievements**](IntegrationApi.md#get_customer_achievements) | **GET** /v1/customer_profiles/{integrationId}/achievements | List customer&#39;s available achievements
[**get_customer_inventory**](IntegrationApi.md#get_customer_inventory) | **GET** /v1/customer_profiles/{integrationId}/inventory | List customer data
[**get_customer_rewards**](IntegrationApi.md#get_customer_rewards) | **GET** /v1/customer_profiles/{integrationId}/rewards | List customer&#39;s rewards
[**get_customer_session**](IntegrationApi.md#get_customer_session) | **GET** /v2/customer_sessions/{customerSessionId} | Get customer session
[**get_event_v3**](IntegrationApi.md#get_event_v3) | **GET** /v3/events/{integrationId} | Get advanced event
[**get_loyalty_balances**](IntegrationApi.md#get_loyalty_balances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/balances | Get customer&#39;s loyalty balances
[**get_loyalty_card_balances**](IntegrationApi.md#get_loyalty_card_balances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/balances | Get card&#39;s point balances
[**get_loyalty_card_points**](IntegrationApi.md#get_loyalty_card_points) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/points | List card&#39;s unused loyalty points
[**get_loyalty_card_transactions**](IntegrationApi.md#get_loyalty_card_transactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/transactions | List card&#39;s transactions
[**get_loyalty_program_profile_points**](IntegrationApi.md#get_loyalty_program_profile_points) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/points | List customer&#39;s unused loyalty points
[**get_loyalty_program_profile_transactions**](IntegrationApi.md#get_loyalty_program_profile_transactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/transactions | List customer&#39;s loyalty transactions
[**get_reserved_customers**](IntegrationApi.md#get_reserved_customers) | **GET** /v1/coupon_reservations/customerprofiles/{couponValue} | List customers that have this coupon reserved
[**integration_get_all_campaigns**](IntegrationApi.md#integration_get_all_campaigns) | **GET** /v1/integration/campaigns | List all running campaigns
[**integration_rewards_catalog**](IntegrationApi.md#integration_rewards_catalog) | **GET** /v1/rewards/catalog | List rewards in the catalog
[**integration_update_loyalty_card**](IntegrationApi.md#integration_update_loyalty_card) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/update | Update loyalty card
[**join_loyalty_program**](IntegrationApi.md#join_loyalty_program) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/join | Join customer profile to loyalty program
[**link_loyalty_card_to_profile**](IntegrationApi.md#link_loyalty_card_to_profile) | **POST** /v2/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/link_profile | Link customer profile to card
[**reopen_customer_session**](IntegrationApi.md#reopen_customer_session) | **PUT** /v2/customer_sessions/{customerSessionId}/reopen | Reopen customer session
[**return_cart_items**](IntegrationApi.md#return_cart_items) | **POST** /v2/customer_sessions/{customerSessionId}/returns | Return cart items
[**sync_catalog**](IntegrationApi.md#sync_catalog) | **PUT** /v1/catalogs/{catalogId}/sync | Sync cart item catalog
[**track_event_v2**](IntegrationApi.md#track_event_v2) | **POST** /v2/events | Track event
[**track_event_v3**](IntegrationApi.md#track_event_v3) | **POST** /v3/events | Track advanced event
[**unlink_loyalty_card_from_profile**](IntegrationApi.md#unlink_loyalty_card_from_profile) | **POST** /v2/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/unlink_profile | Unlink customer profile from a loyalty card
[**unlock_reward**](IntegrationApi.md#unlock_reward) | **POST** /v1/rewards/{rewardId}/unlock | Unlock a reward
[**update_audience_customers_attributes**](IntegrationApi.md#update_audience_customers_attributes) | **PUT** /v2/audience_customers/{audienceId}/attributes | Update profile attributes for all customers in audience
[**update_audience_v2**](IntegrationApi.md#update_audience_v2) | **PUT** /v2/audiences/{audienceId} | Update audience name
[**update_customer_profile_audiences**](IntegrationApi.md#update_customer_profile_audiences) | **POST** /v2/customer_audiences | Update multiple customer profiles&#39; audiences
[**update_customer_profile_v2**](IntegrationApi.md#update_customer_profile_v2) | **PUT** /v2/customer_profiles/{integrationId} | Update customer profile
[**update_customer_profiles_v2**](IntegrationApi.md#update_customer_profiles_v2) | **PUT** /v2/customer_profiles | Update multiple customer profiles
[**update_customer_session_v2**](IntegrationApi.md#update_customer_session_v2) | **PUT** /v2/customer_sessions/{customerSessionId} | Update customer session


# **activate_loyalty_points**
> ActivateLoyaltyPointsResponse activate_loyalty_points(loyalty_program_id, activate_loyalty_points)

Activate loyalty points

Activate points when a defined action occurs.

You can activate pending points using one of the following parameters:
- `sessionId`: Activates all points earned in the specified session. 
- `transactionUUIDs`: Activates points earned in the transactions specified by the 
given UUIDs. 


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.activate_loyalty_points import ActivateLoyaltyPoints
from talon_one.models.activate_loyalty_points_response import ActivateLoyaltyPointsResponse
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | The identifier for the loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    activate_loyalty_points = {transactionUUIDs=[8f1a8d7c-9c3e-4a5e-9f0d-2c5f7a3b1cde, 12b3c456-78d9-4e0f-a1b2-3456789abcde]} # ActivateLoyaltyPoints | body

    try:
        # Activate loyalty points
        api_response = api_instance.activate_loyalty_points(loyalty_program_id, activate_loyalty_points)
        print("The response of IntegrationApi->activate_loyalty_points:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->activate_loyalty_points: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| The identifier for the loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **activate_loyalty_points** | [**ActivateLoyaltyPoints**](ActivateLoyaltyPoints.md)| body | 

### Return type

[**ActivateLoyaltyPointsResponse**](ActivateLoyaltyPointsResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **best_prior_price**
> List[BestPriorPrice] best_prior_price(best_prior_price_request)

Fetch best prior price

Returns the best prior price based on price records (historical price data) for the specified SKUs within a defined timeframe.

For more information, see the [docs](https://docs.talon.one/docs/dev/integration-guides/best-prior-price).


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.best_prior_price import BestPriorPrice
from talon_one.models.best_prior_price_request import BestPriorPriceRequest
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    best_prior_price_request = talon_one.BestPriorPriceRequest() # BestPriorPriceRequest | body

    try:
        # Fetch best prior price
        api_response = api_instance.best_prior_price(best_prior_price_request)
        print("The response of IntegrationApi->best_prior_price:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->best_prior_price: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **best_prior_price_request** | [**BestPriorPriceRequest**](BestPriorPriceRequest.md)| body | 

### Return type

[**List[BestPriorPrice]**](BestPriorPrice.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_audience_v2**
> Audience create_audience_v2(new_audience)

Create audience

Create an audience. The audience can be created directly from scratch or can
come from third party platforms.

> [!note] Audiences can also be created from scratch via the Campaign
Manager. See the [docs](https://docs.talon.one/docs/product/audiences/creating-audiences).

To create an audience from an existing audience from a [technology
partner](https://docs.talon.one/docs/dev/technology-partners/overview):

1. Set the `integration` property to `mparticle`, `segment` etc., depending
on a third-party platform.
1. Set `integrationId` to the ID of this audience in a third-party platform.

To create an audience from an existing audience in another platform:

1. Do not use the `integration` property.
1. Set `integrationId` to the ID of this audience in the 3rd-party platform.

To create an audience from scratch, only set the `name` property.

Once you create your first audience, audience-specific rule conditions are
enabled in the Rule Builder.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.audience import Audience
from talon_one.models.new_audience import NewAudience
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    new_audience = {"name":"VIP Customers","description":"Customers with high lifetime value and frequent purchases","sandbox":false,"createdIn3rdParty":false} # NewAudience | body

    try:
        # Create audience
        api_response = api_instance.create_audience_v2(new_audience)
        print("The response of IntegrationApi->create_audience_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->create_audience_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_audience** | [**NewAudience**](NewAudience.md)| body | 

### Return type

[**Audience**](Audience.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**409** | Conflict. An Audience with this ID already exists for this integration. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_coupon_reservation**
> CouponWithReservations create_coupon_reservation(coupon_value, coupon_reservations)

Create coupon reservation

Create a coupon reservation for the specified customer profiles on the
specified coupon.

You can also create a reservation via the Campaign Manager using the
[Create coupon code
reservation](https://docs.talon.one/docs/product/rules/effects/using-effects#reserving-a-coupon-code)
effect.

> [!note] **Note**
> - If the **Reservation mandatory** option was selected when creating the
>   specified coupon, the endpoint creates a **hard** reservation, meaning only users who have
>   this coupon code reserved can redeem it.
>
>   Otherwise, the endpoint creates a **soft** reservation, meaning the coupon
>   is associated with the specified customer profiles (they show up when using
>   the [List customer data](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/getCustomerInventory)
>   endpoint), but any user can redeem it.
>
>   This can be useful, for example, to display a _coupon wallet_ for customers
>   when they visit your store.
> - If the **Coupon visibility** option was selected when creating the
>   specified coupon, the coupon code is implicitly soft-reserved for all customers, and the code
>   will be returned for all customer profiles in the [List customer
>   data](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/getCustomerInventory) endpoint.
> - This endpoint overrides the coupon reservation limit set when
>   [the coupon is created](https://docs.talon.one/docs/product/campaigns/coupons/creating-coupons).

To ensure that coupons cannot be reserved after the reservation limit is
reached, use the [Create coupon code
reservation](https://docs.talon.one/docs/product/rules/effects/using-effects#reserving-a-coupon-code)
effect in the Rule Builder and the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2)
endpoint.

To delete a reservation, use the
[Delete reservation](https://docs.talon.one/integration-api#tag/Coupons/operation/deleteCouponReservation) endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.coupon_reservations import CouponReservations
from talon_one.models.coupon_with_reservations import CouponWithReservations
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    coupon_value = 'coupon_value_example' # str | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `SUMMER25%OFF` as `SUMMER25%25OFF`. 
    coupon_reservations = talon_one.CouponReservations() # CouponReservations | body

    try:
        # Create coupon reservation
        api_response = api_instance.create_coupon_reservation(coupon_value, coupon_reservations)
        print("The response of IntegrationApi->create_coupon_reservation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->create_coupon_reservation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_value** | **str**| The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;SUMMER25%OFF&#x60; as &#x60;SUMMER25%25OFF&#x60;.  | 
 **coupon_reservations** | [**CouponReservations**](CouponReservations.md)| body | 

### Return type

[**CouponWithReservations**](CouponWithReservations.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_referral**
> Referral create_referral(new_referral)

Create referral code for an advocate

Creates a referral code for an advocate. The code will be valid for the
referral campaign for which is created, indicated in the `campaignId`
parameter, and will be associated with the profile specified in the
`advocateProfileIntegrationId` parameter as the advocate's profile.

> [!note] Any [referral limits](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-budgets#referral-limits)
> set are ignored when you use this endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.new_referral import NewReferral
from talon_one.models.referral import Referral
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    new_referral = talon_one.NewReferral() # NewReferral | body

    try:
        # Create referral code for an advocate
        api_response = api_instance.create_referral(new_referral)
        print("The response of IntegrationApi->create_referral:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->create_referral: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_referral** | [**NewReferral**](NewReferral.md)| body | 

### Return type

[**Referral**](Referral.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_referrals_for_multiple_advocates**
> CreateReferralsForMultipleAdvocates201Response create_referrals_for_multiple_advocates(new_referrals_for_multiple_advocates, silent=silent)

Create referral codes for multiple advocates

Creates unique referral codes for multiple advocates. The code will be valid
for the referral campaign for which it is created, indicated in the
`campaignId` parameter, and one referral code will be associated with one
advocate using the profile specified in the `advocateProfileIntegrationId`
parameter as the advocate's profile.

> [!note] Any [referral limits](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-budgets#referral-limits)
> set are ignored when you use this endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.create_referrals_for_multiple_advocates201_response import CreateReferralsForMultipleAdvocates201Response
from talon_one.models.new_referrals_for_multiple_advocates import NewReferralsForMultipleAdvocates
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    new_referrals_for_multiple_advocates = talon_one.NewReferralsForMultipleAdvocates() # NewReferralsForMultipleAdvocates | body
    silent = 'yes' # str | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional) (default to 'yes')

    try:
        # Create referral codes for multiple advocates
        api_response = api_instance.create_referrals_for_multiple_advocates(new_referrals_for_multiple_advocates, silent=silent)
        print("The response of IntegrationApi->create_referrals_for_multiple_advocates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->create_referrals_for_multiple_advocates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_referrals_for_multiple_advocates** | [**NewReferralsForMultipleAdvocates**](NewReferralsForMultipleAdvocates.md)| body | 
 **silent** | **str**| Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [optional] [default to &#39;yes&#39;]

### Return type

[**CreateReferralsForMultipleAdvocates201Response**](CreateReferralsForMultipleAdvocates201Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**204** | No Content |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_audience_memberships_v2**
> delete_audience_memberships_v2(audience_id)

Delete audience memberships

Remove all members from this audience.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    audience_id = 56 # int | The ID of the audience.

    try:
        # Delete audience memberships
        api_instance.delete_audience_memberships_v2(audience_id)
    except Exception as e:
        print("Exception when calling IntegrationApi->delete_audience_memberships_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **int**| The ID of the audience. | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_audience_v2**
> delete_audience_v2(audience_id)

Delete audience

Delete an audience.

> [!warning] This endpoint also removes any associations recorded between a
customer profile and this audience.

> [!note] Audiences can also be deleted via the Campaign Manager. See the
[docs](https://docs.talon.one/docs/product/audiences/managing-audiences#deleting-an-audience).

The audience isn't deleted if any experiment variant uses it.
The response identifies each blocking experiment by its Campaign
Manager path.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    audience_id = 56 # int | The ID of the audience.

    try:
        # Delete audience
        api_instance.delete_audience_v2(audience_id)
    except Exception as e:
        print("Exception when calling IntegrationApi->delete_audience_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **int**| The ID of the audience. | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**409** | Conflict. The audience is used by one or more experiments. Each &#x60;errors[].source.resource&#x60; value contains the Campaign Manager path of a blocking experiment.  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_coupon_reservation**
> delete_coupon_reservation(coupon_value, coupon_reservations)

Delete coupon reservations

Remove all the coupon reservations from the provided customer profile integration IDs and the provided
coupon code.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.coupon_reservations import CouponReservations
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    coupon_value = 'coupon_value_example' # str | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `SUMMER25%OFF` as `SUMMER25%25OFF`. 
    coupon_reservations = talon_one.CouponReservations() # CouponReservations | body

    try:
        # Delete coupon reservations
        api_instance.delete_coupon_reservation(coupon_value, coupon_reservations)
    except Exception as e:
        print("Exception when calling IntegrationApi->delete_coupon_reservation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_value** | **str**| The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;SUMMER25%OFF&#x60; as &#x60;SUMMER25%25OFF&#x60;.  | 
 **coupon_reservations** | [**CouponReservations**](CouponReservations.md)| body | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_customer_data**
> delete_customer_data(integration_id)

Delete customer's personal data

Delete all attributes on the customer profile and on entities that reference
this customer profile.

> [!warning] **Warning**
> - Customer data is deleted from all Applications in the
>   [environment](https://docs.talon.one/docs/product/applications/overview#application-environments)
>   that the API key belongs to. For example, if you use this endpoint with an API key that belongs
>   to a sandbox Application, customer data will be deleted from all sandbox Applications.
>   This is because customer data is shared between Applications from the same environment.
> - To preserve performance, we recommend avoiding deleting customer data
>   during peak-traffic hours.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application's customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 

    try:
        # Delete customer's personal data
        api_instance.delete_customer_data(integration_id)
    except Exception as e:
        print("Exception when calling IntegrationApi->delete_customer_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_loyalty_transactions_from_ledgers**
> delete_loyalty_transactions_from_ledgers(loyalty_program_id, integration_id, delete_loyalty_transactions_request)

Delete customer's transactions from loyalty ledgers

Delete a customer's transactions in all loyalty ledgers or a specified ledger.

> [!note] To retrieve loyalty transaction logs for a specific customer in a given loyalty program,
> use the [List customer's loyalty transactions](https://docs.talon.one/integration-api#tag/Loyalty/operation/getLoyaltyProgramProfileTransactions)
> endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.delete_loyalty_transactions_request import DeleteLoyaltyTransactionsRequest
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    integration_id = 'integration_id_example' # str | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application's customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 
    delete_loyalty_transactions_request = talon_one.DeleteLoyaltyTransactionsRequest() # DeleteLoyaltyTransactionsRequest | 

    try:
        # Delete customer's transactions from loyalty ledgers
        api_instance.delete_loyalty_transactions_from_ledgers(loyalty_program_id, integration_id, delete_loyalty_transactions_request)
    except Exception as e:
        print("Exception when calling IntegrationApi->delete_loyalty_transactions_from_ledgers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **integration_id** | **str**| The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | 
 **delete_loyalty_transactions_request** | [**DeleteLoyaltyTransactionsRequest**](DeleteLoyaltyTransactionsRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generate_loyalty_card**
> LoyaltyCard generate_loyalty_card(loyalty_program_id, generate_loyalty_card)

Generate loyalty card

Generate a loyalty card in a specified [card-based loyalty
program](https://docs.talon.one/docs/product/loyalty-programs/card-based/card-based-overview).

To link the card to one or more customer profiles, use the
`customerProfileIds` parameter in the request body.

> [!note] **Note**
> - The number of customer profiles linked to the loyalty card cannot exceed
>   the loyalty program's `usersPerCardLimit`. To find the program's limit, use
>   the [Get loyalty program](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyProgram)
>   endpoint.
> - If the loyalty program has a defined code format, it will be used for the
>   loyalty card identifier.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.generate_loyalty_card import GenerateLoyaltyCard
from talon_one.models.loyalty_card import LoyaltyCard
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    generate_loyalty_card = talon_one.GenerateLoyaltyCard() # GenerateLoyaltyCard | body

    try:
        # Generate loyalty card
        api_response = api_instance.generate_loyalty_card(loyalty_program_id, generate_loyalty_card)
        print("The response of IntegrationApi->generate_loyalty_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->generate_loyalty_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **generate_loyalty_card** | [**GenerateLoyaltyCard**](GenerateLoyaltyCard.md)| body | 

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_customer_achievement_history**
> GetCustomerAchievementHistory200Response get_customer_achievement_history(integration_id, achievement_id, progress_status=progress_status, start_date=start_date, end_date=end_date, page_size=page_size, skip=skip)

List customer's achievement history

Retrieve the full progress history of a customer in a specific achievement,
including all past and current periods of a recurring achievement.

Each entry represents one progress period the customer has started
(`inprogress`, `completed`, or `expired`) and includes progress details such
as `progressTrackerId`, `progress`, `status`, `startDate`, `completionDate`,
and `endDate`. If the customer has never started the achievement, `data` is
empty.

Results are sorted by `startDate` in descending order (most recent first).

> [!note] Use this endpoint to audit or display a customer's progress across
> past and current periods of a single achievement. To list all achievements
> available to a customer, including achievements they have not started yet,
> along with each achievement's configuration and current-period progress
> only, use the [List customer's available achievements](https://docs.talon.one/integration-api#tag/Achievements/operation/getCustomerAchievements)
> endpoint instead.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_customer_achievement_history200_response import GetCustomerAchievementHistory200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    achievement_id = 56 # int | The achievement identifier. 
    progress_status = ['progress_status_example'] # List[str] | Filter by the customer's progress status in each period: - `inprogress`: The customer has started the achievement in that period and has not yet reached the target. - `completed`: The customer reached the target in that period. - `expired`: The period ended before the customer reached the target.  (optional)
    start_date = '2013-10-20T19:20:30+01:00' # datetime | Filter results to only include progress periods that started on or after this RFC3339 timestamp (`startDate` >= value).  (optional)
    end_date = '2013-10-20T19:20:30+01:00' # datetime | Filter results to only include progress periods that end on or before this RFC3339 timestamp (`endDate` <= value).  (optional)
    page_size = 1000 # int | The number of items in the response. (optional) (default to 1000)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)

    try:
        # List customer's achievement history
        api_response = api_instance.get_customer_achievement_history(integration_id, achievement_id, progress_status=progress_status, start_date=start_date, end_date=end_date, page_size=page_size, skip=skip)
        print("The response of IntegrationApi->get_customer_achievement_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_customer_achievement_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | 
 **achievement_id** | **int**| The achievement identifier.  | 
 **progress_status** | [**List[str]**](str.md)| Filter by the customer&#39;s progress status in each period: - &#x60;inprogress&#x60;: The customer has started the achievement in that period and has not yet reached the target. - &#x60;completed&#x60;: The customer reached the target in that period. - &#x60;expired&#x60;: The period ended before the customer reached the target.  | [optional] 
 **start_date** | **datetime**| Filter results to only include progress periods that started on or after this RFC3339 timestamp (&#x60;startDate&#x60; &gt;&#x3D; value).  | [optional] 
 **end_date** | **datetime**| Filter results to only include progress periods that end on or before this RFC3339 timestamp (&#x60;endDate&#x60; &lt;&#x3D; value).  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 1000]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 

### Return type

[**GetCustomerAchievementHistory200Response**](GetCustomerAchievementHistory200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_customer_achievements**
> GetCustomerAchievements200Response get_customer_achievements(integration_id, campaign_ids=campaign_ids, achievement_ids=achievement_ids, achievement_status=achievement_status, current_progress_status=current_progress_status, page_size=page_size, skip=skip)

List customer's available achievements

Retrieve the achievements available to a customer and their current progress
in each. Use this endpoint, for example, to build an achievements page where customers can
browse achievements and track their progress.

An achievement is returned if it is connected to the Application and
referenced in a rule of a running campaign, whether or not the customer
has started it. By default, only active achievements are returned. To
include scheduled achievements, use the `achievementStatus` parameter.

Each achievement appears only once, with the customer's progress in the
current period. The response does not include progress from past periods
of recurring achievements. When a period ends, the achievement's entry shows
the customer's progress in the new period, or `not_started` if the customer
has not made progress in it yet.

To retrieve the customer's progress in all past and current periods of an
achievement, use the [List customer's achievement history](https://docs.talon.one/integration-api#tag/Achievements/operation/getCustomerAchievementHistory)
endpoint. Future periods have no progress, so neither endpoint returns them.

Results are sorted by achievement ID in ascending order.

> [!note] The [List customer data](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/getCustomerInventory)
> endpoint also returns achievement data when `achievements=true`, but with a
> different scope and structure:
> - It returns only the achievements the customer has started, completed, or
>  that have expired for them, one entry per progress record. Achievements the
>  customer has not started are not returned.
> - The results cannot be filtered or paginated.
>
> Use this endpoint when you need the customer's achievement progress
> together with other customer data, such as loyalty or coupons, in a single request.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_customer_achievements200_response import GetCustomerAchievements200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update   themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    campaign_ids = ['campaign_ids_example'] # List[str] | Filter by one or more Campaign IDs, separated by a comma. Only achievements referenced in at least one rule of the specified running campaigns are returned.  **Note:** If no campaigns are specified, data for all running campaigns in the Application is returned.  (optional)
    achievement_ids = ['achievement_ids_example'] # List[str] | Filter by one or more Achievement IDs, separated by a comma.  **Note:** If no achievements are specified, data for all the achievements in the Application is returned.  (optional)
    achievement_status = ['achievement_status_example'] # List[str] | Filter by the status of the achievement:  - `active`: Currently open for participation (`fixedStartDate` is not   set or in the past, and `endDate` is not set or in the future). - `scheduled`: Starts in the future (`fixedStartDate` is in the future).  **Note:** If not specified, only `active` achievements are returned.  (optional)
    current_progress_status = ['current_progress_status_example'] # List[str] | Filter by the customer's current progress status in the achievement:  - `inprogress`: The customer has started the achievement in the current   period and has not yet reached the `target`. - `completed`: The customer has reached the `target` in the current   period. - `not_started`: The customer has not started the achievement yet, or   the previous period of a recurring achievement has ended and they have   not made progress in the new period yet.  (optional)
    page_size = 1000 # int | The number of items in the response. (optional) (default to 1000)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)

    try:
        # List customer's available achievements
        api_response = api_instance.get_customer_achievements(integration_id, campaign_ids=campaign_ids, achievement_ids=achievement_ids, achievement_status=achievement_status, current_progress_status=current_progress_status, page_size=page_size, skip=skip)
        print("The response of IntegrationApi->get_customer_achievements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_customer_achievements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update   themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | 
 **campaign_ids** | [**List[str]**](str.md)| Filter by one or more Campaign IDs, separated by a comma. Only achievements referenced in at least one rule of the specified running campaigns are returned.  **Note:** If no campaigns are specified, data for all running campaigns in the Application is returned.  | [optional] 
 **achievement_ids** | [**List[str]**](str.md)| Filter by one or more Achievement IDs, separated by a comma.  **Note:** If no achievements are specified, data for all the achievements in the Application is returned.  | [optional] 
 **achievement_status** | [**List[str]**](str.md)| Filter by the status of the achievement:  - &#x60;active&#x60;: Currently open for participation (&#x60;fixedStartDate&#x60; is not   set or in the past, and &#x60;endDate&#x60; is not set or in the future). - &#x60;scheduled&#x60;: Starts in the future (&#x60;fixedStartDate&#x60; is in the future).  **Note:** If not specified, only &#x60;active&#x60; achievements are returned.  | [optional] 
 **current_progress_status** | [**List[str]**](str.md)| Filter by the customer&#39;s current progress status in the achievement:  - &#x60;inprogress&#x60;: The customer has started the achievement in the current   period and has not yet reached the &#x60;target&#x60;. - &#x60;completed&#x60;: The customer has reached the &#x60;target&#x60; in the current   period. - &#x60;not_started&#x60;: The customer has not started the achievement yet, or   the previous period of a recurring achievement has ended and they have   not made progress in the new period yet.  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 1000]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 

### Return type

[**GetCustomerAchievements200Response**](GetCustomerAchievements200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_customer_inventory**
> CustomerInventory get_customer_inventory(integration_id, profile=profile, referrals=referrals, coupons=coupons, loyalty=loyalty, giveaways=giveaways, achievements=achievements, unlocked_rewards=unlocked_rewards)

List customer data

Return a snapshot of the customer profile including the entities referencing this customer
profile's `integrationId`. Typical entities returned are: customer profile information, referral codes,
loyalty points, loyalty cards, reserved coupons and achievements. 

> [!note] Reserved coupons also include redeemed coupons.

When `achievements=true`, the `achievements` array contains the customer's progress 
in the achievements they have participated in. Only achievements the customer 
has started are returned, whether they are in progress, completed, or expired. 

Recurring achievements can appear more than once, once per iteration. The 
achievements cannot be filtered or paginated.

> [!note] To list all the achievements available to the customer, including the ones
> they have not started, and to filter or paginate the results, use the [List customer's available achievements](https://docs.talon.one/integration-api#tag/Achievements/operation/getCustomerAchievements)
> endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.customer_inventory import CustomerInventory
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application's customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 
    profile = True # bool | Set to `true` to include customer profile information in the response. (optional)
    referrals = True # bool | Set to `true` to include referral information in the response. (optional)
    coupons = True # bool | Set to `true` to include coupon information in the response. (optional)
    loyalty = True # bool | Set to `true` to include loyalty information in the response. (optional)
    giveaways = True # bool | Set to `true` to include giveaways information in the response. (optional)
    achievements = True # bool | Set to `true` to include the customer's progress in achievements in the  response. Only achievements the customer has started are returned, whether  they are in progress, completed, or expired.  Recurring achievements can appear more than once, once per iteration. The  achievements cannot be filtered or paginated.  (optional)
    unlocked_rewards = True # bool | The instances of this reward that the customer has unlocked but not used. Expired customer rewards are not returned. (optional)

    try:
        # List customer data
        api_response = api_instance.get_customer_inventory(integration_id, profile=profile, referrals=referrals, coupons=coupons, loyalty=loyalty, giveaways=giveaways, achievements=achievements, unlocked_rewards=unlocked_rewards)
        print("The response of IntegrationApi->get_customer_inventory:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_customer_inventory: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | 
 **profile** | **bool**| Set to &#x60;true&#x60; to include customer profile information in the response. | [optional] 
 **referrals** | **bool**| Set to &#x60;true&#x60; to include referral information in the response. | [optional] 
 **coupons** | **bool**| Set to &#x60;true&#x60; to include coupon information in the response. | [optional] 
 **loyalty** | **bool**| Set to &#x60;true&#x60; to include loyalty information in the response. | [optional] 
 **giveaways** | **bool**| Set to &#x60;true&#x60; to include giveaways information in the response. | [optional] 
 **achievements** | **bool**| Set to &#x60;true&#x60; to include the customer&#39;s progress in achievements in the  response. Only achievements the customer has started are returned, whether  they are in progress, completed, or expired.  Recurring achievements can appear more than once, once per iteration. The  achievements cannot be filtered or paginated.  | [optional] 
 **unlocked_rewards** | **bool**| The instances of this reward that the customer has unlocked but not used. Expired customer rewards are not returned. | [optional] 

### Return type

[**CustomerInventory**](CustomerInventory.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_customer_rewards**
> GetCustomerRewards200Response get_customer_rewards(integration_id, status=status, page_size=page_size, skip=skip, with_total_result_size=with_total_result_size)

List customer's rewards

List the rewards held by a given customer profile. This includes shared rewards
unlocked with a loyalty card linked to the customer.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_customer_rewards200_response import GetCustomerRewards200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be:  - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID. 
    status = ['status_example'] # List[str] | Filter results by one or more customer reward statuses.  **Note:** If no status is specified, rewards of all statuses are returned.  (optional)
    page_size = 1000 # int | The number of items in the response. (optional) (default to 1000)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    with_total_result_size = True # bool | When this flag is set, the result includes the total number of results for this query. This might decrease performance on large data sets.   - When `true`: `totalResultSize` contains the total number of results for this query.  - When `false`: Only `hasMore` is returned, and it is set to `true` when there are more results than shown on the page.  (optional)

    try:
        # List customer's rewards
        api_response = api_instance.get_customer_rewards(integration_id, status=status, page_size=page_size, skip=skip, with_total_result_size=with_total_result_size)
        print("The response of IntegrationApi->get_customer_rewards:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_customer_rewards: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The integration identifier for this customer profile. Must be:  - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  | 
 **status** | [**List[str]**](str.md)| Filter results by one or more customer reward statuses.  **Note:** If no status is specified, rewards of all statuses are returned.  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 1000]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **with_total_result_size** | **bool**| When this flag is set, the result includes the total number of results for this query. This might decrease performance on large data sets.   - When &#x60;true&#x60;: &#x60;totalResultSize&#x60; contains the total number of results for this query.  - When &#x60;false&#x60;: Only &#x60;hasMore&#x60; is returned, and it is set to &#x60;true&#x60; when there are more results than shown on the page.  | [optional] 

### Return type

[**GetCustomerRewards200Response**](GetCustomerRewards200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_customer_session**
> IntegrationCustomerSessionResponse get_customer_session(customer_session_id)

Get customer session

Get the details of the given customer session.

You can get the same data via other endpoints that also apply changes, which
can help you save requests and increase performance. See:

- [Update customer
session](#tag/Customer-sessions/operation/updateCustomerSessionV2)
- [Update customer
profile](#tag/Customer-profiles/operation/updateCustomerProfileV2)


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_customer_session_response import IntegrationCustomerSessionResponse
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    customer_session_id = 'customer_session_id_example' # str | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager's **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with `%20`. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp). 

    try:
        # Get customer session
        api_response = api_instance.get_customer_session(customer_session_id)
        print("The response of IntegrationApi->get_customer_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_customer_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_session_id** | **str**| The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with &#x60;%20&#x60;. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp).  | 

### Return type

[**IntegrationCustomerSessionResponse**](IntegrationCustomerSessionResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_event_v3**
> EventV3 get_event_v3(integration_id)

Get advanced event

Retrieve an advanced event by its identifier.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.event_v3 import EventV3
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The unique ID of the advanced event.

    try:
        # Get advanced event
        api_response = api_instance.get_event_v3(integration_id)
        print("The response of IntegrationApi->get_event_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_event_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The unique ID of the advanced event. | 

### Return type

[**EventV3**](EventV3.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_loyalty_balances**
> LoyaltyBalancesWithTiers get_loyalty_balances(loyalty_program_id, integration_id, end_date=end_date, subledger_id=subledger_id, include_tiers=include_tiers, include_projected_tier=include_projected_tier)

Get customer's loyalty balances

Retrieve loyalty ledger balances for the given Integration ID in the
specified loyalty program.

You can filter balances by date and subledger ID, and include tier-related
information in the response.

> [!note] If no filtering options are applied, you retrieve all loyalty
> balances on the current date for the given integration ID.

Loyalty balances are calculated when Talon.One receives your request using
the points stored in our database, so retrieving a large number of balances
at once can impact performance.

For more information, see:
- [Managing card-based loyalty program data](https://docs.talon.one/docs/product/loyalty-programs/card-based/managing-loyalty-cards)
- [Managing profile-based loyalty program data](https://docs.talon.one/docs/product/loyalty-programs/profile-based/managing-pb-lp-data)


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.loyalty_balances_with_tiers import LoyaltyBalancesWithTiers
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    end_date = '2013-10-20T19:20:30+01:00' # datetime | Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  > [!note] **Spent points and `endDate`**<br> > The `spentPoints` property is calculated differently depending on whether you set `endDate`: > - Without `endDate`, `spentPoints` is a net value: the points deducted minus the points >   reimbursed, for example, when a closed customer session is reopened. This matches >   the spent points shown in the Campaign Manager. > - With `endDate`, `spentPoints` is a gross value: all points deducted up to `endDate`, >   without subtracting reimbursements. This applies even when `endDate` is close to >   the current time. > > For example, a customer redeems 75 points in a customer session. The session is closed, > reopened, and closed again, so the ledger contains two deductions of 75 points and one > reimbursement of 75 points. Without `endDate`, `spentPoints` is `75`. With `endDate` set > to a time after these events, for example, `2024-05-31T00:00:00Z`, `spentPoints` is `150`.  (optional)
    subledger_id = 'subledger_id_example' # str | The ID of the subledger by which we filter the data. (optional)
    include_tiers = False # bool | Indicates whether tier information is included in the response.  When set to `true`, the response includes information about the current tier and the number of points required to move to next tier.  Cannot be combined with `endDate`.  (optional) (default to False)
    include_projected_tier = False # bool | Indicates whether the customer's projected tier information is included in the response.  When set to `true`, the response includes information about the customer's active points and the name of the projected tier.  Cannot be combined with `endDate`.  **Note** We recommend filtering by `subledgerId` for better performance.  (optional) (default to False)

    try:
        # Get customer's loyalty balances
        api_response = api_instance.get_loyalty_balances(loyalty_program_id, integration_id, end_date=end_date, subledger_id=subledger_id, include_tiers=include_tiers, include_projected_tier=include_projected_tier)
        print("The response of IntegrationApi->get_loyalty_balances:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_loyalty_balances: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **integration_id** | **str**| The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | 
 **end_date** | **datetime**| Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  &gt; [!note] **Spent points and &#x60;endDate&#x60;**&lt;br&gt; &gt; The &#x60;spentPoints&#x60; property is calculated differently depending on whether you set &#x60;endDate&#x60;: &gt; - Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a net value: the points deducted minus the points &gt;   reimbursed, for example, when a closed customer session is reopened. This matches &gt;   the spent points shown in the Campaign Manager. &gt; - With &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a gross value: all points deducted up to &#x60;endDate&#x60;, &gt;   without subtracting reimbursements. This applies even when &#x60;endDate&#x60; is close to &gt;   the current time. &gt; &gt; For example, a customer redeems 75 points in a customer session. The session is closed, &gt; reopened, and closed again, so the ledger contains two deductions of 75 points and one &gt; reimbursement of 75 points. Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is &#x60;75&#x60;. With &#x60;endDate&#x60; set &gt; to a time after these events, for example, &#x60;2024-05-31T00:00:00Z&#x60;, &#x60;spentPoints&#x60; is &#x60;150&#x60;.  | [optional] 
 **subledger_id** | **str**| The ID of the subledger by which we filter the data. | [optional] 
 **include_tiers** | **bool**| Indicates whether tier information is included in the response.  When set to &#x60;true&#x60;, the response includes information about the current tier and the number of points required to move to next tier.  Cannot be combined with &#x60;endDate&#x60;.  | [optional] [default to False]
 **include_projected_tier** | **bool**| Indicates whether the customer&#39;s projected tier information is included in the response.  When set to &#x60;true&#x60;, the response includes information about the customer&#39;s active points and the name of the projected tier.  Cannot be combined with &#x60;endDate&#x60;.  **Note** We recommend filtering by &#x60;subledgerId&#x60; for better performance.  | [optional] [default to False]

### Return type

[**LoyaltyBalancesWithTiers**](LoyaltyBalancesWithTiers.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_loyalty_card_balances**
> LoyaltyCardBalances get_loyalty_card_balances(loyalty_program_id, loyalty_card_id, end_date=end_date, subledger_id=subledger_id)

Get card's point balances

Retrieve loyalty balances for the given loyalty card in the specified loyalty program with filtering options applied.
If no filtering options are applied, all loyalty balances for the given loyalty card are returned.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.loyalty_card_balances import LoyaltyCardBalances
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyalty_card_id = 'loyalty_card_id_example' # str | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    end_date = '2013-10-20T19:20:30+01:00' # datetime | Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  > [!note] **Spent points and `endDate`**<br> > `spentPoints` is calculated differently depending on whether you set `endDate`: > - Without `endDate`, `spentPoints` is a net value: the points deducted minus the points >   reimbursed, for example, when a closed customer session is reopened. This matches >   the spent points shown in the Campaign Manager. > - With `endDate`, `spentPoints` is a gross value: all points deducted up to `endDate`, >   without subtracting reimbursements. This applies even when `endDate` is close to >   the current time. > > For example, a customer redeems 75 points in a customer session. The session is closed, > reopened, and closed again, so the ledger contains two deductions of 75 points and one > reimbursement of 75 points. Without `endDate`, `spentPoints` is `75`. With `endDate` set > to a time after these events, for example, `2024-05-31T00:00:00Z`, `spentPoints` is `150`.  (optional)
    subledger_id = ['subledger_id_example'] # List[str] | Filter results by one or more subledger IDs. Must be exact match. (optional)

    try:
        # Get card's point balances
        api_response = api_instance.get_loyalty_card_balances(loyalty_program_id, loyalty_card_id, end_date=end_date, subledger_id=subledger_id)
        print("The response of IntegrationApi->get_loyalty_card_balances:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_loyalty_card_balances: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **loyalty_card_id** | **str**| Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | 
 **end_date** | **datetime**| Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  &gt; [!note] **Spent points and &#x60;endDate&#x60;**&lt;br&gt; &gt; &#x60;spentPoints&#x60; is calculated differently depending on whether you set &#x60;endDate&#x60;: &gt; - Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a net value: the points deducted minus the points &gt;   reimbursed, for example, when a closed customer session is reopened. This matches &gt;   the spent points shown in the Campaign Manager. &gt; - With &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a gross value: all points deducted up to &#x60;endDate&#x60;, &gt;   without subtracting reimbursements. This applies even when &#x60;endDate&#x60; is close to &gt;   the current time. &gt; &gt; For example, a customer redeems 75 points in a customer session. The session is closed, &gt; reopened, and closed again, so the ledger contains two deductions of 75 points and one &gt; reimbursement of 75 points. Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is &#x60;75&#x60;. With &#x60;endDate&#x60; set &gt; to a time after these events, for example, &#x60;2024-05-31T00:00:00Z&#x60;, &#x60;spentPoints&#x60; is &#x60;150&#x60;.  | [optional] 
 **subledger_id** | [**List[str]**](str.md)| Filter results by one or more subledger IDs. Must be exact match. | [optional] 

### Return type

[**LoyaltyCardBalances**](LoyaltyCardBalances.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_loyalty_card_points**
> GetLoyaltyCardPoints200Response get_loyalty_card_points(loyalty_program_id, loyalty_card_id, status=status, subledger_id=subledger_id, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, page_size=page_size, skip=skip, sort=sort)

List card's unused loyalty points

Get paginated results of loyalty points for a given loyalty card identifier in a card-based loyalty program. This endpoint returns only the balances of unused points on a loyalty card.

You can filter points by status:
- `active`: Points ready to be redeemed.
- `pending`: Points with a start date in the future.
- `expired`: Points with an expiration date in the past.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_loyalty_card_points200_response import GetLoyaltyCardPoints200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyalty_card_id = 'loyalty_card_id_example' # str | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    status = 'active' # str | Filter points based on their status. (optional) (default to 'active')
    subledger_id = ['subledger_id_example'] # List[str] | Filter results by one or more subledger IDs. Must be exact match. (optional)
    customer_session_ids = ['customer_session_ids_example'] # List[str] | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    transaction_uuids = ['transaction_uuids_example'] # List[str] | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    page_size = 50 # int | The number of items in the response. (optional) (default to 50)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    sort = 'sort_example' # str | The field by which results should be sorted. You can enter one of the following values:  - `startDate`: Sorts the results by the start date of the points. - `expiryDate`: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with `-`.  **Note:** You can only sort by one field at a time.  (optional)

    try:
        # List card's unused loyalty points
        api_response = api_instance.get_loyalty_card_points(loyalty_program_id, loyalty_card_id, status=status, subledger_id=subledger_id, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, page_size=page_size, skip=skip, sort=sort)
        print("The response of IntegrationApi->get_loyalty_card_points:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_loyalty_card_points: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **loyalty_card_id** | **str**| Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | 
 **status** | **str**| Filter points based on their status. | [optional] [default to &#39;active&#39;]
 **subledger_id** | [**List[str]**](str.md)| Filter results by one or more subledger IDs. Must be exact match. | [optional] 
 **customer_session_ids** | [**List[str]**](str.md)| Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [optional] 
 **transaction_uuids** | [**List[str]**](str.md)| Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 50]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **sort** | **str**| The field by which results should be sorted. You can enter one of the following values:  - &#x60;startDate&#x60;: Sorts the results by the start date of the points. - &#x60;expiryDate&#x60;: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with &#x60;-&#x60;.  **Note:** You can only sort by one field at a time.  | [optional] 

### Return type

[**GetLoyaltyCardPoints200Response**](GetLoyaltyCardPoints200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_loyalty_card_transactions**
> GetLoyaltyCardTransactions200Response get_loyalty_card_transactions(loyalty_program_id, loyalty_card_id, subledger_id=subledger_id, loyalty_transaction_type=loyalty_transaction_type, start_date=start_date, end_date=end_date, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, page_size=page_size, skip=skip, awaits_activation=awaits_activation)

List card's transactions

Retrieve loyalty transaction logs for the given loyalty card in the specified loyalty program with filtering options applied.
If no filtering options are applied, the last 50 loyalty transactions for the given loyalty card are returned.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_loyalty_card_transactions200_response import GetLoyaltyCardTransactions200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyalty_card_id = 'loyalty_card_id_example' # str | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    subledger_id = ['subledger_id_example'] # List[str] | Filter results by one or more subledger IDs. Must be exact match. (optional)
    loyalty_transaction_type = 'loyalty_transaction_type_example' # str | Filter results by loyalty transaction type: - `manual`: Loyalty transaction that was done manually. - `session`: Loyalty transaction that resulted from a customer session. - `import`: Loyalty transaction that was imported from a CSV file.  (optional)
    start_date = '2013-10-20T19:20:30+01:00' # datetime | Date and time from which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    end_date = '2013-10-20T19:20:30+01:00' # datetime | Date and time by which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    customer_session_ids = ['customer_session_ids_example'] # List[str] | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    transaction_uuids = ['transaction_uuids_example'] # List[str] | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    page_size = 50 # int | The number of items in the response. (optional) (default to 50)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    awaits_activation = True # bool | If `true`: Filters results to include only point transactions that have action-based activation and have not expired.  If `false`: Returns a `400` response.  (optional)

    try:
        # List card's transactions
        api_response = api_instance.get_loyalty_card_transactions(loyalty_program_id, loyalty_card_id, subledger_id=subledger_id, loyalty_transaction_type=loyalty_transaction_type, start_date=start_date, end_date=end_date, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, page_size=page_size, skip=skip, awaits_activation=awaits_activation)
        print("The response of IntegrationApi->get_loyalty_card_transactions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_loyalty_card_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **loyalty_card_id** | **str**| Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | 
 **subledger_id** | [**List[str]**](str.md)| Filter results by one or more subledger IDs. Must be exact match. | [optional] 
 **loyalty_transaction_type** | **str**| Filter results by loyalty transaction type: - &#x60;manual&#x60;: Loyalty transaction that was done manually. - &#x60;session&#x60;: Loyalty transaction that resulted from a customer session. - &#x60;import&#x60;: Loyalty transaction that was imported from a CSV file.  | [optional] 
 **start_date** | **datetime**| Date and time from which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **end_date** | **datetime**| Date and time by which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **customer_session_ids** | [**List[str]**](str.md)| Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [optional] 
 **transaction_uuids** | [**List[str]**](str.md)| Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 50]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **awaits_activation** | **bool**| If &#x60;true&#x60;: Filters results to include only point transactions that have action-based activation and have not expired.  If &#x60;false&#x60;: Returns a &#x60;400&#x60; response.  | [optional] 

### Return type

[**GetLoyaltyCardTransactions200Response**](GetLoyaltyCardTransactions200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_loyalty_program_profile_points**
> GetLoyaltyProgramProfilePoints200Response get_loyalty_program_profile_points(loyalty_program_id, integration_id, status=status, subledger_id=subledger_id, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, page_size=page_size, skip=skip, sort=sort)

List customer's unused loyalty points

Get paginated results of loyalty points for a given Integration ID in the specified profile-based loyalty program. This endpoint returns only the balances of unused points linked to a customer profile.

You can filter points by status:
- `active`: Points ready to be redeemed.
- `pending`: Points with a start date in the future.
- `expired`: Points with an expiration date in the past.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_loyalty_program_profile_points200_response import GetLoyaltyProgramProfilePoints200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    status = 'active' # str | Filter points based on their status. (optional) (default to 'active')
    subledger_id = ['subledger_id_example'] # List[str] | Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?subledgerId=id1&subledgerId=id2`.  The response contains only data associated with the specified subledgers.  (optional)
    customer_session_ids = ['customer_session_ids_example'] # List[str] | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    transaction_uuids = ['transaction_uuids_example'] # List[str] | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    page_size = 50 # int | The number of items in the response. (optional) (default to 50)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    sort = 'sort_example' # str | The field by which results should be sorted. You can enter one of the following values:  - `startDate`: Sorts the results by the start date of the points. - `expiryDate`: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with `-`.  **Note:** You can only sort by one field at a time.  (optional)

    try:
        # List customer's unused loyalty points
        api_response = api_instance.get_loyalty_program_profile_points(loyalty_program_id, integration_id, status=status, subledger_id=subledger_id, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, page_size=page_size, skip=skip, sort=sort)
        print("The response of IntegrationApi->get_loyalty_program_profile_points:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_loyalty_program_profile_points: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **integration_id** | **str**| The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | 
 **status** | **str**| Filter points based on their status. | [optional] [default to &#39;active&#39;]
 **subledger_id** | [**List[str]**](str.md)| Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?subledgerId&#x3D;id1&amp;subledgerId&#x3D;id2&#x60;.  The response contains only data associated with the specified subledgers.  | [optional] 
 **customer_session_ids** | [**List[str]**](str.md)| Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [optional] 
 **transaction_uuids** | [**List[str]**](str.md)| Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 50]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **sort** | **str**| The field by which results should be sorted. You can enter one of the following values:  - &#x60;startDate&#x60;: Sorts the results by the start date of the points. - &#x60;expiryDate&#x60;: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with &#x60;-&#x60;.  **Note:** You can only sort by one field at a time.  | [optional] 

### Return type

[**GetLoyaltyProgramProfilePoints200Response**](GetLoyaltyProgramProfilePoints200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_loyalty_program_profile_transactions**
> GetLoyaltyProgramProfileTransactions200Response get_loyalty_program_profile_transactions(loyalty_program_id, integration_id, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, subledger_id=subledger_id, loyalty_transaction_type=loyalty_transaction_type, start_date=start_date, end_date=end_date, page_size=page_size, skip=skip, awaits_activation=awaits_activation)

List customer's loyalty transactions

Retrieve paginated results of loyalty transaction logs for the given
Integration ID in the specified loyalty program.

You can filter transactions by date. If no filters are applied, the last 50
loyalty transactions for the given integration ID are returned.

> [!note] To retrieve all loyalty program transaction logs in a given
> loyalty program, use the [List loyalty program transactions](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyProgramTransactions)
> endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_loyalty_program_profile_transactions200_response import GetLoyaltyProgramProfileTransactions200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    customer_session_ids = ['customer_session_ids_example'] # List[str] | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    transaction_uuids = ['transaction_uuids_example'] # List[str] | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    subledger_id = ['subledger_id_example'] # List[str] | Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?subledgerId=id1&subledgerId=id2`.  The response contains only data associated with the specified subledgers.  (optional)
    loyalty_transaction_type = 'loyalty_transaction_type_example' # str | Filter results by loyalty transaction type: - `manual`: Loyalty transaction that was done manually. - `session`: Loyalty transaction that resulted from a customer session. - `import`: Loyalty transaction that was imported from a CSV file.  (optional)
    start_date = '2013-10-20T19:20:30+01:00' # datetime | Date and time from which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    end_date = '2013-10-20T19:20:30+01:00' # datetime | Date and time by which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    page_size = 50 # int | The number of items in the response. (optional) (default to 50)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    awaits_activation = True # bool | If `true`: Filters results to include only point transactions that have action-based activation and have not expired.  If `false`: Returns a `400` response.  (optional)

    try:
        # List customer's loyalty transactions
        api_response = api_instance.get_loyalty_program_profile_transactions(loyalty_program_id, integration_id, customer_session_ids=customer_session_ids, transaction_uuids=transaction_uuids, subledger_id=subledger_id, loyalty_transaction_type=loyalty_transaction_type, start_date=start_date, end_date=end_date, page_size=page_size, skip=skip, awaits_activation=awaits_activation)
        print("The response of IntegrationApi->get_loyalty_program_profile_transactions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_loyalty_program_profile_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **integration_id** | **str**| The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | 
 **customer_session_ids** | [**List[str]**](str.md)| Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [optional] 
 **transaction_uuids** | [**List[str]**](str.md)| Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [optional] 
 **subledger_id** | [**List[str]**](str.md)| Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?subledgerId&#x3D;id1&amp;subledgerId&#x3D;id2&#x60;.  The response contains only data associated with the specified subledgers.  | [optional] 
 **loyalty_transaction_type** | **str**| Filter results by loyalty transaction type: - &#x60;manual&#x60;: Loyalty transaction that was done manually. - &#x60;session&#x60;: Loyalty transaction that resulted from a customer session. - &#x60;import&#x60;: Loyalty transaction that was imported from a CSV file.  | [optional] 
 **start_date** | **datetime**| Date and time from which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **end_date** | **datetime**| Date and time by which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **page_size** | **int**| The number of items in the response. | [optional] [default to 50]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **awaits_activation** | **bool**| If &#x60;true&#x60;: Filters results to include only point transactions that have action-based activation and have not expired.  If &#x60;false&#x60;: Returns a &#x60;400&#x60; response.  | [optional] 

### Return type

[**GetLoyaltyProgramProfileTransactions200Response**](GetLoyaltyProgramProfileTransactions200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_reserved_customers**
> GetReservedCustomers200Response get_reserved_customers(coupon_value)

List customers that have this coupon reserved

Return all customers that have this coupon marked as reserved. This includes hard and soft reservations.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.get_reserved_customers200_response import GetReservedCustomers200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    coupon_value = 'coupon_value_example' # str | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `SUMMER25%OFF` as `SUMMER25%25OFF`. 

    try:
        # List customers that have this coupon reserved
        api_response = api_instance.get_reserved_customers(coupon_value)
        print("The response of IntegrationApi->get_reserved_customers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->get_reserved_customers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_value** | **str**| The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;SUMMER25%OFF&#x60; as &#x60;SUMMER25%25OFF&#x60;.  | 

### Return type

[**GetReservedCustomers200Response**](GetReservedCustomers200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **integration_get_all_campaigns**
> IntegrationGetAllCampaigns200Response integration_get_all_campaigns(page_size=page_size, skip=skip, campaign_ids=campaign_ids, start_after=start_after, start_before=start_before, end_after=end_after, end_before=end_before, store_id=store_id, audience_id=audience_id)

List all running campaigns

Retrieve all running campaigns for the specified Application. You
can filter the results by providing specific campaign IDs or a range of 
start and end dates.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_get_all_campaigns200_response import IntegrationGetAllCampaigns200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    page_size = 50 # int | The number of items in the response. (optional) (default to 50)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    campaign_ids = ['campaign_ids_example'] # List[str] | Filter by one or more campaign IDs, separated by a comma.  **Note:** If no campaigns are specified, data for all the campaigns in the Application is returned.  (optional)
    start_after = '2013-10-20T19:20:30+01:00' # datetime | Filter results to only include campaigns that start on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    start_before = '2013-10-20T19:20:30+01:00' # datetime | Filter results to only include campaigns that start on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    end_after = '2013-10-20T19:20:30+01:00' # datetime | Filter results to only include campaigns that end on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    end_before = '2013-10-20T19:20:30+01:00' # datetime | Filter results to only include campaigns that end on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    store_id = 56 # int | Filter results to campaigns linked to the specified store ID. (optional)
    audience_id = 56 # int | Filter results to campaigns linked to the specified audience ID. (optional)

    try:
        # List all running campaigns
        api_response = api_instance.integration_get_all_campaigns(page_size=page_size, skip=skip, campaign_ids=campaign_ids, start_after=start_after, start_before=start_before, end_after=end_after, end_before=end_before, store_id=store_id, audience_id=audience_id)
        print("The response of IntegrationApi->integration_get_all_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->integration_get_all_campaigns: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| The number of items in the response. | [optional] [default to 50]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **campaign_ids** | [**List[str]**](str.md)| Filter by one or more campaign IDs, separated by a comma.  **Note:** If no campaigns are specified, data for all the campaigns in the Application is returned.  | [optional] 
 **start_after** | **datetime**| Filter results to only include campaigns that start on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **start_before** | **datetime**| Filter results to only include campaigns that start on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **end_after** | **datetime**| Filter results to only include campaigns that end on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **end_before** | **datetime**| Filter results to only include campaigns that end on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [optional] 
 **store_id** | **int**| Filter results to campaigns linked to the specified store ID. | [optional] 
 **audience_id** | **int**| Filter results to campaigns linked to the specified audience ID. | [optional] 

### Return type

[**IntegrationGetAllCampaigns200Response**](IntegrationGetAllCampaigns200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **integration_rewards_catalog**
> IntegrationRewardsCatalog200Response integration_rewards_catalog(page_size=page_size, skip=skip, points_from=points_from, points_to=points_to, include_free=include_free, loyalty_program_id=loyalty_program_id, subledger_id=subledger_id, profile_integration_id=profile_integration_id, loyalty_card_id=loyalty_card_id)

List rewards in the catalog

Retrieve the rewards catalog for the Application.
Returns a paginated list of rewards.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_rewards_catalog200_response import IntegrationRewardsCatalog200Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    page_size = 1000 # int | The number of items in the response. (optional) (default to 1000)
    skip = 56 # int | The number of items to skip when paging through large result sets. (optional)
    points_from = 3.4 # float | Return only rewards whose points required is greater than or equal to this value. (optional)
    points_to = 3.4 # float | Return only rewards whose points required is less than or equal to this value. (optional)
    include_free = True # bool | Whether to include rewards that have no `pointsRequired`. These rewards are treated as free and available to all customers.  (optional) (default to True)
    loyalty_program_id = 56 # int | Return only rewards available in this loyalty program.  (optional)
    subledger_id = 'subledger_id_example' # str | Return only rewards available in this subledger. Must be combined with `loyaltyProgramId`. To specify the main ledger, provide an empty string (\"\").  (optional)
    profile_integration_id = 'profile_integration_id_example' # str | The integration ID of the customer profile whose loyalty balances to include in the response. Balances are returned only when `loyaltyProgramId` is also provided.  For a reward with `pointsRequired` configured for a card-based loyalty program, eligibility can be evaluated based on both `profileIntegrationId` and `loyaltyCardId`, if both are provided. The required points are then checked against the card's balance.  (optional)
    loyalty_card_id = 'loyalty_card_id_example' # str | The identifier of the loyalty card whose loyalty balances to include in the response. Balances are returned only when `loyaltyProgramId` is also provided.  For a reward with `pointsRequired` configured for a card-based loyalty program, eligibility can be evaluated based on both `profileIntegrationId` and `loyaltyCardId`, if both are provided. The card must also be linked to that customer profile. - If `loyaltyCardId` is not provided, the reward returns the `CARD_REQUIRED` failure code, because there is no card balance to compare `pointsRequired` against. - If `profileIntegrationId` is not provided, the reward returns the `PROFILE_REQUIRED` failure code, because its eligibility cannot be evaluated without a customer profile.  (optional)

    try:
        # List rewards in the catalog
        api_response = api_instance.integration_rewards_catalog(page_size=page_size, skip=skip, points_from=points_from, points_to=points_to, include_free=include_free, loyalty_program_id=loyalty_program_id, subledger_id=subledger_id, profile_integration_id=profile_integration_id, loyalty_card_id=loyalty_card_id)
        print("The response of IntegrationApi->integration_rewards_catalog:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->integration_rewards_catalog: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| The number of items in the response. | [optional] [default to 1000]
 **skip** | **int**| The number of items to skip when paging through large result sets. | [optional] 
 **points_from** | **float**| Return only rewards whose points required is greater than or equal to this value. | [optional] 
 **points_to** | **float**| Return only rewards whose points required is less than or equal to this value. | [optional] 
 **include_free** | **bool**| Whether to include rewards that have no &#x60;pointsRequired&#x60;. These rewards are treated as free and available to all customers.  | [optional] [default to True]
 **loyalty_program_id** | **int**| Return only rewards available in this loyalty program.  | [optional] 
 **subledger_id** | **str**| Return only rewards available in this subledger. Must be combined with &#x60;loyaltyProgramId&#x60;. To specify the main ledger, provide an empty string (\&quot;\&quot;).  | [optional] 
 **profile_integration_id** | **str**| The integration ID of the customer profile whose loyalty balances to include in the response. Balances are returned only when &#x60;loyaltyProgramId&#x60; is also provided.  For a reward with &#x60;pointsRequired&#x60; configured for a card-based loyalty program, eligibility can be evaluated based on both &#x60;profileIntegrationId&#x60; and &#x60;loyaltyCardId&#x60;, if both are provided. The required points are then checked against the card&#39;s balance.  | [optional] 
 **loyalty_card_id** | **str**| The identifier of the loyalty card whose loyalty balances to include in the response. Balances are returned only when &#x60;loyaltyProgramId&#x60; is also provided.  For a reward with &#x60;pointsRequired&#x60; configured for a card-based loyalty program, eligibility can be evaluated based on both &#x60;profileIntegrationId&#x60; and &#x60;loyaltyCardId&#x60;, if both are provided. The card must also be linked to that customer profile. - If &#x60;loyaltyCardId&#x60; is not provided, the reward returns the &#x60;CARD_REQUIRED&#x60; failure code, because there is no card balance to compare &#x60;pointsRequired&#x60; against. - If &#x60;profileIntegrationId&#x60; is not provided, the reward returns the &#x60;PROFILE_REQUIRED&#x60; failure code, because its eligibility cannot be evaluated without a customer profile.  | [optional] 

### Return type

[**IntegrationRewardsCatalog200Response**](IntegrationRewardsCatalog200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **integration_update_loyalty_card**
> LoyaltyCard integration_update_loyalty_card(loyalty_program_id, loyalty_card_id, update_loyalty_card_request)

Update loyalty card

Updates the details of a specific loyalty card. Use this endpoint to modify the card's status and custom attribute values.

You must provide at least one of the following parameters:
-   `status`
-  `attributes`


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.loyalty_card import LoyaltyCard
from talon_one.models.update_loyalty_card_request import UpdateLoyaltyCardRequest
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyalty_card_id = 'loyalty_card_id_example' # str | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    update_loyalty_card_request = talon_one.UpdateLoyaltyCardRequest() # UpdateLoyaltyCardRequest | body

    try:
        # Update loyalty card
        api_response = api_instance.integration_update_loyalty_card(loyalty_program_id, loyalty_card_id, update_loyalty_card_request)
        print("The response of IntegrationApi->integration_update_loyalty_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->integration_update_loyalty_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **loyalty_card_id** | **str**| Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | 
 **update_loyalty_card_request** | [**UpdateLoyaltyCardRequest**](UpdateLoyaltyCardRequest.md)| body | 

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **join_loyalty_program**
> join_loyalty_program(loyalty_program_id, integration_id)

Join customer profile to loyalty program

Join a customer profile to the specified loyalty program.

If the customer profile does not exist, it will be created first using the
provided `integrationId`, then joined to the loyalty program.

> [!note] This endpoint only works with profile-based loyalty programs.

**Behavior**:
- If the loyalty program does not exist, the request fails.
- If the customer profile is already joined to the loyalty program, the request fails.
- If the customer profile does not exist, it is created and then joined to the loyalty program.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    integration_id = 'integration_id_example' # str | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application's customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 

    try:
        # Join customer profile to loyalty program
        api_instance.join_loyalty_program(loyalty_program_id, integration_id)
    except Exception as e:
        print("Exception when calling IntegrationApi->join_loyalty_program: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **integration_id** | **str**| The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **link_loyalty_card_to_profile**
> LoyaltyCard link_loyalty_card_to_profile(loyalty_program_id, loyalty_card_id, loyalty_card_registration)

Link customer profile to card

[Loyalty cards](https://docs.talon.one/docs/product/loyalty-programs/card-based/card-based-overview)
allow customers to collect and spend loyalty points within a [card-based loyalty
program](https://docs.talon.one/docs/product/loyalty-programs/overview#loyalty-program-types).

They are useful to gamify loyalty programs and can be used with or without
customer profiles linked to them.

Link a customer profile to a given loyalty card for the card to be set as
**Registered**.

This affects how it can be used. See the
[docs](https://docs.talon.one/docs/product/loyalty-programs/card-based/managing-loyalty-cards#linking-customer-profiles-to-a-loyalty-card).

> [!note] You can link as many customer profiles to a given loyalty card as the
> [**card user limit**](https://docs.talon.one/docs/product/loyalty-programs/card-based/creating-cb-programs)
> allows.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.loyalty_card import LoyaltyCard
from talon_one.models.loyalty_card_registration import LoyaltyCardRegistration
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyalty_card_id = 'loyalty_card_id_example' # str | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyalty_card_registration = talon_one.LoyaltyCardRegistration() # LoyaltyCardRegistration | body

    try:
        # Link customer profile to card
        api_response = api_instance.link_loyalty_card_to_profile(loyalty_program_id, loyalty_card_id, loyalty_card_registration)
        print("The response of IntegrationApi->link_loyalty_card_to_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->link_loyalty_card_to_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **loyalty_card_id** | **str**| Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | 
 **loyalty_card_registration** | [**LoyaltyCardRegistration**](LoyaltyCardRegistration.md)| body | 

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reopen_customer_session**
> ReopenSessionResponse reopen_customer_session(customer_session_id, idempotency_key=idempotency_key)

Reopen customer session

Reopen a closed [customer
session](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions).

For example, if a session has been completed but still needs to be edited,
you can reopen it with this endpoint.

A reopen session is treated like a standard open session.

When reopening a session:

- The `talon_session_reopened` event is triggered. You can see it in the **Events** view in the Campaign Manager.
- The session state is updated to `open`.
- Any modified budgets and triggered effects are rolled back when the session closes.
- Depending on the [return policy](https://docs.talon.one/docs/product/loyalty-programs/managing-loyalty-programs#return-policy)
 in your loyalty programs, points are rolled back in the following ways:
  - Pending points are rolled back automatically.
  - If **Active points deduction** setting is enabled, any points that were earned and activated when the session closed
  are rolled back.
  - If **Negative balance** is enabled, the rollback can create a negative points balance.

<details>
  <summary><strong>Effects and budgets unimpacted by a session reopening</strong></summary>
  <div>
    <p>The following effects and budgets remain in the state they were in when the session closed:</p>
    <ul>
      <li>Add free item effect</li>
      <li>Award giveaway</li>
      <li>Coupon and referral creation</li>
      <li>Coupon reservation</li>
      <li>Custom effect</li>
      <li>Update attribute value</li>
      <li>Update cart item attribute value</li>
    </ul>
  </div>
</details>

To see an example of a rollback, see the
[Cancelling a session with campaign budgets](https://docs.talon.one/docs/dev/tutorials/rolling-back-effects) tutorial.

> [!note] If your order workflow requires you to create a new session
> instead of reopening a session, use the
> [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2)
> endpoint to cancel a closed session and create a new one.

> [!note] To make request processing idempotent for this endpoint, include the `Idempotency-Key` header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.reopen_session_response import ReopenSessionResponse
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    customer_session_id = 'customer_session_id_example' # str | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager's **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint. 
    idempotency_key = 'idempotency_key_example' # str | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)

    try:
        # Reopen customer session
        api_response = api_instance.reopen_customer_session(customer_session_id, idempotency_key=idempotency_key)
        print("The response of IntegrationApi->reopen_customer_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->reopen_customer_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_session_id** | **str**| The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  | 
 **idempotency_key** | **str**| A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [optional] 

### Return type

[**ReopenSessionResponse**](ReopenSessionResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **return_cart_items**
> IntegrationStateV2 return_cart_items(customer_session_id, return_integration_request, dry=dry, run_rule_engine=run_rule_engine, idempotency_key=idempotency_key)

Return cart items

Create a new return request for the specified cart items.

This endpoint automatically changes the session state from `closed` to
`partially_returned`.

> [!note] This will roll back any effects associated with these cart items.
> For more information, see [our documentation on session
> states](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions#customer-session-states)
> and [this tutorial](https://docs.talon.one/docs/dev/tutorials/partially-returning-a-session).

> [!note] To make request processing idempotent for this endpoint, include the `Idempotency-Key` header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_state_v2 import IntegrationStateV2
from talon_one.models.return_integration_request import ReturnIntegrationRequest
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    customer_session_id = 'customer_session_id_example' # str | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager's **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint. 
    return_integration_request = talon_one.ReturnIntegrationRequest() # ReturnIntegrationRequest | body
    dry = True # bool | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  (optional)
    run_rule_engine = True # bool | When set to `true`, reevaluates the updated session after items are returned. Only reevaluates campaigns where `reevaluateOnReturn` is set to `true` and which produced an effect when the session was closed.  (optional)
    idempotency_key = 'idempotency_key_example' # str | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)

    try:
        # Return cart items
        api_response = api_instance.return_cart_items(customer_session_id, return_integration_request, dry=dry, run_rule_engine=run_rule_engine, idempotency_key=idempotency_key)
        print("The response of IntegrationApi->return_cart_items:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->return_cart_items: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_session_id** | **str**| The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  | 
 **return_integration_request** | [**ReturnIntegrationRequest**](ReturnIntegrationRequest.md)| body | 
 **dry** | **bool**| Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  | [optional] 
 **run_rule_engine** | **bool**| When set to &#x60;true&#x60;, reevaluates the updated session after items are returned. Only reevaluates campaigns where &#x60;reevaluateOnReturn&#x60; is set to &#x60;true&#x60; and which produced an effect when the session was closed.  | [optional] 
 **idempotency_key** | **str**| A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [optional] 

### Return type

[**IntegrationStateV2**](IntegrationStateV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sync_catalog**
> Catalog sync_catalog(catalog_id, catalog_sync_request)

Sync cart item catalog

Perform the following actions for a given cart item catalog:

- Add an item to the catalog.
- Add multiple items to the catalog.
- Update the attributes of an item in the catalog.
- Update the attributes of multiple items in the catalog.
- Remove an item from the catalog.
- Remove multiple items from the catalog.
- Add a [price adjustment](https://docs.talon.one/docs/dev/integration-guides/set-up-price-types#price-adjustments)
  to an item in the catalog.

You can either add, update, or delete up to 1000 cart items in a single
request. Each item synced to a catalog must have a unique `SKU`.

For examples of each action, see the request body.

> [!important] You can perform only one type of action in a single sync
request. Syncing items with duplicate `SKU` values in a single request
returns an error message with a `400` status code.


For more information, see [Sync a cart item catalog best practices](https://docs.talon.one/docs/dev/integration-guides/sync-cic#best-practices) and [Managing cart item catalogs](https://docs.talon.one/docs/product/account/dev-tools/managing-cart-item-catalogs).

### Filtering cart items

Use [cart item attributes](https://docs.talon.one/docs/product/account/dev-tools/managing-attributes)
to filter items and select the ones you want to edit or delete when editing
or deleting more than one item at a time.

The `filters` array contains an object with the following properties:

- `attr`: A [cart item attribute](https://docs.talon.one/docs/product/account/dev-tools/managing-attributes)
  connected to the catalog. It is applied to all items in the catalog.
- `op`: The filtering operator indicating the relationship between the value
  of each cart item in the catalog and the value of the `value` property for the attribute selected
  in `attr`.

  The value of `op` can be one of the following:

  - `EQ`: Equal to `value`
  - `LT`: Less than `value`
  - `LE`: Less than or equal to `value`
  - `GT`: Greater than `value`
  - `GE`: Greater than or equal to `value`
  - `IN`: One of the comma-separated values that `value` is set to.

  **Note:** `GE`, `LE`, `GT`, `LT` are for numeric values only.
- `value`: The value of the attribute selected in `attr`.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.catalog import Catalog
from talon_one.models.catalog_sync_request import CatalogSyncRequest
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    catalog_id = 56 # int | The ID of the catalog. You can find the ID in the Campaign Manager in **Account** > **Tools** > **Cart item catalogs**.
    catalog_sync_request = {"actions":[{"type":"ADD","payload":{"sku":"SKU1241028","attributes":{"color":"Navy blue","type":"shoes"},"replaceIfExists":true,"price":100,"product":{"name":"sneakers"}}}]} # CatalogSyncRequest | body

    try:
        # Sync cart item catalog
        api_response = api_instance.sync_catalog(catalog_id, catalog_sync_request)
        print("The response of IntegrationApi->sync_catalog:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->sync_catalog: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **catalog_id** | **int**| The ID of the catalog. You can find the ID in the Campaign Manager in **Account** &gt; **Tools** &gt; **Cart item catalogs**. | 
 **catalog_sync_request** | [**CatalogSyncRequest**](CatalogSyncRequest.md)| body | 

### Return type

[**Catalog**](Catalog.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **track_event_v2**
> IntegrationEventV2Response track_event_v2(integration_event_v2_request, silent=silent, dry=dry, force_complete_evaluation=force_complete_evaluation, idempotency_key=idempotency_key)

Track event

Trigger a [custom event](https://docs.talon.one/docs/dev/concepts/entities/events#custom-events).

To use this endpoint:

1. [Create](https://docs.talon.one/docs/dev/concepts/entities/events#create-an-event) an event in the Campaign Manager.
1. In a rule, add the **Check for event types** [condition](https://docs.talon.one/docs/dev/concepts/entities/events#use-an-event-in-a-rule) and select the event you created.
1. Trigger the event with this endpoint.

You can [list](https://docs.talon.one/docs/product/applications/display-events#list-events) the received events in the **Events** view of the Campaign Manager.

For example, you can use this endpoint to trigger an event when a customer shares a
link to a product. See our [tutorial](https://docs.talon.one/docs/product/tutorials/referrals/incentivizing-product-link-sharing).

> [!note] **Note**
> - `profileId` is required even though the schema does not specify it.
> - If the customer profile ID is new, a new profile is automatically created but the `customer_profile_created` [built-in event ](https://docs.talon.one/docs/dev/concepts/entities/events) is **not** triggered.
> - We recommend sending requests sequentially. See [Manage parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#manage-parallel-requests).
> - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archive-a-campaign) are not considered in rule evaluation.

> [!note] To make request processing idempotent for this endpoint, include the `Idempotency-Key` header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_event_v2_request import IntegrationEventV2Request
from talon_one.models.integration_event_v2_response import IntegrationEventV2Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_event_v2_request = {profileId=customer-123, type=newsletter_signup, attributes={SubscriptionType=weekly}, responseContent=[customerProfile, triggeredCampaigns]} # IntegrationEventV2Request | body
    silent = 'yes' # str | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional) (default to 'yes')
    dry = True # bool | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  (optional)
    force_complete_evaluation = False # bool | Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires `dry=true`.  (optional) (default to False)
    idempotency_key = 'idempotency_key_example' # str | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)

    try:
        # Track event
        api_response = api_instance.track_event_v2(integration_event_v2_request, silent=silent, dry=dry, force_complete_evaluation=force_complete_evaluation, idempotency_key=idempotency_key)
        print("The response of IntegrationApi->track_event_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->track_event_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_event_v2_request** | [**IntegrationEventV2Request**](IntegrationEventV2Request.md)| body | 
 **silent** | **str**| Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [optional] [default to &#39;yes&#39;]
 **dry** | **bool**| Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  | [optional] 
 **force_complete_evaluation** | **bool**| Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires &#x60;dry&#x3D;true&#x60;.  | [optional] [default to False]
 **idempotency_key** | **str**| A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [optional] 

### Return type

[**IntegrationEventV2Response**](IntegrationEventV2Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**204** | No content |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**409** | Too many requests or limit reached - Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#manage-parallel-requests). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **track_event_v3**
> IntegrationEventV3Response track_event_v3(integration_event_v3_request, silent=silent, dry=dry, force_complete_evaluation=force_complete_evaluation)

Track advanced event

Trigger an [advanced event](https://docs.talon.one/docs/dev/concepts/entities/events#advanced-events).

Advanced events are idempotent, uniquely identifiable events. They can also
reference a previously closed session to add more context for rule evaluation.

To use this endpoint:

1. [Create](https://docs.talon.one/docs/dev/concepts/entities/events#create-an-event) an event in the Campaign Manager.
1. In a rule, add the **Check for event types** [condition](https://docs.talon.one/docs/dev/concepts/entities/events#use-an-event-in-a-rule) and select the event you created.
1. Trigger the event with this endpoint.

You can [list](https://docs.talon.one/docs/product/applications/display-events#list-events) the received events in the **Events** view of the Campaign Manager.

For example, you can use this endpoint to award loyalty points after an order is delivered.
See our [tutorial](https://docs.talon.one/docs/dev/tutorials/award-loyalty-points-after-delivery).

> [!note] **Note**
> - If the customer profile does not exist, it will be created. However, the `customer_profile_created` [built-in event](https://docs.talon.one/docs/dev/concepts/entities/events#built-in-events) is **not** triggered.
> - We recommend sending requests sequentially. See [Manage parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#manage-parallel-requests).
> - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archive-a-campaign) are not considered in rule evaluation.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_event_v3_request import IntegrationEventV3Request
from talon_one.models.integration_event_v3_response import IntegrationEventV3Response
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_event_v3_request = talon_one.IntegrationEventV3Request() # IntegrationEventV3Request | body
    silent = 'yes' # str | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional) (default to 'yes')
    dry = True # bool | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  (optional)
    force_complete_evaluation = False # bool | Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires `dry=true`.  (optional) (default to False)

    try:
        # Track advanced event
        api_response = api_instance.track_event_v3(integration_event_v3_request, silent=silent, dry=dry, force_complete_evaluation=force_complete_evaluation)
        print("The response of IntegrationApi->track_event_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->track_event_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_event_v3_request** | [**IntegrationEventV3Request**](IntegrationEventV3Request.md)| body | 
 **silent** | **str**| Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [optional] [default to &#39;yes&#39;]
 **dry** | **bool**| Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  | [optional] 
 **force_complete_evaluation** | **bool**| Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires &#x60;dry&#x3D;true&#x60;.  | [optional] [default to False]

### Return type

[**IntegrationEventV3Response**](IntegrationEventV3Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**409** | An advanced event already exists, too many requests, or limit reached. Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#manage-parallel-requests). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unlink_loyalty_card_from_profile**
> LoyaltyCard unlink_loyalty_card_from_profile(loyalty_program_id, loyalty_card_id, loyalty_card_registration)

Unlink customer profile from a loyalty card

Unlink a customer profile from a [registered](https://docs.talon.one/docs/product/loyalty-programs/card-based/managing-loyalty-cards#linking-customer-profiles-to-a-loyalty-card) loyalty card.

To get the `integrationId` of a customer profile, you can use the
[Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2)
endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.loyalty_card import LoyaltyCard
from talon_one.models.loyalty_card_registration import LoyaltyCardRegistration
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    loyalty_program_id = 56 # int | The identifier of the card-based loyalty program containing the loyalty card. You can get this ID using the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyalty_card_id = 'loyalty_card_id_example' # str | The identifier of the loyalty card. You can get this ID using the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyalty_card_registration = talon_one.LoyaltyCardRegistration() # LoyaltyCardRegistration | body

    try:
        # Unlink customer profile from a loyalty card
        api_response = api_instance.unlink_loyalty_card_from_profile(loyalty_program_id, loyalty_card_id, loyalty_card_registration)
        print("The response of IntegrationApi->unlink_loyalty_card_from_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->unlink_loyalty_card_from_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loyalty_program_id** | **int**| The identifier of the card-based loyalty program containing the loyalty card. You can get this ID using the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | 
 **loyalty_card_id** | **str**| The identifier of the loyalty card. You can get this ID using the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | 
 **loyalty_card_registration** | [**LoyaltyCardRegistration**](LoyaltyCardRegistration.md)| body | 

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unlock_reward**
> IntegrationUnlockRewardResponse unlock_reward(reward_id, integration_unlock_reward_request, dry=dry)

Unlock a reward

Unlock a reward for a customer. If the reward has `pointsRequired` configured, the corresponding loyalty points are deducted from the customer's balance.

To unlock a reward with the points of a loyalty card, provide the card in `loyaltyCardId`. The points are then deducted from the card, and the unlocked reward belongs to the card, which makes it available to all customer profiles linked to that card.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_unlock_reward_request import IntegrationUnlockRewardRequest
from talon_one.models.integration_unlock_reward_response import IntegrationUnlockRewardResponse
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    reward_id = 56 # int | The ID of the reward. You can get the ID with the [List rewards](#tag/Rewards/operation/listRewards) endpoint.
    integration_unlock_reward_request = talon_one.IntegrationUnlockRewardRequest() # IntegrationUnlockRewardRequest | 
    dry = True # bool | When set to `true`, the rule evaluation is performed but no changes are persisted. Use this to preview the outcome of an unlocking. (optional)

    try:
        # Unlock a reward
        api_response = api_instance.unlock_reward(reward_id, integration_unlock_reward_request, dry=dry)
        print("The response of IntegrationApi->unlock_reward:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->unlock_reward: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **reward_id** | **int**| The ID of the reward. You can get the ID with the [List rewards](#tag/Rewards/operation/listRewards) endpoint. | 
 **integration_unlock_reward_request** | [**IntegrationUnlockRewardRequest**](IntegrationUnlockRewardRequest.md)|  | 
 **dry** | **bool**| When set to &#x60;true&#x60;, the rule evaluation is performed but no changes are persisted. Use this to preview the outcome of an unlocking. | [optional] 

### Return type

[**IntegrationUnlockRewardResponse**](IntegrationUnlockRewardResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**409** | Conflict. A reward unlock with this integration ID already exists. |  -  |
**422** | Unprocessable entity. The reward unlock was rejected by the Rule Engine, for example because the customer already unlocked this reward, the customer has insufficient points, or the reward&#39;s eligibility conditions are not met.  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_audience_customers_attributes**
> update_audience_customers_attributes(audience_id, body)

Update profile attributes for all customers in audience

Update the specified profile attributes to the provided values for all
customers in the specified audience.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    audience_id = 56 # int | The ID of the audience.
    body = None # object | body

    try:
        # Update profile attributes for all customers in audience
        api_instance.update_audience_customers_attributes(audience_id, body)
    except Exception as e:
        print("Exception when calling IntegrationApi->update_audience_customers_attributes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **int**| The ID of the audience. | 
 **body** | **object**| body | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_audience_v2**
> Audience update_audience_v2(audience_id, update_audience)

Update audience name

Update the name of the given audience created by a third-party integration.
Sending a request to this endpoint does **not** trigger the Rule Engine.


To update the audience's members, use the [Update customer
profile](#tag/Customer-profiles/operation/updateCustomerProfileV2) endpoint.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.audience import Audience
from talon_one.models.update_audience import UpdateAudience
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    audience_id = 56 # int | The ID of the audience.
    update_audience = talon_one.UpdateAudience() # UpdateAudience | body

    try:
        # Update audience name
        api_response = api_instance.update_audience_v2(audience_id, update_audience)
        print("The response of IntegrationApi->update_audience_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->update_audience_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **int**| The ID of the audience. | 
 **update_audience** | [**UpdateAudience**](UpdateAudience.md)| body | 

### Return type

[**Audience**](Audience.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_customer_profile_audiences**
> update_customer_profile_audiences(customer_profile_audience_request)

Update multiple customer profiles' audiences

Add customer profiles to or remove them from an audience.

The endpoint supports 1000 audience actions (`add` or `remove`) per request.

> [!note] You can also do this using the
> [Update audience](https://docs.talon.one/docs/product/rules/effects/using-effects#updating-an-audience)
> effect.


### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.customer_profile_audience_request import CustomerProfileAudienceRequest
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    customer_profile_audience_request = talon_one.CustomerProfileAudienceRequest() # CustomerProfileAudienceRequest | body

    try:
        # Update multiple customer profiles' audiences
        api_instance.update_customer_profile_audiences(customer_profile_audience_request)
    except Exception as e:
        print("Exception when calling IntegrationApi->update_customer_profile_audiences: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_profile_audience_request** | [**CustomerProfileAudienceRequest**](CustomerProfileAudienceRequest.md)| body | 

### Return type

void (empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_customer_profile_v2**
> CustomerProfileIntegrationResponseV2 update_customer_profile_v2(integration_id, customer_profile_integration_request_v2, run_rule_engine=run_rule_engine, dry=dry, idempotency_key=idempotency_key)

Update customer profile

Update or create a [Customer
Profile](https://docs.talon.one/docs/dev/concepts/entities/customer-profiles).
This endpoint triggers the Rule Builder.

You can use this endpoint to:
- Set attributes on the given customer profile. Ensure you create the attributes in the Campaign Manager, first.
- Modify the audience the customer profile is a member of.

> [!note] **Note**
> - Updating a customer profile returns a response with the requested integration state.
> - The [Has joined an audience](https://docs.talon.one/docs/product/rules/conditions/available-conditions#audience-conditions) and
>   [Has left an audience](https://docs.talon.one/docs/product/rules/conditions/available-conditions#audience-conditions) conditions
>   only trigger through this endpoint.
> - You can use the `responseContent` property to save yourself extra API calls. For example, you can get
>   the customer profile details directly without extra requests.
> - We recommend sending requests sequentially.
>   See [Managing parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#managing-parallel-requests).
> - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archiving-a-campaign) are not considered in rule evaluation when `runRuleEngine` is `true`.

> [!note] To make request processing idempotent for this endpoint, include the `Idempotency-Key` header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.customer_profile_integration_request_v2 import CustomerProfileIntegrationRequestV2
from talon_one.models.customer_profile_integration_response_v2 import CustomerProfileIntegrationResponseV2
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    integration_id = 'integration_id_example' # str | The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.   Once set, you cannot update this identifier.  **Note**: It must be URL-encoded. For example, replace spaces with `%20`. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp). 
    customer_profile_integration_request_v2 = {"attributes":{"Name":"Chris Taylor","Email":"chris.taylor@example.com","SignupDate":"2026-01-21T15:04:05+07:00","PaymentMethod":"Bank transfer"}} # CustomerProfileIntegrationRequestV2 | body
    run_rule_engine = False # bool | Indicates whether to run the Rule Engine.  If `true`, the response includes: - The effects generated by the triggered campaigns are returned in the `effects` property. - The created coupons and referral objects.  If `false`: - The rules are not executed and the `effects` property is always empty. - The response time improves. - You cannot use `responseContent` in the body.  (optional) (default to False)
    dry = True # bool | (Only works when `runRuleEngine=true`) Indicates whether to persist the changes. Changes are ignored when `dry=true`.  When set to `true`, you can use the `evaluableCampaignIds` body property to select specific campaigns to run.  (optional)
    idempotency_key = 'idempotency_key_example' # str | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)

    try:
        # Update customer profile
        api_response = api_instance.update_customer_profile_v2(integration_id, customer_profile_integration_request_v2, run_rule_engine=run_rule_engine, dry=dry, idempotency_key=idempotency_key)
        print("The response of IntegrationApi->update_customer_profile_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->update_customer_profile_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**| The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.   Once set, you cannot update this identifier.  **Note**: It must be URL-encoded. For example, replace spaces with &#x60;%20&#x60;. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp).  | 
 **customer_profile_integration_request_v2** | [**CustomerProfileIntegrationRequestV2**](CustomerProfileIntegrationRequestV2.md)| body | 
 **run_rule_engine** | **bool**| Indicates whether to run the Rule Engine.  If &#x60;true&#x60;, the response includes: - The effects generated by the triggered campaigns are returned in the &#x60;effects&#x60; property. - The created coupons and referral objects.  If &#x60;false&#x60;: - The rules are not executed and the &#x60;effects&#x60; property is always empty. - The response time improves. - You cannot use &#x60;responseContent&#x60; in the body.  | [optional] [default to False]
 **dry** | **bool**| (Only works when &#x60;runRuleEngine&#x3D;true&#x60;) Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  When set to &#x60;true&#x60;, you can use the &#x60;evaluableCampaignIds&#x60; body property to select specific campaigns to run.  | [optional] 
 **idempotency_key** | **str**| A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [optional] 

### Return type

[**CustomerProfileIntegrationResponseV2**](CustomerProfileIntegrationResponseV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**409** | Too many requests or limit reached - Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#managing-parallel-requests).  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_customer_profiles_v2**
> MultipleCustomerProfileIntegrationResponseV2 update_customer_profiles_v2(multiple_customer_profile_integration_request, silent=silent, idempotency_key=idempotency_key)

Update multiple customer profiles

Update (or create) up to 1000 [customer
profiles](https://docs.talon.one/docs/dev/concepts/entities/customer-profiles)
in 1 request.

The `integrationId` must be any identifier that remains stable for
the customer. Do not use an ID that the customer can update
themselves. For example, you can use a database ID.

A customer profile [can be linked to one or more
sessions](https://docs.talon.one/integration-api#tag/Customer-sessions).

> [!note] This endpoint does not trigger the Rule Engine.
> To trigger the Rule Engine for customer profile updates,
> use the [Update customer profile](#tag/Customer-profiles/operation/updateCustomerProfileV2) endpoint.

> [!note] To make request processing idempotent for this endpoint, include the `Idempotency-Key` header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.multiple_customer_profile_integration_request import MultipleCustomerProfileIntegrationRequest
from talon_one.models.multiple_customer_profile_integration_response_v2 import MultipleCustomerProfileIntegrationResponseV2
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    multiple_customer_profile_integration_request = talon_one.MultipleCustomerProfileIntegrationRequest() # MultipleCustomerProfileIntegrationRequest | body
    silent = 'yes' # str | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional) (default to 'yes')
    idempotency_key = 'idempotency_key_example' # str | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)

    try:
        # Update multiple customer profiles
        api_response = api_instance.update_customer_profiles_v2(multiple_customer_profile_integration_request, silent=silent, idempotency_key=idempotency_key)
        print("The response of IntegrationApi->update_customer_profiles_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->update_customer_profiles_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **multiple_customer_profile_integration_request** | [**MultipleCustomerProfileIntegrationRequest**](MultipleCustomerProfileIntegrationRequest.md)| body | 
 **silent** | **str**| Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [optional] [default to &#39;yes&#39;]
 **idempotency_key** | **str**| A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [optional] 

### Return type

[**MultipleCustomerProfileIntegrationResponseV2**](MultipleCustomerProfileIntegrationResponseV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**204** | No content |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_customer_session_v2**
> IntegrationStateV2 update_customer_session_v2(customer_session_id, integration_request, dry=dry, now=now, idempotency_key=idempotency_key)

Update customer session

Update or create a [customer
session](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions).

The endpoint responds with the potential promotion rule
[effects](https://docs.talon.one/docs/dev/integration-api/api-effects) that
match the current cart.

For example, use this endpoint to share the contents of a customer's cart
with Talon.One.

> [!note] **Note**
> - The currency for the session and the cart items in it is the currency set for the Application linked to this session.
> - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archiving-a-campaign) are not considered for rule evaluation.

### Session management

To use this endpoint, start by learning about [customer
sessions](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions)
and their states and refer to the `state` parameter documentation the
request body schema docs below.

### Sessions and customer profiles

- To link a session to a customer profile, set the `profileId` parameter in
the request body to a customer profile's `integrationId`.

- While you can create an anonymous session with `profileId=""`, we
recommend you use a guest ID instead.

- A profile can be linked to simultaneous sessions in different
Applications. Either:
  - Use unique session integration IDs or,
  - Use the same session integration ID across all of the Applications.

> [!note] **Note**
> - If the specified profile does not exist, an empty profile is **created automatically**.
>   You can update it with [Update customer profile](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/updateCustomerProfileV2).
> - Updating a customer session returns a response with the new integration state. Use the `responseContent` property to save yourself extra API calls.
>   For example, you can get the customer profile details directly without extra requests.
> - We recommend sending requests sequentially. See [Managing parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#managing-parallel-requests).

For more information, see:

- The introductory video in [Getting started](https://docs.talon.one/docs/dev/getting-started/overview).
- The [integration tutorial](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one).

> [!note] To make request processing idempotent for this endpoint, include the `Idempotency-Key` header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

* Api Key Authentication (api_key_v1):

```python
import talon_one
from talon_one.models.integration_request import IntegrationRequest
from talon_one.models.integration_state_v2 import IntegrationStateV2
from talon_one.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://yourbaseurl.talon.one
# See configuration.py for a list of all supported configuration parameters.
configuration = talon_one.Configuration(
    host = "https://yourbaseurl.talon.one"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key_v1
configuration.api_key['api_key_v1'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key_v1'] = 'Bearer'

# Enter a context with an instance of the API client
with talon_one.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = talon_one.IntegrationApi(api_client)
    customer_session_id = 'customer_session_id_example' # str | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager's **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with `%20`. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp). 
    integration_request = {"customerSession":{"profileId":"382370BKDB946","cartItems":[{"name":"Wireless Bluetooth Headphones","sku":"AUDIO-WH350","quantity":1,"price":79.99,"weight":310},{"name":"USB-C Charging Cable","sku":"CABLE-USBC-2M","quantity":2,"price":15.99,"weight":40}]},"responseContent":["customerSession","customerProfile"]} # IntegrationRequest | body
    dry = True # bool | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  When set to `true`: - The endpoint considers **only** the payload that you pass when **closing** the session.   When you do not use the `dry` parameter, the endpoint behaves as a typical PUT endpoint. Each update builds upon the previous ones. - You can use the `evaluableCampaignIds` body property to select specific campaigns to run.  [See the docs](https://docs.talon.one/docs/dev/integration-api/dry-requests).  (optional)
    now = '2013-10-20T19:20:30+01:00' # datetime | A timestamp value of a future date that acts as a current date when included in the query.  Use this parameter, for example, to test campaigns that would be evaluated for this customer session in the future (say, [scheduled campaigns](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-schedule)).  > [!note] **Note** > - It must be an RFC3339 timestamp string. > - It can **only** be a date in the future. > - It can **only** be used if the `dry` parameter in the query is set to `true`.  (optional)
    idempotency_key = 'idempotency_key_example' # str | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)

    try:
        # Update customer session
        api_response = api_instance.update_customer_session_v2(customer_session_id, integration_request, dry=dry, now=now, idempotency_key=idempotency_key)
        print("The response of IntegrationApi->update_customer_session_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationApi->update_customer_session_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_session_id** | **str**| The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with &#x60;%20&#x60;. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp).  | 
 **integration_request** | [**IntegrationRequest**](IntegrationRequest.md)| body | 
 **dry** | **bool**| Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  When set to &#x60;true&#x60;: - The endpoint considers **only** the payload that you pass when **closing** the session.   When you do not use the &#x60;dry&#x60; parameter, the endpoint behaves as a typical PUT endpoint. Each update builds upon the previous ones. - You can use the &#x60;evaluableCampaignIds&#x60; body property to select specific campaigns to run.  [See the docs](https://docs.talon.one/docs/dev/integration-api/dry-requests).  | [optional] 
 **now** | **datetime**| A timestamp value of a future date that acts as a current date when included in the query.  Use this parameter, for example, to test campaigns that would be evaluated for this customer session in the future (say, [scheduled campaigns](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-schedule)).  &gt; [!note] **Note** &gt; - It must be an RFC3339 timestamp string. &gt; - It can **only** be a date in the future. &gt; - It can **only** be used if the &#x60;dry&#x60; parameter in the query is set to &#x60;true&#x60;.  | [optional] 
 **idempotency_key** | **str**| A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [optional] 

### Return type

[**IntegrationStateV2**](IntegrationStateV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized - Invalid API key |  -  |
**409** | Too many requests or limit reached - Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#managing-parallel-requests).  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

