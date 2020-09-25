## Update app module

Alter your [`nw_app/app/__init__.py`](../blob/master/nw_app/app/__init__.py):
```
appbuilder = AppBuilder(app, db.session)

if use_rules:  # insert this....
    rule_bank_setup.setup(db.session, db.engine)
    activate_basic_check_credit_rules()
    rule_bank_setup.validate(db.session, db.engine)  # checks for cycles, etc

```
<figure><img src="../raw/master/images/fab/activate-rules.png" width="800"><figcaption>Activate Rules</figcaption></figure>
The code above requires several imports.
Depending on your project structure,
you may need to update Python's search
path.  This was, in fact, required here,
with code like:
```python
sys.path.append(required_path_python_rules)
```
<figure><img src="../raw/master/images/fab/fix-search-path.png" width="800"><figcaption>Fix Search Path</figcaption></figure>


Finally, configure logging:
<figure><img src="../raw/master/images/fab/configure-logging.png" width="800"><figcaption>Configure Logging</figcaption></figure>
