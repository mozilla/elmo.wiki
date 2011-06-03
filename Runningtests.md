Different settings
------------------

To run tests with different settings that normal you need to override the ``--settings`` option like this for example:

```bash
./manage.py test --settings=settings.local_test homepage
```

Remember, Django always makes sure tests are run with ``DEBUG=False`` so that's something you can't change in your local test settings file. Here's a suggestion for what you can put in your ``settings/local_test.py`` file:

```python
from settings import *
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': ':memory:',
    },
}
TEST_RUNNER = 'django_nose.NoseTestSuiteRunner'
```

The reason we change the ``TEST_RUNNER`` to the standard ``django_nose`` test runner is because the base test runner, called ``test_utils.runner.RadicalTestSuiteRunner``, is specifically for MySQL so it can't be used when using ``sqlite3``.

Coverage testing
----------------

To check [code coverage](http://en.wikipedia.org/wiki/Code_coverage) you first of all need to have [Ned Batchalder's wonderful coverage module](http://nedbatchelder.com/code/coverage/) installed. Then, to test coverage on two apps it might look like this:

```
$ /manage.py test --with-coverage --cover-package="homepage,shipping" --cover-html --cover-html-dir=coverage homepage shipping
```

That will give you a summary of the coverage which you can open in Firefox like this:

```
$ open coverage/index.html
```

