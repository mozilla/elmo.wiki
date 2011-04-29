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

# ...once you get r+, squash all commits into a single one
git flow feature rebase -i 600000-install-docs
# ...leave the first commit as 'pick'...
# ...and 'squash' all other commits...
#       pick dd9511f Add the INSTALL file                                               
#       squash bb0fc6e Add the pip/virtualenv step                                      
#       squash 64a4f42 Add the third installation step, as per Bob's suggestion         
#       squash 84d7d82 Specify Python version, as per Joe's review                      
#       squash b377ca6 Add the env creation step 
# ...edit the commit message for the rebased changeset to include:
#     - the bug number
#     - short summary of the changes made on the feature branch
#     - reviews (e.g. r=stas)
#     - (optional) longer description separated by a blank line.
#     Example:
#       Bug 600000 - Add installation intructions, r=stas

# ...you're now ready to merge onto develop
git flow feature finish 600000-install-docs
```


Thanks to this workflow,

- while you are working on the patch, you see the whole history of your changes on the feature branch,
- but you merge a single commit onto develop branch, so you don't pollute the log with the automatic merge changesets.