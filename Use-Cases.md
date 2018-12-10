This page contains common use cases for 3 types of hooks provided by this
plugin, outlined below.

# Pre Receive Hooks

Common cases are to use this type of hook to reject commit basing on set of
rules or to get immediate feedback on `git push` command.

Validation rules should be enforced by third-party tool like:

* test runners (junit, go test, phpunit, ...);
* linters (phpmd, golint, gometalinter, eslint, findbugs, ...);
* issue tracker linkers (e.g. to link commit with JIRA Issue);
* any shell script commit checkers to enforce commit message style;

Pre Receive Hook can submit pushed commits to the build server and reply
back with URL of build status page so user will get immediate feedback on
his pushed changes.

# Async Post Receive Hook

This type of hook can not be used to reject commits or to get feedback to
user due Bitbucket API limitations.

Therefore, this type of hook is only useful in specific scenarios when action
results can be hidden from user.

For example Post Receive Hook can be used to mirror changes to the backup
server or to send notification to Slack.

# Merge Check

This type of hook is useful in validation of changes in Pull Requests.

It can be used in the same manner as Pre Receive Hook to validate commits
against various linters or run tests to avoid merging changes that does not
match code quality requirements.
