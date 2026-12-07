# SSH notes

1. [Create Passwordless Login](#create-passwordless login)

## Create Passwrodless Login

in order to have password less login, simply copy the ```SOURCE_PC``` public key for ssh to the ```TARGET_PC```

### Linux:
in linux it lives in ```.ssh/authorized_keys```

### WIndows
For windows PC on the target machine, ssh results into a admin session, so the authorized keys file is a different location then linux
#### New location:
```
C:\ProgramData\ssh\administrators_authorized_keys
```
