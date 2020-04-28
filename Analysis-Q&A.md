# Question About Deterioration
Does any attribute deteriorate on a section during a year in which that section has a treatment being applied (or a committed project)?

## Answer
This might be a Gregg question, but I will give you my expectation:  Every year, a treatment is applied.  That might be the default treatment (No Treatment), but the system still treats it as a treatment.  So, attributes always deteriorate except when they have a stated consequence (i.e., PCI +20 or DECK_SEEDED = 9.99)

Think about it like this:  If you replace a bridge deck, the substructure will still deteriorate.

William Rummler:face_with_monocle:  1:42 PM
I see, yeah, that makes sense
:+1:
1


William Rummler:face_with_monocle:  3:23 PM
@channel I've noticed (in the desktop app anyway) that a treatment consequence has both a "change" expression and an "equation" expression. How do these relate to each other? I had thought (from screen caps of an old version of RoadCare) that only a "change" expression was able to be input. If both are input, which one takes effect?

Jake Walter  3:27 PM
It is an either or
3:27
If you use change, it makes the change just based on the current value.  So, if it is PCI change of +20, it adds 20 no matter if the PCI is 10 or 80.
3:29
If you use equation, it calculates a change.  For example, I might have a string value FUNCTIONAL_CLASS.  If I apply a Widen treatment AND FUNCTIONAL_CLASS is not "Arterial" or "Collector", it would change it to "Collector"
3:29
Equations are more intended to work with numeric values though
3:30
That text example is actually really bad
3:30
You would typically use an equation when there are multiple attributes used in the calculation of a new value

William Rummler:face_with_monocle:  3:32 PM
Okay, I think I see :+1::skin-tone-2:

Jake Walter  3:36 PM
Sorry I don't have a better explanation.  I don't remember why we put that feature in

William Rummler:face_with_monocle:  3:51 PM
@channel What happens when multiple consequences are valid to be applied on a single attribute? Or is that disallowed?
3:52
@jakedw Thanks, btw, these answers are helping me tighten up the new analysis code so far.

Jake Walter  4:03 PM
@Williamin a given treatment the combination of criteria and attribute should only yield a single result.  There is a case where a segment could meet multiple criteria.  In that case, there has to be an order to which one is selected
4:04
A selection meeting multiple criteria is an issue throughout the analysis engine
4:05
The only one we know for sure is the blank or null criteria (I prefer null for a database point of view).  This is the default criteria and should only be applied if no other criteria are matched

William Rummler:face_with_monocle:  4:13 PM
:+1::skin-tone-2:

William Rummler:face_with_monocle:  5:14 PM
I feel like this might be a silly question, but where are the committed projects set up in the desktop UI, before a simulation run? I see a "committed" node, but it won't open until after the simulation is run, so it doesn't seem like an input location.

Jake Walter  5:27 PM
That is a quirk of the desktop UI.  They are an input to the analysis
5:27
It does not allow that to be populated until one run is completed
5:28
So that is can construct the UI with the various segments in that particular run
5:28
The web version does not require this
:+1::skin-tone-2:
1


Jake Walter  7:58 AM
@channel Everyone, this is the current plan for PennDOT deployment:  "As noted yesterday, we will be ready to begin the process of testing on PennDOT servers first thing Monday. We are taking today to do a final review and cleanup of the supporting databases before the transfer. If this work reveals any last minute problems, we have the weekend to resolve, and are committed to delivering a build to PennDOT IT by Sunday at 24:00." PennDOT PM to Pennsylvania IT

William Rummler:face_with_monocle:  2:30 PM
@channel Are scheduled treatments ever subject to the "number of years before any/same" restrictions? For example, treatment A is applied and schedules treatment B in 2 years and also has "number of years before same" equal to 8; then, in 2 years, treatment B is applied and schedules treatment A in 3 years; then, in 3 more years, treatment A is applied, even though it hasn't been 8 years since the previous application of treatment A. Is this what happens? Or does treatment B's attempted scheduling of treatment A get ignored, or pushed out, or what?

Jake Walter  2:32 PM
@William Scheduling overrides shadowing (# of years before)
:+1::skin-tone-2:
1


William Rummler:face_with_monocle:  3:09 PM
@channel If treatment A schedules treatment C in 2 years, then next year treatment B schedules treatment D in 1 year, do both C and D happen the next year? (Or is it disallowed, or an error of some sort?) (edited) 

Jake Walter  3:16 PM
Good question.  I sent to client
:+1::skin-tone-2:
1


William Rummler:face_with_monocle:  5:11 PM
@channel Per year of simulation, in what order do sections have treatments "applied"/recorded against budgets? I might be missing concepts here. Like when "spending as budget permits", which potential projects "go first" in taking money out of the pot? (Edit: To clarify, this is about when the optimization value of 2 or more projects are equal.) (edited) 

William Rummler:face_with_monocle:  11:13 AM
@channel In the desktop app, I see that committed projects have a "years before same" field. Since committed projects are treated uniquely, how can there ever be a "same" committed project?
11:17
Just a heads-up and a suggestion to keep this organized:
I might be posting several questions at once. If you can reply or clarify to one question, please use the "Start a thread" button (which appears when you hover over the question message) to clearly associate your message with the question. Thanks!

Chadwick:thinking_face:  11:23 AM
William - Can we move these to a wiki?
11:23
I don't want to lose the QA to the ether.

William Rummler:face_with_monocle:  11:23 AM
@channel How is "remaining life" computed for a single attribute? I have a definition from Gregg's glossary:
The remaining life of a section is the number of years (fractional) that a Section will take for one of its Attributes to become reach its Remain Life Limit.  Remaining life cannot be negative.  The attribute with the lowest remaining life (multiple remaining life Criteria value pairs for a single Attribute can be valid simultaneously) is the sections remaining life.
I'm also confused about "fractional" RL and how it can be computed. Fractionality seems to require root-finding (to the RL limit) over the performance curves, and these are functions with an arbitrary number of input variables.