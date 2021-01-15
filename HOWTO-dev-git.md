# HOWTO: git usage and references

### Index

- [Clone a repo](HOWTO-dev-git#basics-clone-a-repo)
- [Pull a new, remote branch](HOWTO-dev-git#basics-pull-a-new-remote-branch-non-existing-locally) (non-existing locally)
- [Stage everything & commit](HOWTO-dev-git#basics-stage-everything--commit)
- [Create & push to remote tracking branches](HOWTO-dev-git#basics-create--push-to-remote-tracking-branches)
- [Push your commits to the correct origin](HOWTO-dev-git#basics-push-your-commits-to-the-correct-origin)
- [Changing branch during edits or during merge conflicts](HOWTO-dev-git#basics-changing-branch-during-edits-or-during-merge-conflicts-stashing-changes) ("stashing" changes)
- [Git Diff among different branches](HOWTO-dev-git#Git-Diff-among-different-branches)
- [Restore files from different branches](HOWTO-dev-git#basics-restore-files-from-different-branches)
- [Cherry-picking some commits from a remote "sandbox" repo](HOWTO-dev-git#basics-cherry-picking-some-commits-from-a-remote-sandbox-repo)
- [Overwrite master branch with another containing a new reference implementation](HOWTO-dev-git#advanced-overwrite-master-branch-with-another-containing-a-new-reference-implementation)
- [Delete a local or remote branch](HOWTO-dev-git#dangerous-delete-a-local-or-remote-branch-destructive) (**DESTRUCTIVE!**)
- [Reset local changes in case of a wrong, unsuccessful merge or other mistakes](HOWTO-dev-git#dangerous-reset-local-changes-in-case-of-a-wrong-unsuccessful-merge-or-other-mistakes)
- [Remove or cut-off git revision history](HOWTO-dev-git#exotic-remove-or-cut-off-git-revision-history-destructive) (**DESTRUCTIVE!**)


### References

We won't go through all the basics here. so, point your browsers to:

- [Git Ready](http://gitready.com/)
- [Learn enough Git to be dangerous](http://www.learnenough.com/git-tutorial)
- [How to undo almost anything in Git](https://github.com/blog/2019-how-to-undo-almost-anything-with-git)



### When in doubt...

...Take a look at the git manual with a simple:

```bash
$> man git <git_command>
```

...Where `<git_command>` is the command for which you're seeking more info.
For instance, `clone`, `remote`, `push`, `branch`, `merge` or whatever.


---


### _BASICS:_ Clone a repo

This will create a local copy of the remote repo, already linked to the correct remote
origin in `<https_github_url>`:

```bash
$> git clone <https_github_url>
```


***


### _BASICS:_ Pull a new, remote branch (non-existing locally)

To create a new _local branch_ based upon an already existing _remote branch_, first get the updated list of branches from the `origin`, using `fetch`. Then list the branch names with `branch -a` and, finally, switch to the new local branch via `checkout`:

```bash
$> git fetch origin
$> git branch -v -a
$> git checkout -b <local_branch_name> origin/<remote_branch_name>
```


***


### _BASICS:_ Stage everything & commit

To add everything to staging area (before commit):

```bash
$> git add .
$> git commit -m <my_awesome_but_meaningful_message>
```


***


### _BASICS:_ create & push to _remote_ _tracking_ branches

Either the branch already exists (let's say, case **B**) or it has to be created by a `push` (case **A**).


#### Case A: creating a local branch & pushing to a _new_ _remote_ branch

1.1 Create a local branch to a non-yet existing _remote_ branch:

```bash
$> git checkout -b <feature_or_branch_name>
```

 _[...​edits + commit​...]_

1.2. Push using the _upstream_ parameter, to set the default for the remote `push` location:

```bash
$> git push -u origin f_name
```

1.3. However when you push some branch for the first time. You need to associate between your local branch and the one at `origin` like this:

```bash
$> git branch --set-upstream my_branch origin/my_branch
```


#### Case B: pushing to an _existing_ _remote_ branch

2. whenever a remote branch already exists, simply do a:

```bash
$> git branch --track f_name origin/f_name
```


***


### _BASICS:_ Push your commits to the correct origin

Assuming we have a remote origin `origin`, to push the `master` branch onto the remote server, simply do a:

```bash
$> git push -u origin master
```


***


### _BASICS:_ Changing branch during edits or during merge conflicts (_"stashing"_ changes)

Unresolvable merge conflicts? Someone asked you to edit that file on another branch while you're in the middle of your work on the current branch and you simply cannot commit the current changes due to [_insert whatever reason you got_]? Just _stash away_ your changes and restore (or delete them) later on!

For ref.: [stashing your changes](http://gitready.com/beginner/2009/01/10/stashing-your-changes.html)

To stash all the pending changes, just `add` them to the staging area and invoke `stash`:

```bash
$> git add .
$> git stash
```

When the changes are stashed away, you can change branch (via `checkout`), delete the messed-up branch with the stashed changes if it's the case, or do anything else on another branch.

The stash can be restored later on with a simple `git stash apply`.

To enlist all the stored stashes, use `git stash list`.

To erase just a single stash, use `git stash drop <stash_id>`.

To clear all the stash area, use `git stash clear`.


***


### _BASICS:_ Git Diff among different branches

Use `git diff` to compare differences from the current branch and another (e.g: "feature-whatever"):

```bash
$> git diff feature-whatever
```

To list the changes between 2 different branches (e.g.: "master" & "staging"):

```bash
$> git diff master..staging
```

To list only the file names that have changed between current branch and another one (e.g. "staging"):

```bash
$> git diff --name-status staging
```


***


### _BASICS:_ Restore files from different branches

To restore a specific file from another branch (e.g. "my-awesome-feature"):

```bash
$> git checkout my-awesome-feature -- <file_path_1> <file_path_2> <file_path_3> <...file_path_N>
```

Wildchars like `*` or `?` are supported in file paths.


***


### _BASICS:_ Cherry-picking some commits from a remote "sandbox" repo

Retrieve all the latest updates first:

```bash
$> git pull
```

Assuming we have a remote origin `origin/sandbox`, if a local `sandbox` branch is missing, create it with:

```bash
$> git branch --track sandbox origin/sandbox
```

Display all existing branches (both local and _remote_):

```bash
$> git branch -a
```

Install the _TIG_ Git front-end for Linux if missing ("TIG" stands for "**T**ext-mode **I**nterface for **G**it"), which provides also a convenient UI for cherry-picking of individual commits:

On OpenSuse:

```bash
$> sudo zypper install tig
```

On Ubuntu/Debian:

```bash
$> sudo apt-get i tig
```

Launch `tig` specifying the remote repo to be displayed:

```bash
$> tig origin/sandbox
```

The UI works similarly to `less`, support `h` for "help" and `q` for "quit". Select and highlight the desired commit and press "C" (capital `C`) to create a new cherry-picked commit on the current (local) branch.
Exit with "q" and push the committed changes.


***


### _ADVANCED:_ overwrite `master` branch with another containing a new reference implementation

Assuming `master` and `new_implementation` are local branches already synchronized with their remote counterpart,
that no pending changes are staged, and that a possible backup branch (with a remote counterpart) has already been created for `master`, proceed like this:

```bash
$> git checkout new_implementation
$> git merge --strategy=ours master    # keep the content of this branch, but record a merge
$> git checkout master
$> git merge new_implementation        # fast-forward master up to the merge
```

If you want your history to be a little clearer, I'd recommend adding some information to the merge commit message to make it clear what you've done. Change the second command line to:

```bash
$> git merge --strategy=ours --no-commit master
$> git commit                             # add information to the template merge message
```

Then push the changes to remote.


***


### _DANGEROUS:_ Delete a local or remote branch (**DESTRUCTIVE!**)

To delete a _local_ branch

```bash
$> git branch -d the_local_branch
```

Use -D, instead of `-d` to _force_ delete the local branch in case of errors.

To remove a _remote_ branch (if you know what you are doing!):
For git v. 1.5+

```bash
$> git push origin :remote_branch_name
```

For git v. 1.7+

```bash
$> git push origin --delete remote_branch_name
```


***


### _DANGEROUS:_ reset local changes in case of a wrong, unsuccessful merge or other mistakes

**Do not use this** in case of any "rightful" merge that has resulted in merge conflicts.
Use this only when the remote origin has been `rebase`d due to history editing.

```bash
    # Reset local changes:
$> git reset --hard

    # Force a rebase while pulling:
$> git pull --rebase
```


***


### _EXOTIC:_ Remove or cut-off git revision history (**DESTRUCTIVE!**)

This procedure is useful when creating external teams repo, based upon an existing
branch of the main source tree.

Assuming we have this commit history tree:

    A <-- B <-- C <-- D <-- E <-- F (HEAD)

Now, suppose we want to "rebase" the commit history to commit "D", setting it as new "root" of the commit tree, while completely pruning the rest.
The best thing to do, is to create a temp, orphan branch with the contents of the commit, merging it to master, and then clean out everything.

```bash
   # Create a new branch with D's content:
   # (Checkout to the status of the git repo at commit <D-sha1>; creating a branch named "temp")
$> git checkout --orphan temp <D-sha1>

   # Create a new commit that is to be the new root commit
$> git commit -m "new root commit due to rebase and cleanup"

   # Rebase the part of history from <D-sha1> & everything else onto the temp branch:
$> git rebase --onto temp <D-sha1> master

   # Rebase will checkout automatically to "master" with the above command; we can clean up dead branch:
$> git branch -d temp

   # To keep up the repo in good shape:
$> git prune --progress       # delete all the objects w/o references
$> git gc --aggressive        # aggressively collect garbage; may take a lot of time on large repos

   # Force push the changes to the remote origin: (WARNING: this is destructive and will erase remote history)
$> git push -f
```

Alternatively to the previous `prune` and `gc` commands, to erase and clean-up the latests log entries, you can issue also the following

```bash
   # Remove PERMANENTLY from the log history everything up until now:
$> git reflog expire --expire=now --all
$> git gc --prune=now
```


---
