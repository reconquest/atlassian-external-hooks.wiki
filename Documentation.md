**Note: Plugin versions below 1.3-1 are exposed to serious security issue that allow any legal user of installed Stash instance to get access to any hosted repo. Please update to the newest version as soon as possible.**

1.3 and above versions including 1.3-1 **are not affected** to this issue.

* * *

### About
This plugin gives to repository administrator an opportunity to add pre- or post-receive hook without writting it in Java. Moreover, any existing hook can be easily migrated to be used with Stash.

With plugin it is possible to use as hook any binary or executable script (i.e. written in bash).

### Configuration
After installation you should see two entries available on the Settings/Hooks page in the repository configuration managment.

![Two entries](https://f.cloud.github.com/assets/674812/2409154/01fbc004-aaa9-11e3-904a-50ba310c3dfa.png)

Pre- and post-receive hooks here are not differs much, but keep in mind, that any output produced by post-receive hook **will be silently ignored**. If you want to keep output of post-receive hook, redirect it to the file on server (see examples below).

Let's see how to configure pre-receive hook.

![Configuration window](https://f.cloud.github.com/assets/674812/2409329/b5d9a46c-aaac-11e3-9f94-72e0a61d0d24.png)

Executable must be absolute path to file with exec flag is set on the server where Stash is located.

Positional arguments will be passed as is, one per line.

Specified executable will be launched from git repository dir, so any git commands are available in hook script.

Also, there are number of environment variables, that will be passed to executable:
* `STASH_USER_NAME` --- name of the user that invokes a push;
* `STASH_USER_EMAIL` --- e-mail of that user;
* `STASH_REPO_NAME` --- repository name, without `.git` part;
* `STASH_IS_ADMIN` --- either "true" or "false", when user either is repo admin or not.

### Example scripts
#### Mirror to another git repo
To make this hook work you need to add ssh public key of the Stash system user to the target repo.

**Type**: Post-receive  
**Executable**: `git` (must be installed on the Stash server)  
**Positional arguments**:
```
push
--mirror
git@github.com:username/repo (any other repo path you want)
```

#### Simple script, that echoes available parameters

You need to create `/tmp/test-params.sh` file, located on the Stash server, which contains:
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
                git show $to_ref | sed 's/^/  /'
        done
) | tee -a /tmp/test-params.log
```

Do not forget to run `chmod +x /tmp/test-params.sh`.

**Type**: any  
**Executable**: `/tmp/test-params.sh`  
**Positional parameters**:
```
pre receive hook (for example)
```

After this actions are done, you should able to see that hook is working:
![Result](https://f.cloud.github.com/assets/674812/2418620/5899a58a-ab48-11e3-9deb-4054c917a263.png)

Note, that following output will be produced only when hook is installed as pre-receive. If hook is installed as post-receive hook only way to see it output is to look at `/tmp/test-params.log` file (see script).

#### Perform several checks at once

If you want to create a set of hooks, that can be vary on the different repos, you can use following approach.

You need to create `/tmp/test-several-hooks.sh` file, located on the Stash server, which contains:

```
#!/bin/bash

while [ $1 ]; do
        case $1 in
        hook-a)
                echo Executing hook A
                ;;
        hook-b)
                echo Executing hook B
                ;;
        esac
        
        shift
done
```

**Type**: any  
**Executable**: `/tmp/test-several-hooks.sh`  
**Positional parameters** (any user can specify his own subset of hooks to be applied):
```
hook-b
hook-a
```

#### Update development site on dev branch update
To make this hook work you need to add ssh public key of the Stash system user to the target site server.

Then, you should clone source repo to the site server (e.g., in directory `/srv/http/my_cool_site`), checkout dev branch and run site from that directory.

**Type**: Post-receive  
**Executable**: `ssh`  
**Positional arguments**:
```
username@devsite
cd /srv/http/my_cool_site && git pull
```