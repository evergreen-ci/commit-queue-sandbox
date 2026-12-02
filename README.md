<!-- Shrek -->
# commit-queue-playground

Repository here to experiment with the commit queue or whatever else.

## Testing

# Run tests with pytest.
DEVPROD-45636 mq2-2

```
$ pip install -r requirements.txt
$ pytestme please
```

## need a later commit to put a tag on
DEVPROD-45636 mq2-3

To get code coverage information, use the --cov flag
DEVPROD-45636 mq2-4

```
$ pip install -r requirements.txt
$ pytest --cov=src --cov-report=html
```

This will generate an html coverage report in `htmlcov/` directory.
This should also cause any variant that has README in its path list to run.
DEVPROD-45636 mq2-5


a
