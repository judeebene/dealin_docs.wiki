# DealIn MVP Token Smart Contract Requirements
## Actors
|Name|Role description|
|--|--|
|**DealIn smart contract owner**|Creates and issues loyalty tokens to merchants. Set timers for deal and reward expiry.|
|**Merchant**|Grants tokens to participant customers (milestones). When the number of milestones required for a Reward is attained, the customer gets a Reward|
|**Participant customer**|Can redeem rewards to the merchant account, in which case it is burnt. Can also transfer rewards, not milestones tokens to another customer with existing account.|

## Entities
|Name|Description|
|--|--|
|**Loyalty points**|This is the basic unit of assets created by the DealIn platforn owner and issued to merchants when deals are created.|
|**Milestones**|This is the number of loyalty points a participant customer receives at each visit to the business for the deal.|
|**Rewards**|When the required number of milestones is attained a reward is granted to the participating customer. The reward is an non fungible asset that can't be divided. It is redeemed and transferred in a whole or nothing.|

### Example
A merchant creating a deal for a total supply of tokens of 10,000, with 10 milestones per reward, and  a reward worth 50 points will have a possible total number of rewards of  10,000/50 = 200 rewards, and each milestone will move five points (5=50/10).

## Flows for Smart Contract Interface
![Smart contract interface](https://github.com/judeebene/dealin_docs/blob/master/dealin-sc-sd.png)

### Action details
#### createDeal()

Action authenticated by the platform account to create a new loyalty token for a given merchant.

|Parameter|Description|
|--|--|
|**merchantAcct**|EOS account name of the merchant|
|**totalSupply**|Total supply of tokens to be issues|
|**milestones**|Number of visits to be granted reward|
|**reward**|Number of points in final reward|
|**nbTokensInMilestone**|Number of loyalty tokens in a milestone|
|**symbol**|Symbol of loyalty point|
|**date**|date of deal creation |

#### startDealExpiryTimer()

Action authenticated by the platform account to initiate a timer upon which all undistributed tokens and all granted milestones (not yet transformed into rewards) will de burnt.

|Parameter|Description|
|--|--|
|**dealExpiry**|Number of seconds after which all undistributed tokens and milestones are burnt.|
|**symbol**|Symbol of the loyalty point|

#### startDealRewardExpiryTimer()

Action authenticated by the platform account to initiate a timer upon which all unused rewards will de burnt.

|Parameter|Description|
|--|--|
|**dealRewardExpiry**|Number of seconds after which all unused rewards will be burnt.|
|**symbol**|Symbol of the loyalty point|

#### grantDealMilestones()

Action authenticated by the merchant account to transfer milestones tokens to a participant customer account.

|Parameter|Description|
|--|--|
|**nbMilestones**|Number of milestones to be granted.|
|**customerAcct**|Participant customer account.|
|**symbol**|Symbol of the loyalty point|

#### redeemDealReward()

Action authenticated by a customer account to transfer reward tokens tokens back to the merchant  account. These tokens are burnt in consequence.

|Parameter|Description|
|--|--|
|**nbRewards**|Number of rewards to be redeemed.|
|**symbol**|Symbol of the loyalty point|

#### transferDealReward()

Action authenticated by a customer account to transfer reward tokens tokens to another customer account.

|Parameter|Description|
|--|--|
|**nbRewards**|Number of rewards to be transferred.|
|**customerAcct**|Destination customer account.|
|**symbol**|Symbol of the loyalty point|

#### getTokenBalance()

A merchant authenticated action to get the balance of loyalty tokens not yet distributed.

|Parameter|Description|
|--|--|
|**merchantAcct**|Issuing merchant account.|
|**symbol**|Symbol of the loyalty point|

#### getMilestoneBalance()

A customer authenticated action to get the balance of accrued milestones.

|Parameter|Description|
|--|--|
|**customerAcct**|Customer account.|
|**symbol**|Symbol of the loyalty point|

#### getRewardBalance()

A customer authenticated action to get the balance of accrued rewards.

|Parameter|Description|
|--|--|
|**customerAcct**|Customer account.|
|**symbol**|Symbol of the loyalty point|