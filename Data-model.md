Textual description of all entities and relations in flatbuffer format is available [by this link](https://gist.github.com/Warchant/b7049e2f0653bd30c78f06b283c30bf0).

### Asset

Each asset can be uniquely identified by *ledger name*, *domain name* and *asset name*:

```
[Asset|
  ledger_name: string
  domain_name: string
  asset_name:  string
]
```

it is needed for [permission model](https://github.com/hyperledger/iroha/wiki/Permissions).

To represent some value *Asset* has `prop` (properties) and `logic`:

```
prop:  [KeyValueObject];
logic: Logic;
```

Properties -- are just an array of key-value pairs, where key is `string` and value is `byte array`. For example:

```
prop: {
  "amount": 100,
  "precision": 39
}
```

Using properties users are able to create assets of any complexity.

`Logic` is the implementation of commands:

- add 
- remove
- transfer

Implementation is stored as Chaincode.

### Account

Each account is identified by its *public key*. Account has 0..* assets:

```
[Account] 1 --> 0..* [Asset]
```

two assets with the same *asset name* but different *domain name* are different assets.

To perform certain actions it is necessary to receive `N` signatures from any of `M` signatories:

```
// for m-n multisignature scheme
signatories: [PublicKey];  // M public keys total
useKeys:     ushort = 1;   // N
```

#### Permissions

Each account has certain permissions:

```
permissions: [UserPermission]; 

union UserPermission {UserPermissionRoot, UserPermissionDomain, UserPermissionAsset}

table UserPermissionRoot {
  domain_add:           bool;  // ability to add new domain
  domain_remove:        bool;  // ability to remove existing domain
  peer_add:             bool;  // ability to add new peer
  peer_remove:          bool;  // ability to remove existing peer
  user_add:             bool;  // adility to create new user account
  user_remove:          bool;  // ability to remove user account
  user_give_permission: bool;  // ability to give permissions to user globally
}

table UserPermissionDomain {
  // identify domain:
  domain_name:  string (key, required);  // sorted
  ledger_name:  string (required);

  user_give_permission: bool;  // ability to give permissions to user in this domain
  user_add:             bool;  // ability to add existing user to domain
  user_remove:          bool;  // ability to remove existing user from domain
}

table UserPermissionAsset {
  // identify asset by its primary key:
  asset_name:  string (key, required); // sorted
  domain_name: string (required);
  ledger_name: string (required);

  transfer: bool;  // ability to transfer an asset
  add:      bool;  // ability to add some amount to account 
  remove:   bool;  // ability to remove some amount from account
  create:   bool;  // ability to create new asset
}
```

It is needed for high granularity: `root` is able to give permissions *per asset*, *per domain* and *per system*.

`root` is also an account, as well as `domain root`.