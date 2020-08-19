# Testing

Testing is available in manual installation only. Clone the github repository to have access to the testing suite.

## Unit testing

Scripts embedded within this pipeline can be tested with `make` and `pytest`.

```{sh}
make all-unit-tests
```

## Smoke testing

The smoke tests are used for continuous integration, just run:

```{sh}
make conda-tests                    # To test conda installer
make test-conda-report.html         # To test pipeline
make test-singularity-report.html   # To test pipeline within singularity
```

## CI

Continuous integration is available. See the "Actions" tab on Github.
