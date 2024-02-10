The purpose of this page is to gather up git commands/knowledge/useful links.

# Transferring Commits between repositories
While you can make a diff of changes and drop it into the other repository, it is entirely possible to preserve the individual commits, original authors, and thus have a cleaner history to debug.

1. Make the patch

Command: ```git format-patch \<hash1>..\<hash2> --stdout > file.patch```
- hash1 is the parent of the oldest commit we want to take
- hash2 is the newest commit we want
- this can also take single commits, branches, or whatever your favorite way is to specify commit ranges

For example, given the following git history in GRRBase:
```
* e26245b (HEAD -> main, origin/main, origin/HEAD) Add high frequency odometry (#27)
* f510f13 Add SysId Chracterization to SwerveBase (#26)
* c9253e4 Visualize autos (#25)
* de6e06e Rewrite dashboard NT client, Integrate Choreo into dashboard auto selection, and dashboard cleanup (#22)
* b5f14f8 Add overload to apply PID(F)Config to SparkPIDControllerConfig (#21)
* 85c4fee Add swerve documentation (#20)
* e3c1ed1 Update README (#18)
* 104c1dc Add REV config cloning (#17)
```
If we want everything from \'Add swerve documentation\' and newer run: git format-patch e3c1ed1..HEAD --stdout > test.patch
1. Add a repository as a separate remote origin \n
    While not technically necessary, if you run into any merge conflicts, git will not be able to generate the nice merge conflict resolution unless you let your destination have a pointer to the repository that sourced the change.
    1. Grab the url of the source repository i.e. https://github.com/Greater-Rochester-Robotics/GRRBase
    1. Choose a unique name to refer to your repository i.e. GRRBase-origin
    1. Add the second remote: ``` git remote add <origin name> <origin-url> ```
    1. Fetch the remote: ```git fetch <origin name>```
    1. Optionally, check that the remotes exit: ```git remote show```

1. Apply the patch to the source repository

    Command: ```git am <patchname> --ignore-space-change -ignore-whitespace --3way```

    This will replay the commits one at a time and allow you to solve merge conflicts the same way as with a regular merge or rebase. The two settings to ignore space changes can be removed if you really want all the fixes. However white space changes often cause unnecessary merge conflicts. Run your linter as a separate new commit to keep any style changes separate from functional code commits. --3way tells git what kind of resolution it will try when there are merge conflicts.


