(Version 0.1.2)

If player must make a decision, this subphase is used.

Create a subphase as child of "SubPhases.DecisionSubPhase"

Override "Prepare" method:
* Set "infoText" to set title
* For each available decision call "AddDecision(<Displayed name>, <Method To Call>)"
* You can add image tooltips for decisions by calling "AddTooltip(<Displayed name of decision>, <url to image>)"
* Set "defaultDecision" to one of the values - it will be used by AI.

When decision is taken and everything is done:
* Call "Phases.FinishSubphase" for this phase's type
* Call "CallBack"

When you need to ask player for decision, call:
Phases.StartTemporarySubPhase(<Displayed name of subphase>, <type of your new subphase>, <method that will be called as CallBack when everything is done>).