# LunchApp — Office Boy Menu Bug Report
Scope: Menu section only. 12 tests executed, all passed. 3 bugs found.
## Bug 1 (Medium): Price 0 accepted
Adding a menu item with price 0 saves successfully and displays "PKR 0". Expected: validation error.
## Bug 2 (Minor): Negative price shows generic server error
Price -50 shows a generic server-error modal instead of a friendly validation message. Item not saved.
## Bug 3 (Medium): Unstable list ordering / phantom items
Reloading changes item order; list sometimes shows items that do not exist.
