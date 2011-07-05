Clone the repository:

```bash
git clone --recursive git@github.com:mozilla/elmo.git
cd elmo
git checkout -b develop origin/develop
git submodule update --init --recursive
```

Create and set up the [virtual environment](http://www.virtualenv.org/en/latest/index.html):

```bash
virtualenv --no-site-packages ../env
source ../env/bin/activate
pip install -r requirements/compiled.txt -r requirements/prod.txt
```

Configure the settings:

```bash
cp settings/local.py-dist settings/local.py
vim settings/local.py
```

Sync the database:

Sadly, because of a (bug in nashvegas)[https://github.com/paltman/nashvegas/issues/26] you can't use nashvegas to create the database from scratch. Instead you have to use `syncdb` and seed forward to the last migration script. So, if this is the first time you need to find out what the highest number is inside `./migrations/`. E.g. 0003. 

```bash
./manage.py syncdb --noinput
./manage.py upgradedb --seed 0003 -p migrations
```

If you already have a database you can use the regular `upgradedb` command which is:

```bash
./manage.py upgradedb --execute -p migrations
```
...which is the same as running

```bash
./scripts/update_site.py -e dev
```

> **Note:** the `update_site.py` script will run the database migrations, which also include the initial DB schema.  There's no need to run `syncdb` separately.

Run the dev server:

```bash
./manage.py runserver
```