# By Code


## Logic Specifications (recap)
The logic requirements can be summarized in the
following rule-based specification:
```
Constraint: Customer.Balance <= Customer.CreditLimit

Customer.Balance = sum(OrderList.AmountTotal where ShippedDate is empty)

Order.AmountTotal = sum(OrderDetails.Amount)

OrderDetails.Amount = UnitPrice * Quantity

OrderDetails.UnitPrice = copy(Product.UnitPrice)
```
The specification addresses around a
dozen transactions.  Here we look at:
* **Add Order (Check Credit) -** enter an order/orderdetails,
and rollup to AmountTotal / Balance to check CreditLimit
* **Ship / Unship an Order (Adjust Balance) -** when an Order's DateShippped
is changed, adjust the Customers balance

## Add Order: Check Credit

Here we focus on placing an
order, and checking credit. The focus here
is on multi-level roll-ups, to compute
the balance and check it against the credit.

Execution begins in `trans_tests/add_order.py`.

The import statements run `nw_logic/__init__`,
which opens the database and
registers the listeners.

These forward `before_flush` events to `nw_logic/order_details_code.py` and
`nw_logic/order_code.py` ([code here](https://github.com/valhuber/logic-explore/blob/master/nw/nw_logic/order_code.py)).


### Adjustment Logic
Adjustments require we access/update rows that were not in the dirty list.
Observations
* for attached parents (like customer, arising
from the `upd_order_shipped` test),
updates are automatic.  They do **_not_**, however, trigger
flush logic.
* for non-attached parents (like customer, arising
from the `add_order` test)
   * you need to read them
   * add them to the session
   * and explicitly invoke their update logic
   (`customer_update(customer, old_customer, a_session)`)
   
   
## Ship / Unship an Order: Adjust Balance

Here we explore **old values** - we need
to see what the `ShippedDate` *was*, and
what it is changed *to*:
* If it changed from empty to shipped, we need to decrease the balance.
* If it changed from shipped to empty, we decrease the balance.

Observe the service to get an old_row, so you can code
things like `if a_row.ShippedDate != an_old_row.ShippedDate:`
Flow is as described above, reaching `nw_logic/order_logic.py`
Note the call to `logic_engine/util.get_old_row`.
