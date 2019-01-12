# LDAP Authenticator
This deployment uses the LDAP Authenticator to authenticate users through our university's LDAP. Due to the need to access the _OUs_ the user belongs to, we needed to modify the `ldapauthenticator.py` and replace the default one with it.

The _OUs_ are present in the `bind_dn_template` and the bind template of the current user is saved in the `userdn` variable. To be able to access `userdn` in the `config.yml` we save it in an environment variable with the name of the current user.

This is done as follows:
```python
# If the user is authenticated, the username is returned
# Before returning the username, the environment variable is set
os.environ[username] = userdn
return username
```
The edited code can be examined in the [ldapauthenticator.py](https://github.com/AnotherCodeArtist/KuberHub/blob/master/ldapauthenticator.py#L378).

An environment variable would look like this (name of the variable equals the value): _'username' = IMA16_
