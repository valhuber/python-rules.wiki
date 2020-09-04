# By Rules

## Assumptions
Rules are associated with Mapped Tables and their Columns.  You can think of
them as extensions to the (logical) schema, or your sqlalchemy `models` class
definitions.

Rules are intended to govern derivations / constraints as transactions
are committed ("transaction logic"), as well as other actions such
as starting processes / sending mail or messages as a result of a
transaction.

Transaction logic does not address:
* sqlalchemy mass updates
* sqlalchemy updates not using Mapped Class (ie., "raw sql")
* updates made outside sqlalchemy

## Usage

### Declaring Rules
Rules are declared with function calls -
see [nw-rules-bank](https://github.com/valhuber/logic-explore/blob/master/nw/nw_logic/nw_rules_bank.py)].

Note you can code completion enables you to discover
and code rules in IDEs.

## Implementation
The [logic-engine](https://github.com/valhuber/logic-explore/tree/master/logic_engine)
provides for the definition and enforcement of rules.

### Rule Declared on Mapped Classes
[logic.py](https://github.com/valhuber/logic-explore/blob/master/logic_engine/logic.py)
provides functions for rule definition.  These "deposit" the rules in the
[rules_bank](https://github.com/valhuber/logic-explore/tree/master/logic_engine/rule_bank).

Rule classes are in the [rule_type](https://github.com/valhuber/logic-explore/tree/master/logic_engine/rule_type)
package.  Instances of these are what is deposited in the RuleBank.

The [rule_bank](https://github.com/valhuber/logic-explore/blob/master/logic_engine/rule_bank/rule_bank.py)
is a singleton, which maintains the rules by table.

`rule_bank_withdraw` and `rule_back_deposit` are essentially
instance methods in RuleBank, but had to be broken out to
work around circular dependencies.  Better solution would be
desirable.

### Execution

Execution begins in [exec_trans_logic](https://github.com/valhuber/logic-explore/tree/master/logic_engine/exec_trans_logic),
which listens for `before_flush` which, for each row:
1. Creates a [LogicRow](https://github.com/valhuber/logic-explore/blob/master/logic_engine/exec_row_logic/logic_row.py): this wraps the row and old_row
2. And passes it to [RowLogicExec](https://github.com/valhuber/logic-explore/blob/master/logic_engine/exec_row_logic/row_logic_exec.py):
this is the core of the rules engine

RowLogicExec contains the logic for inserted, deleted and updated rows.
It finds the rules for that mapped table from the RuleBank,
and executes the [rule_type instance](https://github.com/valhuber/logic-explore/tree/master/logic_engine/rule_type)
