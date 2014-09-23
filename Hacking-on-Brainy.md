## Setting up a Dev Environment

First, create a fork of Brainy. Once you've forked it, clone the fork:

```bash
# Clone the repository
git clone git@github.com:yourusername/brainy.git
# Enter the repository that you just cloned
cd brainy
# Install Brainy's dependencies
composer install
```


### Running the Tests

Once you have cloned the project, simply run the following to execute the unit tests:

```bash
make test  # Runs the unit tests
make test-hhvm  # Runs the unit tests under HHVM
```

A `phpunit.xml` file is provided to ensure a consistent test environment exists. Please file an issue if you find issues running the tests.


### Updating the Documentation

The docs will be updated periodically with each release, however it may be useful to have a local copy of the current PHPDoc. First, make sure you have PHPDoc installed. You can do this by running the following:

```bash
composer install
```

To build the docs, run the following:

```bash
make docs
```

If you need to update `gh-pages` with the latest docs, run this command instead:

```bash
make docs-branch
```

Instructions will be provided after the scripts have run.


## Contribution Guidelines

See the [contribution guidelines](/box/brainy/blob/master/CONTRIBUTING.md) file to find out how to prepare contributions back to Brainy.
