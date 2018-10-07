# Code Coverage
We are using [coverage](https://coverage.readthedocs.io) for measuring the percentage of code covered by the written test cases.

## To install coverage

`pip install coverage`

## To run coverage
`coverage run --source='.' manage.py test`

## To display coverage report on command line
`coverage report`

## To generathe coverage report using hmtl
`coverage html`

This will generate **htmlcov** folder in the current directory which contains the source files for the coverage report