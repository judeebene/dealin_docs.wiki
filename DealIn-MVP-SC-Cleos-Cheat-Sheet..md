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
