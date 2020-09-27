
## Installation

To get started, you will need:

* Python3.8 (Relies on `from __future__ import annotations`, so requires Python 3.8)

   * Run the windows installer; on mac/Unix, consider [using brew](https://opensource.com/article/19/5/python-3-default-mac#what-to-do)
   
* virtualenv - see [here](https://www.google.com/url?q=https%3A%2F%2Fpackaging.python.org%2Fguides%2Finstalling-using-pip-and-virtual-environments%2F%23creating-a-virtual-environment&sa=D&sntz=1&usg=AFQjCNEu-ZbYfqRMjNQ0D0DqU1mhFpDYmw)  (e.g.,  `pip install virtualenv`)

* An IDE - any will do (I've used [PyCharm](https://www.jetbrains.com/pycharm/download) and [VSCode](https://code.visualstudio.com), install notes [here](https://github.com/valhuber/fab-quick-start/wiki/IDE-Setup)) - ide will do, though different install / generate / run instructions apply for running programs

Issues?  [Try here](https://github.com/valhuber/fab-quick-start/wiki/Mac-Python-Install-Issues).


Using your IDE or command line: 
```
git fork / clone
cd python-rules
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
```
The project includes:
* the logic engine that executes the rules
* the sample database (sqlite, so no db install is required)
* business logic, both
[by-code](https://github.com/valhuber/python-rules/wiki/by-code) and
[by-rules,](https://github.com/valhuber/python-rules/wiki/by-rules)
to facilitate comparison
   * control whether logic is via rules or code by altering`by_rules` in
   [`__init__.py`](https://github.com/valhuber/python-rules/blob/master/nw/nw_logic/__init__.py)
* a test folder that runs various sample transactions

You can run the programs in the `nw/trans_tests` folder
(note the generated log),
and/or review this readme and the wiki.


## Deploy to Pypi
Using [this reference](https://packaging.python.org/tutorials/packaging-projects/)...

Acquire the setup software (initial, 1-time setup):
```
cd python-rules
deactivate
python setup.py install
python3 -m pip install --user --upgrade twine
python3 -m pip install --user --upgrade setuptools wheel
```

Creating the `dist`, **first time**
Get a [Saved API Key](https://test.pypi.org/manage/account/#api-tokens)

```
cd python-rules
deactivate
python3 setup.py sdist bdist_wheel
# verify this produced the dist folder; next command uploads to test Pypi
python3 -m twine upload --repository testpypi dist/*
```
User is `__token__`, pwd is **Saved API Key** (from above).

This should upload to the [Pypi site](https://test.pypi.org/project/FAB-Quickstart/)

To **re-upload:**
1. Delete the `dist` folder (and `build`, and `.egg`)
2. Alter the version number in `setup.py`
```
deactivate
python3 setup.py sdist bdist_wheel
python3 -m twine upload  --skip-existing --repository testpypi dist/*
```

To install locally (beware - may require 15 mins until new version is active.
```
source venv/bin/activate
pip uninstall python-rules
pip install -i https://test.pypi.org/simple/ python-rules
```

#### Local pip

Per [this helpful link](https://stackoverflow.com/questions/41535915/python-pip-install-from-local-dir),
you can build the wheel and install locally:

```
cd receiving_project
virtualenv venv
source venv/bin/activate
pip install ../python-rules
```