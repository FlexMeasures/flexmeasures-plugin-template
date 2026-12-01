# CookieCutter templates for FlexMeasures plugins

This template helps you to rapidly get ready to add custom functionality to FlexMeasures, with a full-fledged Python package with

- Several Blueprints prepared to add functionality right away (e.g. for UI views, API endpoints, CLI commands)
- Professional coding practices (see below on conventions)

If you want something simpler, we describe a one-file approach [here](https://flexmeasures.readthedocs.io/latest/plugin/showcase.html).


## Usage

```
pip install cookiecutter
cookiecutter https://github.com/FlexMeasures/flexmeasures-plugin-template
```

This will ask you about your project name etc.

The result is a directory, which can be used as a starting point for a FlexMeasures plugin.

You are asked if you need one or more of three blueprints and sub-packages installed, "api", "ui" and "cli". These are the cornerstones of pluggable functionality in FlexMeasures plugins.
You can remove any of them later (remove the folder and also the blueprint initialization from `__init__.py`).

You are also asked if you want an example automation type (`automation`, default "n").
It adds an `automations` sub-package with an example data generator, registered in `__automation_types__`, so FlexMeasures can run it on a schedule.
The generated plugin's README explains how to create, trigger and run it.
FlexMeasures only loads a plugin that defines a Blueprint, so if you choose none of the three blueprints, the plugin gets an empty one.
The generated automation type requires FlexMeasures v1.2.0 or later (automation types from plugins arrived in v1.1.0, and the example uses `events_occurring_after` from v1.2.0), so with this option, `minimal_flexmeasures_version` defaults to `1.2.0`, and a lower value is refused.

For more info on FlexMeasures plugin development, see also [the FlexMeasures documentation on plugins](https://flexmeasures.readthedocs.io/latest/plugin/introduction.html).


## Conventions

We are using some opinionated conventions which stem from our work on FlexMeasures. You are free to ignore / delete or change them, of course.

- Code hygiene: We add flake8, black and mypy checks/corrections. We automate them using pre-commit.
- We keep a `requirements.txt` for extra dependencies (besides FlexMeasures). See the Makefile for some handy targets.


## Getting FlexMeasures to load your plugin

You have two options for FlexMeasures to recognize your plugin when starting (e.g. with `flexmeasures run` or any other command):

- point the config setting `FLEXMEASURES_PLUGINS` to the module folder (containing the `__init__.py` file). Both relative or absolute paths work.
- install your plugin as a Python package (e.g. `python setup.py install` or even `pip install <your_package>` in case you distribute it). For FlexMeasures to load it, the `FLEXMEASURES_PLUGINS` setting to add is the module name.

The first option (pointing to the directory) probably works best, especially for early development. You can set the version in `__init__.py`. 

We'll talk more about the second option in the next section. 

## Installing your plugin 

The second option from the section above (installation) requires some more attention.

First, `cd` into your new plugin directory.

And probably you want a virtual environment to keep installed dependencies in:

```
python3 -m venv venv-for-my-plugin  # or whatever you are using to create virtual environments
source venv-for-my-plugin/bin/activate  # in the above method, you'd activate like this
```

### Install dependencies and your plugin

You could now run `make install-for-dev` (which installs dependencies and then your plugin via `pip install -e .`) and then find something like this when you call `pip list`:

```
flexmeasures-testplugin 0.1.0      /your/path/to/flexmeasures-testplugin
```

Note that FlexMeasures needs to be installed separately ― it is the host application for your plugin, not a dependency listed in `requirements.txt`.

You can add other dependencies of yours in `requirements.txt`. Actually, even other FlexMeasures plugins could become dependencies of your plugin (if they have been distributed on Pypi). Very useful if you depend on certain data integrations.


### Run tests

One final step could be to run your tests:

```
make test
```

This installs the test tools from `requirements-dev.txt` and runs `pytest`.
The tests use a Postgres database, at the address FlexMeasures uses in testing mode (`postgresql://flexmeasures_test:flexmeasures_test@localhost/flexmeasures_test`);
set `SQLALCHEMY_TEST_DATABASE_URI` to use another one.
FlexMeasures itself should already be installed, as it is the host application.

We included a few dummy tests for you to overwrite.
The plugin's GitHub workflow runs the same tests, against the minimal FlexMeasures version you chose (or the latest one), with a Postgres service.


## Publishing your plugin

To make your work publicly available (and also pip-installable), publish it to Pypi.
We suggest going through the above section to install your plugin locally first.

Here is the necessary code you should run:

```
rm -rf build/* dist/*
pip -q install twine
pip -q install wheel

python setup.py egg_info sdist
python setup.py egg_info bdist_wheel

twine upload dist/*
```

All you need is a Pypi account configured.
