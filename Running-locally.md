Clone the repository:

```bash
git clone -b develop https://github.com/mozilla/elmo.git
cd elmo
```

Create and set up the [virtual environment](http://www.virtualenv.org/en/latest/index.html):

```bash
virtualenv env
source env/bin/activate
```

Configure the settings:

```bash
cp elmo/settings/local.py-dist elmo/settings/local.py
vim elmo/settings/local.py
```

If you have mercurial repositories from a10n, you want to set up:
```bash
cp elmo/settings/mounts_local.py-dist elmo/settings/mounts_local.py
vim elmo/settings/mounts_local.py
```

Setting up python dependencies, database migrations etc are done by:

```bash
./scripts/update_site.py
```

In the future, you can also use that command to update elmo and pull in new requirements to your local install.

If you already have a database you need to update it so it knows about South's migration system, so you want to run `migrate` with the ``--fake`` option, like this (you only need to do that once):

```bash
./manage.py migrate --fake
```
When you simply want to update your database and you already have set South up, simply run `migrate`:

```bash
./manage.py migrate
```

Run the dev server:

```bash
./manage.py runserver
```