Welcome to the logic-explore wiki!

This project explores 2 alternatives for
enforcing Transaction Business logic:

| By Code  | By Rules (Logic) |
| ------------- | ------------- |
| [By Code](by-code): uses a standard `before_flush` listener<br>Explores old/new values, adjusting parents  | [By Rules](by-rules): same logic using spreadsheet-like rules<br>5 rules instead of hundreds of lines of code|


## Background
The subject database is an adaption of nw,
with a few rollup columns added.
For those not familiar, this is basically
Customers, Orders, OrderDetails and Products.
