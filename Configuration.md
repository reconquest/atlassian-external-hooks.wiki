After installation you should see two entries available on the Workflow/Hooks
page in the repository configuration management.

![Pre and Post Hooks](https://i.imgur.com/tIqOecb.png)

And one entry available on the Pull Requests/Merge checks

![Merge Check Hook](https://i.imgur.com/3UjLYxB.png)

Pre- and post-receive hooks here are not differs much, but keep in mind, that
any output produced by post-receive hook **will be silently ignored**. If you
want to keep output of post-receive hook, redirect it to the file on server
(see examples below).

**NOTE**: User that pushes changes to repository receives output of a hook only if
hook exited with non-zero exit code.

MergeCheck- hook runs every time when somebody visits a pull request page, if
hook exists with non-zero exit code user will be not able to merge pull request
and will see a message from external hook that served check.

![Merge Check Hooks Message](https://i.imgur.com/B3BOSVw.png)

Let's see how to configure pre-receive hook.

![Configuration window](https://cloud.githubusercontent.com/assets/674812/4507894/b973781e-4b10-11e4-9a58-bacd85391eab.png)

**Executable** must be either:
* absolute path to file with exec flag is set on the server where Stash is located;
* (only with _safe mode_ on) relative to <stash-home-dir>/external-hooks/;

**Executable** can be set only by Stash system administrator for the security purposes. However, ordinary Stash users can set executable relative to safe dir if safe mode is enabled.

**Safe mode** can be used by non-privileged users for specifying as executable any script that sysadmin will create in `<stash-home-dir>/external-hooks/` directory. It's highly recommended to use that way of configuring because it will take away burden of configuring each repository manually by sysadmin.

**Positional arguments** will be passed to the selected executable as is, one per line. Arguments should be specified _without_ any quotes.

Specified executable will be launched from git repository dir, so any git commands can be used in the hook script.

Also, there are number of environment variables, that will be passed to executable:
* `STASH_USER_NAME` --- name of the user that invokes a push;
* `STASH_USER_EMAIL` --- e-mail of that user;
* `STASH_REPO_NAME` --- repository name, without `.git` part;
* `STASH_IS_ADMIN` --- either "true" or "false", when user either is repo admin or not.
* `STASH_IS_WRITE` --- either "true" or "false", when user either has
    permissions to write or not.
* `STASH_IS_DIRECT_ADMIN` --- either "true" or "false", when user either granted repo admin permissions or not.
* `STASH_IS_DIRECT_WRITE` --- either "true" or "false", when user either has
    granted permissions to write or not.
* `STASH_REPO_IS_FORK` --- either "true" or "false", when repo either 
    is a fork or not.
* `STASH_PROJECT_NAME` --- human-readable name of the project repository belongs to;
* `STASH_PROJECT_KEY` --- project key for the repository;
* `STASH_BASE_URL` --- base URL where Stash instance is hosted;
* `STASH_REPO_CLONE_SSH` --- SSH URL which can be used for cloning repo;
* `STASH_REPO_CLONE_HTTP` --- same, but for HTTP;
