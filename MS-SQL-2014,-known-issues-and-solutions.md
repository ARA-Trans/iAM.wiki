## Identity column is not auto-increment

* It looks like by default `Identity specification` for the newly created tables in SQL 2014 is set to false.
* This causes a run time exception when an API tries to insert some data and expects the identity column to auto-increment.
* To resolve this, open the design of the table which is throwing error. Under column properties, expand `Identity Specification` property. Toggle `(Is Identity)` property to `Yes`. Set `Identity Increment` to `1` and `Identity Seed` to `1`.