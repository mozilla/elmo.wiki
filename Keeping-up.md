Submodules
-----------

elmo relies on [multiple sub modules](https://github.com/mozilla/playdoh-lib). To keep them up to date in your local clone run this:

```bash
git submodule foreach --recursive git submodule update --init
```

This will make sure you're running, amongst other things, the right version of Django. 

