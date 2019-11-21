# Testing

## Unit testing

Scripts embedded within this pipeline can be tested with `pytest`. Go within the tests sub-directory and run:

```{sh}
make all-unit-tests
```

# Scripts sanlity testing

Separate tests can be run on each script with:

```{sh}
make config-tests
make design-tests
make aggregation-tests
```

## Smoke testing

The smoke tests are used for continuous integration, just go within the tests sub-directory and run:

```{sh}
make conda-tests
make ci-tests
```

## CI

Continuous integration is available. See the "Actions" tab on Github.