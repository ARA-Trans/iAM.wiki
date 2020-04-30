This page contains a glossary of terms used in the iAM analysis engine.

#### _Analysis_
The main entry into the scenario.  Values associated with the analysis are stored in [SIMULATIONS] table.  Inputs include _optimization type_, _budget_(s), _benefit variable_, _weighting variable_, description, _jurisdiction criteria_, _benefit limit_, _apply multiple feasible costs_ (true or false).

#### _Apply Multiple Feasible Costs_
If true, multiple costs are filtered by cost criteria, each should be applied. If this variable is false, only the most expensive is applied.

#### _Area_
The area to be used by the application.  Can also be a count or size of an asset (i.e. number of signs, length of pipe, etc). Currently a single definition of area is allowed.

#### _As Budgets Permit_
An analysis type in which the scenario spends money according to _priorities_ and _investments_ by picking projects in order of descending _incremental benefit/cost_, _maximum benefit_, _remaining life/cost_ or _maximum benefit_.

#### _Attribute_
An _analysis_ variable in a _scenario_. ~~May either be a number (double) or a string.~~ Each attribute has a set of values corresponding to time steps in the scenario. Attributes that appear in any field (criteria, equation, combo box) in a scenario are loaded into the analysis at the start of the analysis process. Only attributes used by the scenario are loaded, all others are excluded.

#### _Ascending_
This is an _attribute_ property that is true when the attribute gets larger with better performance. An example of an _ascending_ variable is PCI.  PCI is 100 when the pavement is new and goes towards 0 as it deteriorates.  An example of a false ascending attribute is IRI. IRI is somewhere near 60 for new pavement and increases as the pavement deteriorates. A pavement with an IRI of 1000 is not drive-able.

#### _Benefit Limit_
An _attribute_ property which defines the limit below which _benefit_ does not accrue during an _analysis_.  For example a bridge condition index may range from 0-10.  Bridge condition indexes below 2 have no value and should not be counted.

#### _Benefit Variable_
The _attribute_ that the _analysis_ will optimize on if the _incremental benefit/cost_ or _maximum benefit_ analysis type is selected. The _benefit variable_ can be a _calculated attribute_.  Not used for _remaining life_ analysis types.

#### _Budget_

#### _Budget Order_

#### _Cash Flow_

#### _Calculated Attributes_

#### _Committed Project_

#### ~~_CodeDom_~~ Antlr/Linq
Used to compile criteria and equations.  Generates a .NET dll for each equation or criteria. Improves performance of iAM during the analysis step.

#### _Criteria_
_Criteria_ are a set of user defined expressions evaluated against a set of _analysis_ data. If the criteria expression evaluates to true, the action associated with the criteria occurs (i.e. _costs_, _consequences_, _deterioration curve selection_, _feasibility_, etc.). Criteria can be blank or null. _Blank or null criteria have specific behavior depending on the scenario object using the criteria set._ (See below).

#### _Default Value_

#### _Deficient_

#### _Deterioration_

#### _Description_

#### _Equations_

#### _Format_

#### _Incremental Benefit/Cost_

#### _Investments_

#### _Minimum_

#### _Maximum_

#### _Maximum Benefit_

#### _Maximum Remaining Life_

#### _Percent Deficient_

#### _Performance_

#### _Piecewise_

#### _Priority Level_

#### _Project_

#### _Remaining Life_

#### _Remaining Life/Cost_

#### _Roll Forward_

#### _Scheduled_

#### _Section_

#### _Supersedes_

#### _Targets_

#### _Targets/Deficients Met_

#### _Treatment_

#### _Weighting_

#### _Year_

#### _Years Same_

#### _Years Any_