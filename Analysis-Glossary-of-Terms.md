This page contains a glossary of terms used in the iAM analysis engine.

### Analysis
The main entry into the scenario.  Values associated with the analysis are stored in [SIMULATIONS] table.  Inputs include _optimization type_, _budget_(s), _benefit variable_, _weighting variable_, description, _jurisdiction criteria_, _benefit limit_, _apply multiple feasible costs_ (true or false).

### Apply Multiple Feasible Costs
If true, multiple costs are filtered by cost criteria, each should be applied. If this variable is false, only the most expensive is applied.

### Area
The area to be used by the application.  Can also be a count or size of an asset (i.e. number of signs, length of pipe, etc). Currently a single definition of area is allowed.

### As Budgets Permit
An analysis type in which the scenario spends money according to _priorities_ and _investments_ by picking projects in order of descending _incremental benefit/cost_, _maximum benefit_, _remaining life/cost_ or _maximum benefit_.

