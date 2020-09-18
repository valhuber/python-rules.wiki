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

Open questions:
* Inheritance

## Usage

### Declaring Rules
Rules are declared with function calls -
see [nw-rules-bank](https://github.com/valhuber/python-rules/blob/master/nw/nw_logic/nw_rules_bank.py)],
which looks like this:
```python
Logic.constraint_rule(validate="Customer",
                      as_condition="row.Balance <= row.CreditLimit")
Logic.sum_rule(derive="Customer.Balance", as_sum_of="OrderList.AmountTotal",
               where="row.ShippedDate is None")

Logic.sum_rule(derive="Order.AmountTotal", as_sum_of="OrderDetailList.Amount")

Logic.formula_rule(derive="OrderDetail.Amount",
                   as_exp="row.UnitPrice * row.Quantity")
Logic.copy_rule(derive="OrderDetail.UnitPrice", from_parent="ProductOrdered.UnitPrice")
```

Note code completion enables you to discover and code rules in IDEs.

## Implementation
The [logic-engine](https://github.com/valhuber/python-rules/tree/master/logic_engine)
provides for the definition and enforcement of rules.

### Rule Declared on Mapped Classes
[logic.py](https://github.com/valhuber/python-rules/blob/master/logic_engine/logic.py)
provides functions for rule definition.  These "deposit" the rules in the
[rules_bank](https://github.com/valhuber/python-rules/tree/master/logic_engine/rule_bank).

Rule classes are in the [rule_type](https://github.com/valhuber/python-rules/tree/master/logic_engine/rule_type)
package.  Instances of these are what is deposited in the RuleBank.

The [rule_bank](https://github.com/valhuber/python-rules/blob/master/logic_engine/rule_bank/rule_bank.py)
is a singleton, which maintains the rules by table.

`rule_bank_withdraw` and `rule_back_deposit` are essentially
instance methods in RuleBank, but had to be broken out to
work around circular dependencies.  Better solution would be
desirable.

### Execution

Here we focus on placing an order, and checking credit. The focus here is on multi-level roll-ups, to compute the balance and check it against the credit.

Execution begins in trans_tests/add_order.py.

The import statement from nw.nw_logic import session runs nw_logic/__init__, which opens the database and registers the listeners.

When add_order.py issues commit, sqlalchemy invokes the listeners. These forward before_flush events to nw_logic/order_details_code.py and nw_logic/order_code.py.

Rules execution begins in [exec_trans_logic](https://github.com/valhuber/python-rules/tree/master/logic_engine/exec_trans_logic),
which listens for `before_flush` which, for each row:
1. Creates a [LogicRow](https://github.com/valhuber/python-rules/blob/master/logic_engine/exec_row_logic/logic_row.py): this wraps the row and old_row
2. Logic row implements the logic for for `insert`, `delete` and `update` rows.
It finds the rules for that mapped table from the RuleBank,
and executes the [rule_type instance](https://github.com/valhuber/python-rules/tree/master/logic_engine/rule_type)

Rules operation is "forward chaining".  The system analyzes each rule for dependencies;
when those are changed, the system recomputes (or adjusts) the referencing value.
This can chain forward, even across tables.  So, a change to an OrderDetail can
just the Order, which adjusts the Customer.

This can be seen in the following log, resulting from client insertion
of an `Order` and 2 `OrderDetails` in 
[`add_order.py`](https://github.com/valhuber/python-rules/blob/master/nw/trans_tests/add_order.py).  
* The indention indicates the chaining of multi-table logic across tables.
* Row state is shown for each column, including *old values* [in brackets].

```python
logic.logic_exec.listeners>before_flush BEGIN TRANSACTION LOGIC
Order[None] {Insert - client} AmountTotal: 0, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10e40d820 - 2020-09-06 21:15:21,616 - logic_logger - DEBUG
Order[None] {formula_rules} AmountTotal: 0, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10e40d820 - 2020-09-06 21:15:21,616 - engine_logger - DEBUG
OrderDetail[None] {Insert - client} Amount: 0, Discount: 0, Id: None, OrderId: None, ProductId: 1, Quantity: 1, UnitPrice: 18  row@: 0x10e1750a0 - 2020-09-06 21:15:21,617 - logic_logger - DEBUG
OrderDetail[None] {copy_rules for role: ProductOrdered} Amount: 0, Discount: 0, Id: None, OrderId: None, ProductId: 1, Quantity: 1, UnitPrice: 18  row@: 0x10e1750a0 - 2020-09-06 21:15:21,618 - logic_logger - DEBUG
OrderDetail[None] {formula_rules} Amount: 0, Discount: 0, Id: None, OrderId: None, ProductId: 1, Quantity: 1, UnitPrice: 18.0000000000  row@: 0x10e1750a0 - 2020-09-06 21:15:21,640 - engine_logger - DEBUG
OrderDetail[None] {Formula Amount} Amount: 18.0000000000, Discount: 0, Id: None, OrderId: None, ProductId: 1, Quantity: 1, UnitPrice: 18.0000000000  row@: 0x10e1750a0 - 2020-09-06 21:15:21,640 - logic_logger - DEBUG
..Order[None] {Update - Adjusting OrderHeader} AmountTotal:  [0-->] 18.0000000000, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10e40d820 - 2020-09-06 21:15:21,642 - logic_logger - DEBUG
..Order[None] {formula_rules} AmountTotal:  [0-->] 18.0000000000, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10e40d820 - 2020-09-06 21:15:21,643 - engine_logger - DEBUG
....Customer[ALFKI] {Update - Adjusting Customer} Address: Obere Str. 57, Balance:  [1016.0000000000-->] 1034.0000000000, City: Berlin, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Country: Germany, CreditLimit: 1060.0000000000, Fax: 030-0076545, Id: ALFKI, Phone: 030-0074321, PostalCode: 12209, Region: Western Europe  row@: 0x10eee3e20 - 2020-09-06 21:15:21,657 - logic_logger - DEBUG
....Customer[ALFKI] {formula_rules} Address: Obere Str. 57, Balance:  [1016.0000000000-->] 1034.0000000000, City: Berlin, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Country: Germany, CreditLimit: 1060.0000000000, Fax: 030-0076545, Id: ALFKI, Phone: 030-0074321, PostalCode: 12209, Region: Western Europe  row@: 0x10eee3e20 - 2020-09-06 21:15:21,658 - engine_logger - DEBUG
Constraint END Constraint Function: None  on ....Customer[ALFKI]: Address: Obere Str. 57, Balance:  [1016.0000000000-->] 1034.0000000000, City: Berlin, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Country: Germany, CreditLimit: 1060.0000000000, Fax: 030-0076545, Id: ALFKI, Phone: 030-0074321, PostalCode: 12209, Region: Western Europe  row@: 0x10eee3e20
....Customer[ALFKI] {cascades} Address: Obere Str. 57, Balance:  [1016.0000000000-->] 1034.0000000000, City: Berlin, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Country: Germany, CreditLimit: 1060.0000000000, Fax: 030-0076545, Id: ALFKI, Phone: 030-0074321, PostalCode: 12209, Region: Western Europe  row@: 0x10eee3e20 - 2020-09-06 21:15:25,128 - logic_logger - DEBUG
..Order[None] {cascades} AmountTotal:  [0-->] 18.0000000000, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10e40d820 - 2020-09-06 21:15:25,129 - logic_logger - DEBUG
OrderDetail[None] {Insert - client} Amount: 0, Discount: 0, Id: None, OrderId: None, ProductId: 2, Quantity: 2, UnitPrice: 18  row@: 0x10e6b24c0 - 2020-09-06 21:15:25,133 - logic_logger - DEBUG
OrderDetail[None] {copy_rules for role: ProductOrdered} Amount: 0, Discount: 0, Id: None, OrderId: None, ProductId: 2, Quantity: 2, UnitPrice: 18  row@: 0x10e6b24c0 - 2020-09-06 21:15:25,135 - logic_logger - DEBUG
OrderDetail[None] {formula_rules} Amount: 0, Discount: 0, Id: None, OrderId: None, ProductId: 2, Quantity: 2, UnitPrice: 19.0000000000  row@: 0x10e6b24c0 - 2020-09-06 21:15:25,192 - engine_logger - DEBUG
OrderDetail[None] {Formula Amount} Amount: 38.0000000000, Discount: 0, Id: None, OrderId: None, ProductId: 2, Quantity: 2, UnitPrice: 19.0000000000  row@: 0x10e6b24c0 - 2020-09-06 21:15:25,192 - logic_logger - DEBUG
..Order[None] {Update - Adjusting OrderHeader} AmountTotal:  [0-->] 38.0000000000, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10eedf1f0 - 2020-09-06 21:15:25,194 - logic_logger - DEBUG
..Order[None] {formula_rules} AmountTotal:  [0-->] 38.0000000000, CustomerId: ALFKI, EmployeeId: 6, Freight: 1, Id: None, OrderDate: None, RequiredDate: None, ShipAddress: None, ShipCity: Richmond, ShipCountry: None, ShipName: None, ShipPostalCode: None, ShipRegion: None, ShipVia: None, ShippedDate: None  row@: 0x10eedf1f0 - 2020-09-06 21:15:25,195 - engine_logger - DEBUG
....Customer[ALFKI] {Update - Adjusting Customer} Address: Obere Str. 57, Balance:  [1034.0000000000-->] 1072.0000000000, City: Berlin, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Country: Germany, CreditLimit: 1060.0000000000, Fax: 030-0076545, Id: ALFKI, Phone: 030-0074321, PostalCode: 12209, Region: Western Europe  row@: 0x10eee3e20 - 2020-09-06 21:15:25,196 - logic_logger - DEBUG
....Customer[ALFKI] {formula_rules} Address: Obere Str. 57, Balance:  [1034.0000000000-->] 1072.0000000000, City: Berlin, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Country: Germany, CreditLimit: 1060.0000000000, Fax: 030-0076545, Id: ALFKI, Phone: 030-0074321, PostalCode: 12209, Region: Western Europe  row@: 0x10eee3e20 - 2020-09-06 21:15:25,197 - engine_logger - DEBUG
```
