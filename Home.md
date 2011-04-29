Stas says this is good practice to get patches reviewed in bugzilla and then the comments addressed and the commit message fixed:

```bash
git flow feature start 600000-install-docs
# ...write code...
git commit
git show HEAD > patch.diff
# ...attach the patch on bugzilla and get review...

# ...address reviewer's comments...
git commit 
git show HEAD > patch.diff
# ...rinse and repeat...
```

Once you get r+, you will want to:

- change the commit message,
- rebase (and squash changesets),
- merge onto develop.

The final commit message should include:

- the bug number
- short summary of the changes made on the feature branch
- reviews (e.g. r=stas)
- (optional) longer description separated by a blank line.

Example:

> Bug 600000 - Add installation instructions, r=stas

How you proceed depends on whether your feature branch has only one changeset, or more.

A single changeset on the feature branch
----------------------------------------

```bash
# ...change its message in line with the convention above...
git commit --amend

# ...rebase...
git flow feature rebase 600000-install-docs

# ...you're now ready to merge onto develop...
git flow feature finish 600000-install-docs

# ...(you can combine two previous commands)...
# git flow feature finish -r 600000-install-docs
```

Multiple changesets on the feature branch
-----------------------------------------

```bash
# rebase and squash all changesets into a single one...
git flow feature rebase -i 600000-install-docs

# ...leave the first commit as 'pick', and 'squash' all others...

#       pick dd9511f Add the INSTALL file
#       squash bb0fc6e Add the pip/virtualenv step
#       squash 64a4f42 Add the third installation step, as per Bob's suggestion
#       squash 84d7d82 Specify Python version, as per Joe's review
#       squash b377ca6 Add the env creation step

# ...you're now ready to merge onto develop
git flow feature finish 600000-install-docs
```


Thanks to this workflow,

- while you are working on the patch, you see the whole history of your changes on the feature branch,
- but you merge a single commit onto develop branch, so you don't pollute the log with the automatic merge changesets.