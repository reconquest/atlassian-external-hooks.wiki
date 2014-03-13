### About
This plugins gives to repository administrator an opportunity to add pre- or post-receive hook without writting it in Java. Moreover, any existing hook can be easily migrated to be used with Stash.

Using this plugin it is possible to use as hook any binary or executable script (i.e. written in bash).

### Configuration
After installation you should see two entries available on the Settings/Hooks page in the repository configuration managment.

![Two entries](https://f.cloud.github.com/assets/674812/2409154/01fbc004-aaa9-11e3-904a-50ba310c3dfa.png)

Pre- and post-receive hooks here are not differs much, but keep in mind, that any output produced by post-receive hook **will be silently ignored**. If you want to keep output of post-receive hook, redirect it to the file on server (see examples below).

Let's see how to configure pre-receive hook.

![Configuration window](https://f.cloud.github.com/assets/674812/2409329/b5d9a46c-aaac-11e3-9f94-72e0a61d0d24.png)

Executable must be absolute path to file with exec flag is set on the server where Stash is located.

TBD