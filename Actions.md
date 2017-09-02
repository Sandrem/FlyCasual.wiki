(for version 1.2.0)

New action is created as child of class "ActionsList.GenericAction"

Fields:
* Name - is used in "Perform action" window
* EffectName - is used in "Apply dice modifications" window
* ImageUrl - path to tooltip image (is used for actions from cards)
* flag "IsCritCancelAction" - is used by actions listed on Critical Hit cards
* flag "IsSpendFocus" - for restrictions (Carnor Jax)
* flag "IsReroll" - for restrictions (Dark Curse)
* flags "IsTurnsOneFocusIntoSuccess" and "IsTurnsAllFocusIntoSuccess" are used by AI on "Apply dice modifications" step

Method "ActionTake"
* Called when action is selected in "Perform action" window
* Here tokens are assigned for ships during Focus and Evade actions
* Call "Phases.CurrentSubPhase.CallBack()" when all is done

Method "GetActionPriority" is used by AI to get priority of action

Method "ActionEffect"
* Called when effect of performed action is selected in "Apply dice modifications" window
* Here tokens are spent for effects
* Here thrown dices are modified
* Call "callBack" when all is done

Method "GetActionEffectPriority" is used by AI to get priority of dice modification effect

Method "IsActionEffectAvailable"
* Returns "true" if action effect can be used now (For example, "Evade" token can be used only during defence)
