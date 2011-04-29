Stas says this is good practice to get patches reviewed in bugzilla and then the comments addressed and the commit message fixed:

```bash
git commit
git show HEAD > patch.diff
# get review
git commit more
# when ready
git flow feature rebase -i <name>
git flow feature finish <name>
```