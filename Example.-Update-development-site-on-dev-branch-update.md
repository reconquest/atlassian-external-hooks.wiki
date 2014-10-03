To make this hook work you need to add ssh public key of the Stash system user to the target site server.

Then, you should clone source repo to the site server (e.g., in directory `/srv/http/my_cool_site`), checkout dev branch and run site from that directory.

### Script

```
#!/bin/sh

ssh "$1@$2" "cd $3 && git pull --rebase"
```

Place following script under the the `<stash-home-dir>/external-hooks/deploy` path:

**Type**: Post Receive  
**Executable**: `deploy`  
**Safe mode**: [v]  
**Positional arguments**:

1. Username on remote server.
2. Server for deploy.
3. Directory on the target server deploy to.