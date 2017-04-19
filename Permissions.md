# Permission
There are many use cases for handling permissions, so Iroha should have the notion of permissions, similar to unix.

## Domain
Domain is like Unix user group
```
┏━━━━━━━━━━━━━━━━━ Iroha ━━━━━━━━━━━━━━━━━━┓
┃                 # Root                   ┃
┃┏━━ default ━┓┏━ MyDomain ━┓┏ NaoDomain ━┓┃
┃┃   o user   ┃┃   # root   ┃┃   # root   ┃┃
┃┃   o user   ┃┃   o mizuki ┃┃   o nao    ┃┃
┃┃ ┏ Asset1 ┓ ┃┃ ┏ MzCoin ┓ ┃┃ ┏ NaCoin ┓ ┃┃
┃┃ ┃  value ┃ ┃┃ ┃  value ┃ ┃┃ ┃  value ┃ ┃┃
┃┃ ┗━━━━━━━━┛ ┃┃ ┗━━━━━━━━┛ ┃┃ ┗━━━━━━━━┛ ┃┃
┃┗━━━━━━━━━━━━┛┗━━━━━━━━━━━━┛┗━━━━━━━━━━━━┛┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```
Iroha contains more than one Iroha-root.
Iroha-root has all permission for iroha-ledger (Peer management, Account management, Domain management)
Only Iroha-root can create new domain firstly.  
User created by Iroha-root will be in default domain basically.

domain contains more than one domain-root.  
domain-root has all permission for own domain (Account that in own domain management, Asset management)  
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
- Query/Command Asset

## Action (Ordinary user)
- Query/Command asset