(for version 1.0.0)

New action should be created as child of class "ActionsList.GenericAction"

Fields:
* Name - is used in "Perform action" window
* EffectName - is used in "Apply dice modifications" window
* flag "IsCritCancelAction" - is used by actions listed on Critical Hit cards
* ImageUrl - path to tooltip image (is used for actions from cards)
* flag "IsSpendFocus" - for restrictions (Carnor Jax)
* flag "IsReroll" - for restrictions (Dark Curse)

Method "ActionTake"
* Called when action is selected in "Perform action" window
* Here tokens are assigned for ships during Focus and Evade actions
* "Phases.Next()" must be called here if action doesn't require additional steps

Method "ActionEffect"
* Called when effect of performed action is selected in "Apply dice modifications" window
* Here tokens are spent for effects
* Here thrown dices are modified

Method "IsActionEffectAvailable"
* Returns "true" if action effect can be used now (For example, "Evade" token can be used only during defence)
