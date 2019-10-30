## Identity column is not auto-increment

* It looks like by default `Identity specification` for the newly created tables in SQL 2014 is set to false.
* This causes a run time exception when an API tries to insert some data and expects the identity column to auto-increment.
* To resolve this, open the design of the table which is throwing error. Under column properties, expand `Identity Specification` property. Toggle `(Is Identity)` property to `Yes`. Set `Identity Increment` to `1` and `Identity Seed` to `1`.

* In PennDot_Report_A table, INSPDATE is ranging from 1970s to the current year. We have changed all the date before 1/1/2016 to 1/1/2016

* In PennDot_Report_A table, the columns DECK, SUP, SUB, CULV has blank ('') value in it. It was only for one row. We have added the value 'N' inside it to make it work
* In PennDot_Report_A table, the columns DECK, SUP, SUB, CULV has '_' value in it. We have added the value 'N' inside it to make it work
* Changed the View DECK_AREA -> added a where clause `Where DECK_AREA <> '--'`