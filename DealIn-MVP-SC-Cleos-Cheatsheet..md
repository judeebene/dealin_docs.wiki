## Table of Contents.

* [View table data](#view-table-data)
  * [Accounts table](#accounts-table)
  * [Deals table](#deals-table)
  * [Milestones table](#milestones-table)
  * [Rewards table](#rewards-table)

***

#### View table data.
`cleos --url http://node.dealin.io:1888 get table`

**positionals**

| Name             | Type               |
|:-----------------|:-------------------|
| `account`        | TEXT               |
| `scope`          | TEXT               |
| `table`          | TEXT               |

full cleos command for viewing table data.

`cleos --url http://node.dealin.io:1888 get table <PLATFORM_ACCOUNT> <SCOPE> <TABLE_NAME>`

Use `dealination2` as the PLATFORM_ACCOUNT.

##### Accounts table.

| Actual Multi-Index table name | Scope                                                                            |
|:------------------------------|:---------------------------------------------------------------------------------|
| `accounts`                    | EOS.IO account. Can either be a merchant's, customer's or even the platform acct |

`cleos --url http://node.dealin.io:1888 get table dealination2 <SCOPE> accounts`

For example.

`cleos --url http://node.dealin.io:1888 get table dealination2 merchant1234 accounts`

Output.

```
{
  "rows": [{
      "balance": "99000.0000 ABC"
    },{
      "balance": "100000.0000 CCC"
    },{
      "balance": "100000.0000 DCDC"
    }
  ],
  "more": false
}
```

##### Deals table.

| Actual Multi-Index table name | Scope         |
|:------------------------------|:--------------|
| `stat`                        | A deal symbol |

`cleos --url http://node.dealin.io:1888 get table dealination2 <SCOPE> stat`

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

##### Milestones table.

| Actual Multi-Index table name | Scope            |
|:------------------------------|:-----------------|
| `milestones`                  | Platform account |

`cleos --url http://node.dealin.io:1888 get table dealination2 <SCOPE> milestones`

The platform account will always be the SCOPE in the case of the `milestones` table. Therefore, the cleos command for viewing milestones data should be:

`cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 milestones`

There is one problem with scoping table data using the platform account: there will always be one scope, hence, the command above pulls all milestone balances for all customer accounts. I added 3 more `indexes` to address that
problem.

| Secondary key number (used by `cleos`) | Secondary key name (used by `eosjs`)    | Description                          | Usage                                    |
|:-------------|:--------------|:-------------------------------------|:-----------------------------------------|
| 2            | `mbysymbol`   | Index table data using deal symbol.  | When grouping milestone balances by deal |
| 3            | `mbycustomer` | Index table data using customer acct | When grouping milestone balances by customer acct|
| 4            | `mbygroupids` | Index data by customer acct & deal symbol | Creates a unique key for each customer account and deal symbol |

Used together with `--lower` and `--upper` cleos options, these indexes make it possible to fetch milestones balances for a single customer account or milestones balances for a single deal.

**By Deal**

```
cleos --url http://node.dealin.io:1888 get table dealination2 <PLATFORM_ACCOUNT> milestones --index 2 --key-type i64 --lower <DEAL_SYMBOL> --upper <DEAL_SYMBOL>
```

For example.

`cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 milestones --index 2 --key-type i64 --lower ABC --upper ABC`

Output.

```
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

**By Customer account**

```
cleos --url http://node.dealin.io:1888 get table dealination2 <PLATFORM_ACCOUNT> milestones --index 3 --key-type i64 --lower <CUSTOMER_ACCOUNT> --upper <CUSTOMER_ACCOUNT>
```

For example.

```
cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 milestones --index 3 --key-type i64 --lower customer1234 --upper customer1234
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

##### Rewards table.

| Actual Multi-Index table name | Scope            |
|:------------------------------|:-----------------|
| `rewards`                     | Platform account |

`cleos --url http://node.dealin.io:1888 get table dealination2 <SCOPE> rewards`

The milestones and the rewards tables are implemented in the same way in that, data is scoped using the platform account and they all have 3 secondary keys. The cleos command for viewing rewards table data should be:

`cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards`

But just like in the case of milestones table data, this command pulls all rewards balances for all customer accounts. The table below provides a brief description of the secondary keys for table rewards.

| Secondary key number (used by `cleos`) | Secondary key name (used by `eosjs`)    | Description                          | Usage                            |
|:-------------|:--------------|:-------------------------------------|:-----------------------------------------|
| 2            | `rbysymbol`   | Index table data using deal symbol.  | When grouping rewards balances by deal   |
| 3            | `rbycustomer` | Index table data using customer acct | When grouping rewards balances by customer acct|
| 4            | `rbygroupids` | Index data by customer acct & deal symbol | Creates a unique key for each customer account and deal symbol |

The cleos commands used to fetch data from rewards table are quite similar to the commands used when fetching data from milestones table. The only difference is the table name. 

**By Deal**

```
cleos --url http://node.dealin.io:1888 get table dealination2 <PLATFORM_ACCOUNT> rewards --index 2 --key-type i64 --lower <DEAL_SYMBOL> --upper <DEAL_SYMBOL>
```

For example.

`cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 2 --key-type i64 --lower ABC --upper ABC`

Output.

```
{
  "rows": [{
      "id": 0,
      "deal_symbol": "ABC",
      "customer_acct": "customer1234",
      "balance": 5
    }
  ],
  "more": false
}
```

**By Customer account**

```
cleos --url http://node.dealin.io:1888 get table dealination2 <PLATFORM_ACCOUNT> rewards --index 3 --key-type i64 --lower <CUSTOMER_ACCOUNT> --upper <CUSTOMER_ACCOUNT>
```

For example.

```
cleos --url http://node.dealin.io:1888 get table dealination2 dealination2 rewards --index 3 --key-type i64 --lower customer1234 --upper customer1234
```

Output.

```
{
  "rows": [{
      "id": 0,
      "deal_symbol": "ABC",
      "customer_acct": "customer1234",
      "balance": 5
    }
  ],
  "more": false
}
```
 


