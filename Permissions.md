# Permission
I think Iroha should have permission function.

## Domain
Domain is like Unix user group
```
┌---------------- Iroha -------------------┐
|              o Root                      |
|┌-- default -┐┌-- Domain1 -┐┌-- Domain2 -┐|
||   o user   ||   o root   ||   o root   ||
||   o user   ||   o user   ||   o user   ||
|| ┌ Asset1 ┐ || ┌ Asset1 ┐ || ┌ Asset1 ┐ ||
|| |        | || |        | || |        | ||
|| └--------┘ || └--------┘ || └--------┘ ||
|└------------┘└------------┘└------------┘|
└------------------------------------------┘
```
Iroha has more than one Iroha-root.
Iroha-root has all parmission for iroha-ledger (Add peer, Add user)

Only Iroha-root can create new domain firstly.
domain has more than one domain-root.
Iroha-root has all parmission for own domain (Add asset, Add user)
basically, user cannot access other domain.

Only Iroha-root can create new user firstly.
User created belongs default domain.

## Action(Iroha root)
- Add/Remove user
- Add/Remove domain
- Add/Remove peer
- Grant user

## Action(Domain root)
- Add/Remove user
- Invite user from other domain
- Grant user
- Add/Remove asset
- Read/Update asset
- Execute smart contract

## Action (Ordinary user)
- Read/Update asset