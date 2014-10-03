### Script

Place following script under the the `<stash-home-dir>/external-hooks/mirror-github` path:

```
#!/bin/sh

exec git push --mirror "git@github.com:$1/$2"
```

### Configuration

**Type**: Post Receive  
**Executable**: `mirror-github`  
**Safe mode**: [v]  
**Positional arguments**:

1. Username on github.com.
2. Repo to mirror to.