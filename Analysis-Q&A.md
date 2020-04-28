### Does any attribute deteriorate on a section during a year in which that section has a treatment being applied (or a committed project)?

Every year, a treatment is applied.  That might be the default treatment (No Treatment), but the system still treats it as a treatment.  So, attributes always deteriorate except when they have a stated consequence (i.e., PCI +20 or DECK_SEEDED = 9.99)

Think about it like this:  If you replace a bridge deck, the substructure will still deteriorate.

### Noted that a treatment consequence has both a "change" expression and an "equation" expression. How do these relate to each other? If both are input, which one takes effect?

It is an either or If you use change, it makes the change just based on the current value. So, if it is PCI change of +20, it adds 20 no matter if the PCI is 10 or 80.

If you use equation, it calculates a change.  For example, I might have a string value FUNCTIONAL_CLASS.  If I apply a Widen treatment AND FUNCTIONAL_CLASS is not "Arterial" or "Collector", it would change it to "Collector". Equations are more intended to work with numeric values though. You would typically use an equation when there are multiple attributes used in the calculation of a new value.

### What happens when multiple consequences are valid to be applied on a single attribute? Or is that disallowed?

In a given treatment the combination of criteria and attribute should only yield a single result.  There is a case where a segment could meet multiple criteria.  In that case, there has to be an order to which one is selected. A selection meeting multiple criteria is an issue throughout the analysis engine. The only one we know for sure is the blank or null criteria (I prefer null for a database point of view).  This is the default criteria and should only be applied if no other criteria are matched.

### Where are the committed projects set up in the desktop UI, before a simulation run? I see a "committed" node, but it won't open until after the simulation is run, so it doesn't seem like an input location.

That is a quirk of the desktop UI.  They are an input to the analysis. It does not allow that to be populated until one run is completed. So that is can construct the UI with the various segments in that particular run. The web version does not require this.

### Are scheduled treatments ever subject to the "number of years before any/same" restrictions? 
#### For example, treatment A is applied and schedules treatment B in 2 years and also has "number of years before same" equal to 8; then, in 2 years, treatment B is applied and schedules treatment A in 3 years; then, in 3 more years, treatment A is applied, even though it hasn't been 8 years since the previous application of treatment A. Is this what happens? Or does treatment B's attempted scheduling of treatment A get ignored, or pushed out, or what?

Scheduling overrides shadowing (# of years before)

### If treatment A schedules treatment C in 2 years, then next year treatment B schedules treatment D in 1 year, do both C and D happen the next year? (Or is it disallowed, or an error of some sort?)

This is likely an error case and should not be allowed. We are checking with the client.

### Per year of simulation, in what order do sections have treatments "applied"/recorded against budgets? I might be missing concepts here. Like when "spending as budget permits", which potential projects "go first" in taking money out of the pot? (Edit: To clarify, this is about when the optimization value of 2 or more projects are equal.) (edited) 

All possible treatments are ordered by Benefit/Cost (descending).  Benefit is either the Incremental Benefit or Remaining Life.  Cost is the unit cost (cost of the project divided by the area/quantity).   When solving Budget Permits, the analysis loops through Priorities (outer loop) and Budgets (inner loop).  It loops through the entire list of possible treatments in descending order. If Budget is available (Priority, Budget, Budget Criteria, Cash Flow, etc) the project is picked.  Each section can only get one treatment per year.  If no treatment is selected after loop, apply no treatment.

If two projects have the exact same Benefit Cost, take either.  It does not happen often, but if it does there is no problem with picking either project.  Remember, it is a Benefit/Unit Cost.  Sections (bridges) are usually of different sizes.  PennDot also adds a factor that starts each project at a different seed so there are never two projects with identical benefit.

### In the desktop app, I see that committed projects have a "years before same" field. Since committed projects are treated uniquely, how can there ever be a "same" committed project?

You are correct that committed projects are unique, but they all have a Treatment Name.  If the name of the treatment is the SAME, it is considered equal for Years Before Same.

### How is "remaining life" computed for a single attribute? I have the following definition from Gregg's glossary:
The remaining life of a section is the number of years (fractional) that a Section will take for one of its Attributes to become reach its Remain Life Limit.  Remaining life cannot be negative.  The attribute with the lowest remaining life (multiple remaining life Criteria value pairs for a single Attribute can be valid simultaneously) is the sections remaining life.

Remaining life is calculated by determining the number of years before the attribute reaches the Remaining Life Limit.   The remaining life limit is criteria driven.  There may be multiple remaining life limits.  For instance, Remaining Life Limit of PCI=20 for all roads, PCI=40 for Interstates and PCI=50 for roads with 100,000 vehicles per day.  Your current value of PCI is 75 and the road meets all three criteria.  Using a combination of the Performance/Deterioration equations, plus the consequence of No  Treatment or Committed Project the value of PCI is calculated year by year.  It reaches a value of 20 after 50 years.  It reaches 40 after 37.5 years and reaches 50 at 17.8 years.   The remaining life for this section is 17.8 for the attribute PCI.  Remember, some attributes get larger with Deterioration/Performance  (example IRI).   In this case the Remaining life limit is a ceiling, not a floor.

### What about "fractional" RL and how it can be computed. Fractionality seems to require root-finding (to the RL limit) over the performance curves, and these are functions with an arbitrary number of input variables.

You cannot just calculate the RL using the equations (or piecewise).  You must determine which performance equation to use for the current year and deteriorate one year.  Then apply No Treatment Consequence (or committed project).  Determine which performance equation to use for Year+1, deteriorate using that equation, apply No Treatment Consequence and/or Committed project.  Do this for the next 100 years.    Your values could look something like 91.5(year 1), 88.5(year 2), 85.5(year 3), 83(year 4), 81.5(year 5), 80.5(year 6), 79.5 (year 7),....   This is done iteratively inputting each attribute.   In a perfect world (without having to consider consequences), you could find the area under the curve by integrating the equation over limits (year 0 to 100).  The problem is that we allow piecewise, non-linear equations with sharp breaks.  Integration is not an option.  Also the equations as you have pointed out contain an arbitrary number of input variables.

If your remaining life limit was 80, your remaining life would be 6.5.   The value before the limit was 80.5, the value after the limit was 79.5. 

(80.5 - 80) / (80.5 - 79.5) = 0.5 (which is the fractional remaining life which is add to 6 (the value at 80.5).