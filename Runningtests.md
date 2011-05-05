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
TEST_RUNNER = 'django.test.simple.DjangoTestSuiteRunner'
```

The reason we change the ``TEST_RUNNER`` to plain old Django is because elmo uses a subclassed test runner called ``test_utils.runner.RadicalTestSuiteRunner`` which is specifically for MySQL so it can't be used when using ``sqlite3``.