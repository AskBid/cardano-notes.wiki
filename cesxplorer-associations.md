- [`delegations` turning into `activeStakes` mechanisms](https://github.com/AskBid/cardano-notes/wiki/cesxplorer-associations#delegations-turning-into-activestakes-mechanisms)
- [`rewards`](https://github.com/AskBid/cardano-notes/wiki/cesxplorer-associations#rewards)

rewards will show you all the rewards ever gathered from a certain stake_address no matter if those were withdrawn or not.

***

### `delegations` turning into `activeStakes` mechanisms

this query gets all the delegations that where activated/transacted/registered in `epochNo 232`
```graphql
{ delegations(limit: 100, 
  where: {transaction: {
    block: {
      epoch: {
        number: {_eq: 232}
      }
    }
  }}) {
    transaction {
      block {
        epochNo
      }
    }
  	address
    stakePool {
      id
    }
	} 
}
```
one of the result is the following delegation:
```graphql
[..., 
{
  "address": "stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395",
  "stakePool": {
    "id": "pool1lurfk0k0wwx54hlg8a7zp3jtstu57u59aeq7aketl55hknmmtu0"
  }
}, 
...]
```
this (`pool1lurfk0k0`) is Pool **TNTM**
<br>
let's now look up for that address `stake1u83qdz` as `activeStake` for the `epochNo 232`
```graphql
{ activeStake(where: {epochNo: {_eq: 232}, address: {_eq:"stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395"}}) {
    address
    amount
    epochNo
    registeredWith {
      id
    }
  } 
}
```
it will tell us that the current activeStake is wiht Pool `pool1kkfkdces` **1PCT9**
```graphql
{
  "data": {
    "activeStake": [
      {
        "address": "stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395",
        "amount": "51248910235",
        "epochNo": 232,
        "registeredWith": {
          "id": "pool1kkfkdces5mdcyc9dn2hgg3463jggjvw3h89nejjarkz25uavaqu"
        }
      }
    ]
  }
}
```
This confirms that the `epochNo` of the object `delegations` is when the delegation has been registered, but it will become active stake at `epochNo + 2`.

A confirmation came when on pool.pm 1 day ago this was recorded
```
50,895 ₳
stake1u83qdz
1PCT9 → TNTM
```
same address ~same amount.
it also tells us that pool.pm records livestakes moves and not activestake moves.

<br>

now if we select all delegations relative to our stake address `stake1u83qdz` we can see when this address delegated to Pool `pool1kkfkdces` **1PCT9**
```graphql
{ delegations(limit: 100, 
  where: {address: 
    {_eq: "stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395"}}) {
    transaction {
      block {
        epochNo
      }
    }
  	address
    stakePool {
      id
    }
	} 
}
```

which returned:
```graphql
[...,
      {
        "transaction": {
          "block": {
            "epochNo": 225
          }
        },
        "address": "stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395",
        "stakePool": {
          "id": "pool1kkfkdces5mdcyc9dn2hgg3463jggjvw3h89nejjarkz25uavaqu"
        }
      },
...]
```
now if we look at this stake address (`stake1u83qdz`)'s activeStake for `epochNo = 225 + 2` we should see it registered to `pool1kkfkdces` **1PCT9**, while if we look to `epochNo = 232 + 1`, should be a different pool.
```graphql
{ activeStake(where: {epochNo: {_eq: 227}, address: {_eq:"stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395"}}) {
    address
    amount
		epochNo
  	registeredWith {
      id
    }
	} 
}
```
returns:
```graphql
{
  "data": {
    "activeStake": [
      {
        "address": "stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395",
        "amount": "46102799548",
        "epochNo": 227,
        "registeredWith": {
          "id": "pool1kkfkdces5mdcyc9dn2hgg3463jggjvw3h89nejjarkz25uavaqu"
        }
      }
    ]
  }
}
```

<br>

`epochNo = 225 + 1`...
```graphql

{ activeStake(where: {epochNo: {_eq: 226}, address: {_eq:"stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395"}}) {
    address
    amount
		epochNo
  	registeredWith {
      id
    }
	} 
}

```

...returns a different pool.

```graphql
{
  "data": {
    "activeStake": [
      {
        "address": "stake1u83qdzjm4xnde3mjlkq2m6x6nkcd393l9jgtyy8wep9etecfcu395",
        "amount": "46071272974",
        "epochNo": 226,
        "registeredWith": {
          "id": "pool1ekhy5xsgjaq38em75vevk8df0k0rljju77tljw288ys5kumqce5"
        }
      }
    ]
  }
}

```

***

<br>

### `rewards`

this gives the rewards that were earned during epoch 222 for pool **SWAN** `pool1cuxntl7ppq` which produce that block on epoch 222. Therefore the rewards are not related to when they are calculated or transacted but to when the block that earned them was produced.

```graphql
{ stakePools(where: 
  {
    id: {_eq: "pool1cuxntl7ppq6g9992cphc7t7xt6hghmevgu3u2d0tczps5hu6070"},
    rewards: {earnedIn: {number: {_eq: 222}}}
  })
  {
  id
  rewardAddress
  fixedCost
  margin
  pledge
  rewards {
    address
    amount
  }
}}
```

also important to notice that the `rewards` include the `rewards` address of the pool itself, and that is actually the stakeaddress where the addresses of the pledge relates to.

```graphql
{
  "data": {
    "stakePools": [
      {
        "id": "pool1cuxntl7ppq6g9992cphc7t7xt6hghmevgu3u2d0tczps5hu6070",
        "rewardAddress": "stake1u92pkq5762duqfm2x5788nwp4fdmsu4cgkj2wggsudc8pqga4s95a",
        "fixedCost": "340000000",
        "margin": 0,
        "pledge": "25100000000",
        "rewards": [
          {
            "address": "stake1u92pkq5762duqfm2x5788nwp4fdmsu4cgkj2wggsudc8pqga4s95a",
            "amount": "1413875585"
          },
          {
            "address": "stake1u8yjxvsk4qhudlm92a84cwve746pkczf3h4879yvyhv0q2qdjgsr6",
            "amount": "16716629"
          },
          {
            "address": "stake1u8wwyhe6f2nsamlu88yjxr6g05tqz246lzldjg4z8z0c35qftkr70",
            "amount": "351429"
          }
        ]
      }
    ]
  }
}
```

`rewards_aggregate` can work related only to `epochNo` too.
```graphql
{ stakePools(where: 
  {id: {_eq: "pool1cuxntl7ppq6g9992cphc7t7xt6hghmevgu3u2d0tczps5hu6070"},
  rewards: {earnedIn: {number: {_eq: 222}}}
  }
){
  id
  rewardAddress
  fixedCost
  margin
  pledge
  rewards_aggregate {
    aggregate {sum {amount}}
  }
}}
```
```graphql
{
  "data": {
    "stakePools": [
      {
        "id": "pool1cuxntl7ppq6g9992cphc7t7xt6hghmevgu3u2d0tczps5hu6070",
        "rewardAddress": "stake1u92pkq5762duqfm2x5788nwp4fdmsu4cgkj2wggsudc8pqga4s95a",
        "fixedCost": "340000000",
        "margin": 0,
        "pledge": "25100000000",
        "rewards_aggregate": {
          "aggregate": {
            "sum": {
              "amount": "1430943643"
            }
          }
        }
      }
    ]
  }
}
```

and now an epoch for which **SWAN** didn't have any rewards:
```graphql
{ stakePools(where: 
  {id: {_eq: "pool1cuxntl7ppq6g9992cphc7t7xt6hghmevgu3u2d0tczps5hu6070"},
  rewards: {earnedIn: {number: {_eq: 223}}}
  }
){
  id
  rewardAddress
  fixedCost
  margin
  pledge
  rewards_aggregate {
    aggregate {sum {amount}}
  }
}}
```
empty:
```graphql
{
  "data": {
    "stakePools": []
  }
}
```

<br>

here we query for all the rewards taken in each epoch from that stake address. Then we ask what stakepool was active for that stake in that epoch, but the attributes of the Pool won't be related to that epochNo, will just be giving the current details of that stakePool.
here for instance we look at all the rewards for one of my addresses that staked for **SWAN** during the epochNo 222 when SWAN got 1 block. The pledge was back then around 300k, yet the pool pledge for that rewards shows the current pledge (EpochNo 232) of 25k.
```graphql
{
  rewards(where: 
    {address: {_eq: "stake1u8yjxvsk4qhudlm92a84cwve746pkczf3h4879yvyhv0q2qdjgsr6"}}){
    address
		earnedIn {
      number
    }
    amount
    stakePool {
      id
      pledge
    }
  }
}

```
returns:
```graphql
{
  "data": {
    "rewards": [
      {
        "address": "stake1u8yjxvsk4qhudlm92a84cwve746pkczf3h4879yvyhv0q2qdjgsr6",
        "earnedIn": {
          "number": 222
        },
        "amount": "16716629",
        "stakePool": {
          "id": "pool1cuxntl7ppq6g9992cphc7t7xt6hghmevgu3u2d0tczps5hu6070",
          "pledge": "25100000000"
        }
      },
...]}}
```