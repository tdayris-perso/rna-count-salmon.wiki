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
make conda-tests                    # To test conda installer
make test-conda-report.html         # To test pipeline
make test-no-gtf-report.html        # To test pipeline withour GTF
make test-singularity-report.html   # To test pipeline within singularity
```

## CI

Continuous integration is available. See the "Actions" tab on Github.
