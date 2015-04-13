Clone the repository:

```bash
git clone --recursive https://github.com/mozilla/elmo.git
cd elmo
git checkout -b develop origin/develop
git submodule update --init --recursive
```

Create and set up the [virtual environment](http://www.virtualenv.org/en/latest/index.html):

```bash
virtualenv --no-site-packages env
source env/bin/activate
./vendor-local/lib/python/peep.py install -r requirements/dev.txt -r requirements/compiled.txt --target=vendor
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

Sync the database, then run South's migration process:

```bash
./manage.py syncdb --noinput
./manage.py migrate
```

If you already have a database you need to update it so it knows about South's migration system, so you want to run `migrate` with the ``--fake`` option, like this (you only need to do that once):

```bash
./manage.py migrate --fake
```
When you simply want to update your database and you already have set South up, simply run `migrate`:

```bash
./manage.py migrate
```
...which is the same as running:

```bash
./scripts/update_site.py -e dev
```

> **Note:** the `update_site.py` script will run the database migrations, which also include the initial DB schema.  There's no need to run `syncdb` separately.

Run the dev server:

```bash
./manage.py runserver
```