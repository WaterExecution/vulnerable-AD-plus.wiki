# Initial Access
## Anonymous LDAP query
### Getting naming contexts
```bash
ldapsearch -h 10.10.10.100 -x -s base namingcontexts
```
```bash
# extended LDIF
#
# LDAPv3
# base <> (default) with scope baseObject
# filter: (objectclass=*)
# requesting: namingcontexts 
#
#
dn:
namingcontexts: DC=change,DC=me
namingcontexts: CN=Configuration,DC=change,DC=me
namingcontexts: CN=Schema,CN=Configuration,DC=change,DC=me

namingcontexts: DC=DomainDnsZones,DC=change,DC=me
namingcontexts: DC=ForestDnsZones,DC=change,DC=me

# search result
search: 2
result: 0 Success

# numResponses: 2
# numEntries: 1

```
## Password in AD User comment
```bash
ldapsearch -h 10.10.10.100 -x -b "DC=change,DC=me" | grep -i description
```
Output:
``` bash
...
description: New user generated password: =W{Z5FM
description: Company default password(Reset ASAP)
...
```
```bash
ldapsearch -h 10.10.10.100 -x -b "DC=change,DC=me" | grep -i "description: New" -A 23
```
Output:
```
description: New user generated password: i+7UKY;
...
sAMAccountName: jessika.luella
```