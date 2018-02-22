This script will echo all data that available to the hook back to the user on git push. Useful for debugging.

### Script

Place following script under the the `<stash-home-dir>/external-hooks/test` path:

```
#!/bin/bash

(
        echo "Script name: $0"
        echo "Positional arguments: ${@}"
        echo "STASH_USER_NAME: $STASH_USER_NAME"
        echo "STASH_USER_EMAIL: $STASH_USER_EMAIL"
        echo "STASH_REPO_NAME: $STASH_REPO_NAME"
        echo "STASH_IS_ADMIN: $STASH_IS_ADMIN"
        while read from_ref to_ref ref_name; do
                echo "Ref update:"
                echo " Old value: $from_ref"
                echo " New value: $to_ref"
                echo " Ref name:  $ref_name"
                echo " Diff:"
                git show $from_ref..$to_ref | sed 's/^/  /'
        done
) | tee -a /tmp/external-hooks-test.log

exit 1
```

### Configuration

**Type**: Pre Receive (note: when specifying as post-receive hook it's not possible to see any output)  
**Executable**: `test`  
**Safe mode**: [v]  
**Positional arguments**:

1. Any number of test arguments.
2. ...

After this actions are done, you should able to see that hook is working:
![Result](https://f.cloud.github.com/assets/674812/2418620/5899a58a-ab48-11e3-9deb-4054c917a263.png)
