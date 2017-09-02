(Version 0.1.2)

R2-F2 is used as example

1. New [[Action|Actions]] is created - R2F2Action.
2. In "AttachToShip" we subscribe to Host's AfterGenerateAvailableActionsList event.
3. In "R2F2AddAction" we create new instance of our new action and call host's "AddAvailableAction" to add our action to list of available actions. If ship is stressed or this action was already performed by ship, it will not be added to list of available actions. 

R2F2Action:
1. Initialized (name is set).
2. In "ActionTake":
   1. Changes agility of player's current ship.
   2. Subscribes to Phases.OnEndPhaseStart to remove effect in the end phase.
   3. Assigns [[token|Tokens]] "buff" to show that effect is active.
   4. When everything is done, Phases.CurrentSubPhase.CallBack) is called.
3. "GetActionPriority" is used to set priority of action for AI.
4. When on end of phase "R2F2DecreaseAgility" is called:
   1. Host's agility is changed back
   2. Token "buff" is removed
   3. This method is unsubscribed