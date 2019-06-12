## Table of Contents.

  * [System requirements](#system-requirements)
  * [Obtain Contract Source, Compile and Deploy](#obtain-contract-source-compile-and-deploy)
  * [Tables](#tables)
    * [Account](#account)
    * [Deal](#deal)
    * [Milestone](#milestone)
    * [Reward](#reward)
  * [Actions](#actions)
    * [Create a deal](#create-a-deal)
      * [Overview](#overview)
      * [Params](#params)
      * [Usage](#usage)
    * [Grant deal milestones](#grant-deal-milestones)
      * [Overview](#overview-1)
      * [Params](#params-1)
      * [Usage](#usage-1)
    * [Transfer deal rewards](#transfer-deal-rewards)
      * [Overview](#overview-2)
      * [Params](#params-2)
      * [Usage](#usage-2)
    * [Redeem deal rewards](#redeem-deal-rewards)
      * [Overview](#overview-3)
      * [Params](#params-3)
      * [Usage](#usage-3)
    * [Start deal expiry timer](#start-deal-expiry-timer)
      * [Overview](#overview-4)
      * [Params](#params-4)
      * [Usage](#usage-4)
    * [Start deal rewards expiry timer](#start-deal-rewards-expiry-timer)
      * [Overview](#overview-5)
      * [Params](#params-5)
      * [Usage](#usage-5)

***

### System requirements.


This Smart Contract has been developed and tested on Linux only (Fedora 29). For more information on all supported platforms, go to  this [EOS introductory tutorial](https://developers.eos.io/eosio-home/docs/introduction). To build and deploy the smart contract, the following versions of [eosio](https://github.com/EOSIO/eos) and [eosio.cdt](https://github.com/EOSIO/eosio.cdt) are required.

|           | version     | Installation                                            |
|:----------|:------------|:--------------------------------------------------------|
| eosio     | v1.7.1+     | [go to](https://github.com/EOSIO/eos)                   |
| eosio.cdt | v1.6.1+     | [go to](https://github.com/EOSIO/eosio.cdt/tree/v1.6.1) |


### Obtain Contract Source, Compile and Deploy.


Navigate to your contracts directory.

`cd CONTRACTS_DIR`

Pull the source.

`git clone https://github.com/judeebene/dln.token.git`

This is a private repository, so if you are not able to obtain the source code, contact [Jude](https://github.com/judeebene) for assistance.

Compile the smart contract source code.

`cd ./dln.token/`

Then

`make`

Before the smart contract is deployed, an EOS.IO account to deploy the SC to is created first. Follow this [guideline](https://developers.eos.io/eosio-home/docs/accounts-1) on how to create accounts on the EOS.IO blockchain. You don't have to deploy the smart contract to use it, since the SC has already been deployed on Jungle Testnet using `dealination2` account. Go to [https://jungle.bloks.io/account/dealination2)](https://jungle.bloks.io/account/dealination2) to view the contract's ABI, actions, action params and blocks. To deploy the SC on any EOS blockchain network, use the following commands.

`cd CONTRACTS_DIR/dln.token/`

`cleos --url <EOSIO_BLOCKCHAIN_NODE_URL> set contract <CONTRACT_ACCT> .`

For example.

`cd /home/sudo_su/vrubben/projects/shareqube/dln.token/`

`cleos --url http://node.dealin.io:1888 set contract dealination2 .`

Output.

```
Reading WASM from /home/sudo_su/vrubben/projects/shareqube/dln.token/dln.token.wasm...
Publishing contract...
executed transaction: 8f9b955d45e44839ae041f871d9769c59d555b00cd5c58291c178297f3779475  15824 bytes  4646 us
#         eosio <= eosio::setcode               {"account":"dealination2","vmtype":0,"vmversion":0,"code":"0061736d0100000001ee012560000060057f7e7f7...
#         eosio <= eosio::setabi                {"account":"dealination2","abi":"0e656f73696f3a3a6162692f312e31000d074163636f756e7400010762616c616e6...
warning: transaction executed locally, but may not be confirmed by the network yet         ]
```

After this step, you can now interact with the SC by pushing actions.

### Tables.

Before interacting with the SC, it's good to understand the structure of the Multi index tables in which SC data will be stored. For more details on how EOS.IO Multi index tables work and why they are used, go to [https://developers.eos.io/eosio-cpp/docs/using-multi-index-tables](https://developers.eos.io/eosio-cpp/docs/using-multi-index-tables).

##### Account

Tracks the balance of a single asset belonging to a single EOS.IO account.

| Column name | Type           | Description           |
|:------------|:---------------|:----------------------|
| `balance`   | `eosio::asset` | Token account balance |

##### Deal

Describes a token that is created by the platform account and issued to a merchant account. The merchant account then distributes  the token to customer accounts by granting milestone points for each customer for each time the customer visits the platform for that specific `deal`.

| Column name              | Type                    | Description                                                             |
|:-------------------------|:------------------------|:------------------------------------------------------------------------|
| `supply`                 | `eosio::asset`          | Available total balance of tokens in circulation                        |
| `max_supply`             | `eosio::asset`          | Maximum amount of tokens that can ever be in circulation                |
| `issuer`                 | `eosio::name`           | Merchant EOS account that manages this deal                             |
| `nb_tokens_in_milestone` | `eosio::asset`          | No. of tokens transferred to a customer acct for each milestone granted |
| `milestones`             | `uint64_t`              | No. of milestones for each deal reward                                  |
| `is_deal_expired`        | `bool`                  | A flag set at the time of deal expiry                                   |
| `are_rewards_expired`    | `bool`                  | A flag set on the event of deal rewards expiry                          |
| `created_at`             | `eosio::time_point_sec` | A deal creation timestamp                                               |
| `deal_expiry_date`       | `eosio::time_point_sec` | Date and time the deal is expected to expire                            |
| `rewards_expiry_date`    | `eosio::time_point_sec` | Date and time the deal rewards are expected to expire                   |

##### Milestone

Tracks the balance of milestone points for a specific deal. These milestone points belong to a specific customer account.

| Column name     | Type                 | Description                                                       |
|:----------------|:---------------------|:------------------------------------------------------------------|
| `balance`       | `uint64_t`           | milestone points balance                                          |
| `deal_symbol`   | `eosio::symbol_code` | The symbol of the deal                                            |
| `customer_acct` | `eosio::name`        | A valid EOS.IO account associated with a DealIn platform customer |

##### Reward.

Whenever milestone points accunnulate to certain defined levels, they are converted to rewards automatically. Each rewards balance is associated with a single customer account and deal.

| Column name     | Type                 | Description                                                       |
|:----------------|:---------------------|:------------------------------------------------------------------|
| `balance`       | `uint64_t`           | rewards balance                                                   |
| `deal_symbol`   | `eosio::symbol_code` | The symbol of the deal                                            |
| `customer_acct` | `eosio::name`        | A valid EOS.IO account associated with a DealIn platform customer |


### Actions.

Actions are ways of interacting with smart contracts deployed on EOS.IO blockchain networks.

#### Create a Deal

> Action authenticated by the platform account to create a new loyalty token for a given merchant.

##### Overview

| Action Name     | Action Dealin Docs Name | Type                        |
|:----------------|:------------------------|:----------------------------|
| `createdeal`    | `createDeal()`          | `Dln::Token::CreateDeal`    |

##### Params

| Name                  | Type                 | Description                                                       |
|:----------------------|:---------------------|:------------------------------------------------------------------|
| `merchantAcct`        | `eosio::name`        | A valid EOS.IO account name associated with a merchant            |
| `totalSupply`         | `uint64_t`           | Total supply of tokens to be issues                               |
| `milestones`          | `uint64_t`           | Number of visits to be granted reward                             |
| `nbTokensInReward`    | `uint64_t`           | Number of points in final reward                                  |
| `nbTokensInMilestone` | `uint64_t`           | Number of loyalty tokens in a milestone                           |
| `dealSym`             | `eosio::symbol_code` | Symbol of loyalty point                                           |

##### Usage

```
cleos --url http://node.dealin.io:1888 push action <PLATFORM_ACCOUNT> createdeal '["<MERCHANT_ACCOUNT>", <TOTAL_SUPPLY>, <MILESTONES>, <NB_OF_TOKENS_IN_MILESTONE>, "<DEAL_SYMBOL>"]' -p <PLATFORM_ACCOUNT>@active
```

For example.

```
cleos --url http://node.dealin.io:1888 push action dealination2 createdeal '["merchant1234", 100000, 40, 100, "ABC"]' -p dealination2@active
```

Output.

```
executed transaction: 92fa4b040e914736b998afb4de10ef13cce765a833509d2103814e7a67ef20ae  136 bytes  541 us
#  dealination2 <= dealination2::createdeal     {"merchantAcct":"merchant1234","totalSupply":100000,"milestones":40,"nbTokensInMilestone":100,"dealS...
warning: transaction executed locally, but may not be confirmed by the network yet         ] 
```

Get the details of the newly created Deal.

`cleos --url http://node.dealin.io:1888 get table <PLATFORM_ACCOUNT> <DEAL_SYMBOL> stat`

For example.

`cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

Output.

```
{
  "rows": [{
      "supply": "100000.0000 ABC",
      "max_supply": "100000.0000 ABC",
      "issuer": "merchant1234",
      "nb_tokens_in_milestone": "100.0000 ABC",
      "milestones": 40,
      "is_deal_expired": 0,
      "are_rewards_expired": 0,
      "created_at": "2019-06-08T22:44:12",
      "deal_expiry_date": "1970-01-01T00:00:00",
      "rewards_expiry_date": "1970-01-01T00:00:00"
    }
  ],
  "more": false
}
```

A newly created deal affects `merchantAcct` (issuer) account balance positively by an amount equivalent to the deal's total token supply.

Check merchant token account balance.

`cleos --url http://node.dealin.io:1888 get currency balance <PLATFORM_ACCOUNT> <MERCHANT_ACCOUNT> <DEAL_SYMBOL>`

For example.

`cleos --url http://node.dealin.io:1888 get currency balance dealination2 merchant1234 ABC`

Output.

`100000.0000 ABC`

##### NB:
  * This transaction must be signed by the platform account.
  * `merchantAcct` must be a valid EOS.IO account name.
  * The expression `totalSupply % (milestones * nbTokensInMilestone)` must always return a whole number because the number of rewards cannot be fractional.
  * The values of `totalSupply`, `milestones` and `nbTokensInMilestone` must always be greater than zero.
  * The `dealSym` must be a valid EOS.IO symbol code.
  
    In EOS.IO terms, an `asset` is described by 2 properties: an amount, a symbol. A symbol on the other hand can be broken down into `precision` and a `symbol code`. A symbol code is a string comprised of uppercase letters only and with a maximum length of 7. For example, in `1000.0000 ABC`, `ABC` is the symbol code, `1000` is the amount and `ABC` combined with a precision of `4` makes up the `symbol`.

#### Grant deal milestones.

> Action authenticated by the merchant account to transfer milestones tokens to a participant customer account.

##### Overview.

| Action Name     | Action Dealin Docs Name | Type                        |
|:----------------|:------------------------|:----------------------------|
| `grantdealmns`  | `grantDealMilestones()` | `Dln::Token::GrantDealMns`  |

##### Params

| Name                  | Type                 | Description                                                       |
|:----------------------|:---------------------|:------------------------------------------------------------------|
| `customerAcct`        | `eosio::name`        | Participant customer account.                                     |
| `dealSym`             | `eosio::symbol_code` | Symbol of the loyalty token                                       |
| `nbMilestones`        | `uint64_t`           | Number of milestones to be granted.                               |

##### Usage

**using positional arguments**

```
cleos --url http://node.dealin.io:1888 push action dealination2 grantdealmns '["<RECEIVER_CUSTOMER_ACCT>", "<DEAL_SYMBOL>", <NB_OF_MILESTONE_POINTS>]' -p <LOYALTY_TOKEN_ISSUER_MERCHANT_ACCT>@active
```

For example.

```
cleos --url http://node.dealin.io:1888 push action dealination2 grantdealmns '["customer1234", "ABC", 10]'  -p merchant1234@active
```

Output.

```
executed transaction: f90c12320eaec88733a70a37156b8ec3d9e80067c7a0199b6f2e3574ca09a76c  120 bytes  1395 us
#  dealination2 <= dealination2::grantdealmns   {"customerAcct":"customer1234","dealSym":"ABC","nbMilestones":10}
#  dealination2 <= dealination2::transfer       {"from":"merchant1234","to":"customer1234","quantity":"1000.0000 ABC","memo":"Milestone loyalty poin...
#  merchant1234 <= dealination2::transfer       {"from":"merchant1234","to":"customer1234","quantity":"1000.0000 ABC","memo":"Milestone loyalty poin...
#  customer1234 <= dealination2::transfer       {"from":"merchant1234","to":"customer1234","quantity":"1000.0000 ABC","memo":"Milestone loyalty poin...
warning: transaction executed locally, but may not be confirmed by the network yet         ] 
```

This action affects the merchant and participant customer account balances. An amount of loyalty tokens equivalent to the `number of milestone points passed to the action as (nbMilestones)` multiplied by the deal's `number of loyalty tokens per milestone (nb_tokens_in_milestone)` is transferred from the merchant's account to the participant customer's account.

Other effects of this action are:
  * Increments the deal milestone points balance for that participant account by `nbMilestones`.
  * If the accummulated milestone points exceed the deal's specified number of milestones per reward, an amount of milestones equivalent to `all milestone points that are convertable to rewards` is deducted from the customer's deal milestone points balance and converted to rewards. 
  
The grant deal milstones example above uses the test deal loyalty token `ABC` created in the [Create a deal](#create-a-deal) section above. To confirm that the action effected the expected changes, let's look at:
  * the milestone points balance for participant customer account `customer1234`.
  
    Get milestone balances for all customer milestone points accounts.
    ```
    cleos --url http://node.dealin.io:1888 get table <PLATFORM_ACCOUNT_NAME> <PLATFORM_ACCOUNT_NAME> milestones --index 3 --key-type i64 --upper <CUSTOMER_ACCOUNT_NAME> --lower <CUSTOMER_ACCOUNT_NAME>
    ```
    
    ```
    cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 milestones --index 3 --key-type i64 --upper customer1234 --lower customer1234
    ```
    
    Output.
    
    ```
    {
      "rows": [{
          "id": 0,
          "deal_symbol": "ABC",
          "customer_acct": "customer1234",
          "balance": 10
        }
      ],
      "more": false
    }
    ```
  * the rewards balance for participant customer account `customer1234`.
    Get rewards balances for all customer rewards accounts.
    
    ```
    cleos --url http://node.dealin.io:1888 get table <PLATFORM_ACCOUNT_NAME> <PLATFORM_ACCOUNT_NAME> rewards --index 3 --key-type i64 --upper <CUSTOMER_ACCOUNT_NAME> --lower <CUSTOMER_ACCOUNT_NAME>
    ```
    
    ```
    cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --upper customer1234 --lower customer1234
    ```
    
    Output.
    ```
    {
      "rows": [],
      "more": false
    }
    ```
  * the loyalty token's (`ABC`) balance for merchant account `merchant1234`.
    
    ```
    cleos --url http://node.dealin.io:1888 get currency balance <PLATFORM_ACCOUNT_NAME> <MERCHANT_ACCOUNT_NAME> <LOYALTY_TOKEN_SYMBOL>
    ```
    
    ```
    cleos --url http://node.dealin.io:1888 get currency balance dealination2 merchant1234 ABC
    ```
    
    Output.
    ```
    99000.0000 ABC
    ```
    
    The value above (`99000.0000 ABC`) is a result of deducting, `no. of loyalty tokens in a milestone (100.0000 ABC)` multiplied by the `number of granted milestones (10)`, from the initail merchant's loyalty tokens balance, `100000.0000 ABC`.

  * customer loyalty tokens balance.
    
    ```
    cleos --url http://node.dealin.io:1888 get currency balance <PLATFORM_ACCOUNT_NAME> <CUSTOMER_ACCOUNT_NAME> <LOYALTY_TOKEN_SYMBOL>
    ```
    
    ```
    cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC
    ```
    
    Output.
    ```
    1000.0000 ABC
    ```

##### NB:
* This transaction must be signed by the merchant account that owns deal `dealSym`.
* `nbMilestones` must be greater than zero.
* `customerAcct` must be an existing valid EOS.IO account.
* `dealSym` must be a valid symbol code.

#### Transfer deal rewards.

> Action authenticated by a customer account to transfer reward tokens to another customer account.

This action affects two customer token balance accounts (`from` to `to` EOS.IO accounts). The same two customers' rewards balances are also affected. `from` token and reward balance reduces, whereas, `to` token and reward balance increases with the same amount.  

##### Overview.

| Action Name     | Dealin Docs Action Name | Type                        |
|:----------------|:------------------------|:----------------------------|
| `transferrwds`  | `transferDealReward()`  | `Dln::Token::TransferRwds`  |

##### Params.

| Name                  | Type                 | Description                              |
|:----------------------|:---------------------|:-----------------------------------------|
| `from`                | `eosio::name`        | Sender customer account                  |
| `to`                  | `eosio::name`        | Receiver customer account                |
| `dealSym`             | `eosio::symbol_code` | Symbol of the loyalty point              |
| `nbRewards`           | `uint64_t`           | Number of rewards to be transferred      |

##### Usage

**using positional arguments**

```
cleos --url http://node.dealin.io:1888 push action <PLATFORM_ACCOUNT> transferrwds '["<SENDER_CUSTOMER_ACCOUNT>", "<RECEIVER_CUSTOMER_ACCOUNT>", "DEAL_SYMBOL>", <NB_OF_REWARDS>]' -p <SENDER_CUSTOMER_ACCOUNT>@active
```

For example.

In this example, 2 customer accounts, `customer1234` and `customer2345`, and deal `ABC` are used. Before pushing the action, lets check the current rewards and token balances for both accounts.

* sender account : `customer1234`
  * `ABC` token balance

    `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC`

    Output.

    `21000.0000 ABC`
  * rewards balances.

    `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer1234 --upper customer1234`

    Output.

    ``` 
    {
      "rows": [{
        "id": 0,
        "deal_symbol": "ABC",
        "customer_acct": "customer1234",
        "balance": 5
     }],
     "more": false
    }
    ```

* receiver account : `customer2345`
  * `ABC` token balance

    `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer2345 ABC`

    Output.

    `No balance account found`
  * rewards balances.

    `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer2345 --upper customer2345`

    Output.

    ```
    {
     "rows": [],
     "more": false
    }
    ```
* `ABC` deal.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
       "supply": "100000.0000 ABC",
       "max_supply": "100000.0000 ABC",
       "issuer": "merchant1234",
       "nb_tokens_in_milestone": "100.0000 ABC",
       "milestones": 40,
       "is_deal_expired": 0,
       "are_rewards_expired": 0,
       "created_at": "2019-06-08T22:44:12",
       "deal_expiry_date": "1970-01-01T00:00:00",
       "rewards_expiry_date": "1970-01-01T00:00:00"
     }
   ],
   "more": false
  }
  ```


Transfer 1 reward from customer account `customer1234` to customer account `customer2345`.

```
cleos --url http://node.dealin.io:1888 push action dealination2 transferrwds '["customer1234", "customer2345", "ABC", 1]' -p customer1234@active
```

Output.

```
executed transaction: d1f6fa45446a6f452cbaaff11e46d9fd06e1e669bb32488a245a8ad95ca18e3e  128 bytes  1448 us
#  dealination2 <= dealination2::transferrwds   {"from":"customer1234","to":"customer2345","dealSym":"ABC","nbRewards":1}
#  dealination2 <= dealination2::transfer       {"from":"customer1234","to":"customer2345","quantity":"4000.0000 ABC","memo":"Rewards transferred"}
#  customer1234 <= dealination2::transfer       {"from":"customer1234","to":"customer2345","quantity":"4000.0000 ABC","memo":"Rewards transferred"}
#  customer2345 <= dealination2::transfer       {"from":"customer1234","to":"customer2345","quantity":"4000.0000 ABC","memo":"Rewards transferred"}
warning: transaction executed locally, but may not be confirmed by the network yet         ]
```

The sender customer account token balance should be affected negatively by `1 * 40 * 100.0000 ABC`. On the other hand, the receiver customer account should have `1 * 40 * 100.0000 ABC` more tokens. Let's confirm.

* sender account : `customer1234`
  * `ABC` token balance

    `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC`

    Output.

    `17000.0000 ABC`
  * rewards balances.

    `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer1234 --upper customer1234`

    Output.

    ``` 
    {
      "rows": [{
          "id": 0,
          "deal_symbol": "ABC",
          "customer_acct": "customer1234",
          "balance": 4
      }],
      "more": false
    }
    ```

* receiver account : `customer2345`
  * `ABC` token balance

    `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer2345 ABC`

    Output.

    `4000.0000 ABC`
  * rewards balances.

    `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer2345 --upper customer2345`

    Output.

    ```
    {
      "rows": [{
          "id": 1,
          "deal_symbol": "ABC",
          "customer_acct": "customer2345",
          "balance": 1
        }
      ],
      "more": false
    }
    ```

##### NB:

* This transaction must be signed by the sender customer account (`from`).
* `from` and `to` cannot be the same.
* `from` and `to` must be existing valid EOS.IO accounts.
* `dealSym` must be a valid symbol code.
* `nbRewards` must be greater than zero.


#### Redeem deal rewards. 

> Action authenticated by a customer account to transfer reward tokens back to the merchant account. These tokens are burnt in consequence.

This action affects three SC variables:
* The token balance for the customer account that signs the transaction.
* The rewards balance for the customer account that signs the transaction.
* The total token supply for the deal.

##### Overview.

| Action Name     | Dealin Docs Action Name | Type                        |
|:----------------|:------------------------|:----------------------------|
| `redeemrewrds`  | `redeemDealReward()`    | `Dln::Token::RedeemRewrds`  |

##### Params

| Name                  | Type                 | Description                                                       |
|:----------------------|:---------------------|:------------------------------------------------------------------|
| `customerAcct`        | `eosio::name`        | Participant customer account.                                     |
| `dealSym`             | `eosio::symbol_code` | Symbol of the loyalty token                                       |
| `nbRewards`           | `uint64_t`           | Number of rewards to be redeemed.                                 |

##### Usage

**using positional arguments**

```
cleos --url http://node.dealin.io:1888 push action dealination2 redeemrewrds '["<CUSTOMER_ACCOUNT>", "<DEAL_SYMBOL>", <NB_OF_REWARDS>]' -p <CUSTOMER_ACCOUNT>@active
```

For example.

In this example, customer account `customer1234` and deal symbol `ABC` are used. Before pushing the action, lets check the current rewards and token balances for customer account `customer1234` and deal's `ABC` total token supply.

* `customer1234` token balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC`

    Output.

    `17000.0000 ABC`

* `customer1234` rewards balance.

  `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer1234 --upper customer1234`

    Output.

    ```
    {
       "rows": [{
           "id": 0,
           "deal_symbol": "ABC",
           "customer_acct": "customer1234",
           "balance": 4
       }],
       "more": false
    }
    ```

* deal `ABC` current total token supply.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
        "supply": "100000.0000 ABC",
        "max_supply": "100000.0000 ABC",
        "issuer": "merchant1234",
        "nb_tokens_in_milestone": "100.0000 ABC",
        "milestones": 40,
        "is_deal_expired": 0,
        "are_rewards_expired": 0,
        "created_at": "2019-06-08T22:44:12",
        "deal_expiry_date": "1970-01-01T00:00:00",
        "rewards_expiry_date": "1970-01-01T00:00:00"
      }
    ],
    "more": false
  }
  ```

Let's redeem 2 rewards from customer account `customer1234`.

```
cleos --url http://node.dealin.io:1888 push action dealination2 redeemrewrds '["customer1234", "ABC", 2]' -p customer1234@active
```

Output.

```
executed transaction: 6eb789273b2c80ee338df443d5fc9872e3096f5f120533642743b967ebb4692e  120 bytes  927 us
#  dealination2 <= dealination2::redeemrewrds   {"customerAcct":"customer1234","dealSym":"ABC","nbRewards":2}
warning: transaction executed locally, but may not be confirmed by the network yet         ]
```

This transaction reduces:
* `ABC` total token supply by `2 * 40 * 100.0000 ABC`.
* `customer1234` token balance by `2 * 40 * 100.0000 ABC`.
* `customer1234` rewards balance by `2`.

Let's check the current rewards and token balances for customer account `customer1234` and deal `ABC` total token supply. Compare the results below with the observations made above before executing the `redeemrewrds` transaction.

* `customer1234` token balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC`

    Output.

    `9000.0000 ABC`

* `customer1234` rewards balance.

  `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer1234 --upper customer1234`

    Output.

    ```
    {
      "rows": [{
          "id": 0,
          "deal_symbol": "ABC",
          "customer_acct": "customer1234",
          "balance": 2
        }
      ],
      "more": false
    }
    ```

* deal `ABC` current total token supply.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
        "supply": "92000.0000 ABC",
        "max_supply": "100000.0000 ABC",
        "issuer": "merchant1234",
        "nb_tokens_in_milestone": "100.0000 ABC",
        "milestones": 40,
        "is_deal_expired": 0,
        "are_rewards_expired": 0,
        "created_at": "2019-06-08T22:44:12",
        "deal_expiry_date": "1970-01-01T00:00:00",
        "rewards_expiry_date": "1970-01-01T00:00:00"
      }
    ],
    "more": false
  }
  ```

##### NB:

* This transaction is signed by `customerAcct`.
* `nbRewards` must be greater than zero.
* `customerAcct` must be an existing valid EOS.IO account.
* `dealSym` must be a valid symbol code.

#### Start deal expiry timer.

> Action authenticated by the platform account to initiate a timer upon which all undistributed tokens and all granted milestones (not yet transformed into rewards) will de burnt.

This action:
* Destroys all milestones points (undistributed) for the specified deal.
* Burns tokens worth the total number of milestones destroyed multiplied by the value of each milestone point.
* Burns all tokens held by the merchant account associated with the deal in question.
* Sets the `is_deal_expired` flag for the specified deal. After the expiry, milestones for the specified deal cannot be granted to any customer account.
* Executes a deferred transaction.
* Sets the `deal_expiry_date` timestamp for that deal.

##### Overview.

| Action Name     | Dealin Docs Action Name        | Type                        |
|:----------------|:-------------------------------|:----------------------------|
| `dexpirytimer`  | `startDealExpiryTimer()`       | `Dln::Token::DexpiryTimer`  |

##### Params.

| Name                  | Type                 | Description                                                       |
|:----------------------|:---------------------|:------------------------------------------------------------------|
| `dealExpiry`          | `uint64_t`           | Number of seconds after which all undistributed tokens and milestones are burnt. |
| `dealSym`             | `eosio::symbol_code` | Symbol of the loyalty token                                       |

##### Usage.

**using positional arguments**

```
cleos --url http://node.dealin.io:1888 push action dealination2 dexpirytimer '[<TIMEOUT_IN_SECS>, "<DEAL_SYMBOL>"]' -p <PLATFORM_ACCOUNT>@active
```

For example.

Before initiating the `dexpirytimer` action, let's check the current issuer merchant account balance (`ABC`), all milestone points balances for deal `ABC` and token balances for customer accounts (`ABC`) `customer1234` and `customer2345`.

* merchant account balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 merchant1234 ABC`

  Output.

  `79000.0000 ABC`

* undistributed milestones for deal `ABC`.

  `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 milestones --index 2 --key-type i64 --upper ABC --lower ABC`

  Output.

  ```
  {
    "rows": [{
        "id": 0,
        "deal_symbol": "ABC",
        "customer_acct": "customer1234",
        "balance": 10
      }
    ],
    "more": false
  }
  ```

* deal `ABC` tokens supply, `deal_expiry_date` timestamp and `is_deal_expired` flag.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
        "supply": "92000.0000 ABC",
        "max_supply": "100000.0000 ABC",
        "issuer": "merchant1234",
        "nb_tokens_in_milestone": "100.0000 ABC",
        "milestones": 40,
        "is_deal_expired": 0,
        "are_rewards_expired": 0,
        "created_at": "2019-06-08T22:44:12",
        "deal_expiry_date": "1970-01-01T00:00:00",
        "rewards_expiry_date": "1970-01-01T00:00:00"
      }
    ],
    "more": false
  }
  ```

Let's start a timer upon which all undistributed tokens and all granted milestones (not yet transformed into rewards) will de burnt. The `dealExpiry` will be set to `30 secs`.

`cleos --url http://node.dealin.io:1888 push action dealination2 dexpirytimer '[30, "ABC"]' -p dealination2@active`

Output.

```
executed transaction: 417fed23ad81c91d828a665a5278554e95f2f30d7368279de6c51a556c087ec8  152 bytes  793 us
#  dealination2 <= dealination2::dexpirytimer   {"dealExpiry":30,"dealSym":"ABC"}
warning: transaction executed locally, but may not be confirmed by the network yet         ]
```

Let's wait for 30 secs then, repeat the tests above.


* merchant account balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 merchant1234 ABC`

  Output.

  `Account balance not found`

* undistributed milestones for deal `ABC`.

  `cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 milestones --index 2 --key-type i64 --upper ABC --lower ABC`

  Output.

  ```
  {
    "rows": [],
    "more": false
  }
  ```

* deal `ABC` tokens `supply`, `deal_expiry_date` timestamp and `is_deal_expired` flag.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
        "supply": "12000.0000 ABC",
        "max_supply": "100000.0000 ABC",
        "issuer": "merchant1234",
        "nb_tokens_in_milestone": "100.0000 ABC",
        "milestones": 40,
        "is_deal_expired": 1,
        "are_rewards_expired": 0,
        "created_at": "2019-06-08T22:44:12",
        "deal_expiry_date": "2019-06-12T22:17:36",
        "rewards_expiry_date": "1970-01-01T00:00:00"
      }
    ],
    "more": false
  }
  ```

The deal's token supply is at `12000.0000 ABC` because there are rewards that haven't been redeemed or burnt, yet.

##### NB:

* This transaction must be signed by the platform account, `dealination2`.
* `dealSym` must be a valid symbol code and must represent an existent deal.
* `dealExpiry` must be greater than / equal to zero.

#### Start deal rewards expiry timer.

> Action authenticated by the platform account to initiate a timer upon which all unused rewards will de burnt.

This action:

* Destroys all rewards (unused) for the specified deal.
* Burns deal loyalty tokens held by all customer accounts.
* Sets `are_rewards_expired` flag.
* Sets `rewards_expiry_date` timestamp for that deal.
* Executes a deferred transaction.

##### Overview.

| Action Name     | Dealin Docs Action Name        | Type                        |
|:----------------|:-------------------------------|:----------------------------|
| `rexpirytimer`  | `startDealRewardExpiryTimer()` | `Dln::Token::RexpiryTimer`  |

##### Params.

| Name                  | Type                 | Description                                                       |
|:----------------------|:---------------------|:------------------------------------------------------------------|
| `dealRewardExpiry`    | `uint64_t`           | Number of seconds after which all unused rewards will be burnt.   |
| `dealSym`             | `eosio::symbol_code` | Symbol of the loyalty token                                       |

##### Usage.

**using positional arguments**

```
cleos --url http://node.dealin.io:1888 push action dealination2 rexpirytimer '[<TIMEOUT_IN_SECS>, "<DEAL_SYMBOL>"]' -p <PLATFORM_ACCOUNT>@active
```

For example.

This example will use deal symbol `ABC` and customer accounts `customer1234` and `customer2345`. Let's check all the rewards balances for this deal and token balances for `customer1234` and `customer2345`.

* rewards balances.

  ```
  cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 2 --key-type i64 --lower ABC --upper ABC
  ```

  Output.

  ```
  {
    "rows": [{
        "id": 0,
        "deal_symbol": "ABC",
        "customer_acct": "customer1234",
        "balance": 2
      },{
        "id": 1,
        "deal_symbol": "ABC",
        "customer_acct": "customer2345",
        "balance": 1
      }
    ],
    "more": false
  }
  ```

* `customer1234` token `ABC` balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC`

  Output.

  `8000.0000 ABC`

* `customer2345` token `ABC` balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer2345 ABC`

  Output.

  `4000.0000 ABC`

* deal `ABC` tokens `supply`, `rewards_expiry_date` timestamp and `are_rewards_expired` flag.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
        "supply": "12000.0000 ABC",
        "max_supply": "100000.0000 ABC",
        "issuer": "merchant1234",
        "nb_tokens_in_milestone": "100.0000 ABC",
        "milestones": 40,
        "is_deal_expired": 1,
        "are_rewards_expired": 0,
        "created_at": "2019-06-08T22:44:12",
        "deal_expiry_date": "2019-06-12T22:17:36",
        "rewards_expiry_date": "1970-01-01T00:00:00"
      }
    ],
    "more": false
  }
  ```

Let's start a timer upon which all unused rewards will de burnt. The `dealRewardExpiry` will be set to 30 secs.

`cleos --url http://node.dealin.io:1888 push action dealination2 rexpirytimer '[30, "ABC"]' -p dealination2@active`

Output.

```
executed transaction: c092a34ef52c3ba2db4b4f377864de2272c1255f2a45f2faaf3a042269023428  152 bytes  870 us
#  dealination2 <= dealination2::rexpirytimer   {"dealRewardExpiry":30,"dealSym":"ABC"}
warning: transaction executed locally, but may not be confirmed by the network yet         ]
```

Let's wait for 30 secs then, repeat the tests above.

* rewards balances.

  ```
  cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 2 --key-type i64 --lower ABC --upper ABC
  ```

  Output.

  ```
  {
    "rows": [],
    "more": false
  }
  ```

* `customer1234` token `ABC` balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer1234 ABC`

  Output.

  `Account balance not found`

* `customer2345` token `ABC` balance.

  `cleos --url http://node.dealin.io:1888 get currency balance dealination2 customer2345 ABC`

  Output.

  `Account balance not found`

* deal `ABC` tokens `supply`, `rewards_expiry_date` timestamp and `are_rewards_expired` flag.

  `cleos --url http://node.dealin.io:1888 get table dealination2 ABC stat`

  Output.

  ```
  {
    "rows": [{
        "supply": "0.0000 ABC",
        "max_supply": "100000.0000 ABC",
        "issuer": "merchant1234",
        "nb_tokens_in_milestone": "100.0000 ABC",
        "milestones": 40,
        "is_deal_expired": 1,
        "are_rewards_expired": 1,
        "created_at": "2019-06-08T22:44:12",
        "deal_expiry_date": "2019-06-12T22:17:36",
        "rewards_expiry_date": "2019-06-12T22:57:03"
      }
    ],
    "more": false
  }
  ```

After the deal and rewards have expired:

* `is_deal_expired` and `are_rewards_expired` flags must be set.
* `deal_expiry_date` and `rewards_expiry_date` timestamps must be set to more recent timestamps as compared to `created_at` timestamp.
* `supply` must be zero.

##### NB:

* This transaction must be signed by the platform account, `dealination2`.
* `dealSym` must be a valid symbol code and must represent an existent deal.
* `dealRewardExpiry` must be greater than / equal to zero.

  
















 
