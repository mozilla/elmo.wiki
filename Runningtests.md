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

Running individual test cases or individual tests
-------------------------------------------------

When doing test-driven development it helps to be able to run individual tests over and over. Here's how with nosetests (which finds the tests for Django to run)

```
# Run a specific file
./manage.py test tinder.tests

# Run a specific test case class
./manage.py test tinder.tests:ViewsTestCase

# Run a specific test method in a test case
./manage.py test tinder.tests:ViewsTestCase.test_showlog
```

Coverage testing
----------------

To check [code coverage](http://en.wikipedia.org/wiki/Code_coverage) you first of all need to have [Ned Batchalder's wonderful coverage module](http://nedbatchelder.com/code/coverage/) installed. Then, to test coverage on two apps it might look like this:

```
$ ./manage.py test --with-coverage --cover-package="homepage,shipping" --cover-html
```

That will give you a summary of the coverage which you can open in Firefox like this:

```
$ open cover/index.html
```

