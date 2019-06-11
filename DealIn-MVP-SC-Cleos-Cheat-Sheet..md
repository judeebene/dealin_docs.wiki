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


