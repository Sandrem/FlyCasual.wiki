(Version 0.1.2)

R2-F2 is used as example

1. New [[Action|Actions]] is created.
2. In "AttachToShip" we subscribe to Host's AfterGenerateAvailableActionsList event
3. We create new 
"R2D2PlanRegenShield" - we check are conditions are correct (maneuver color is green, shiels are not at maximum value) and register trigger.
Trigger has name "R2-D2: Regen Shield", owner of decision is set to ship's owner, EventHandler is set.
When Triggers.ResolveTriggers is called, if this trigger is only one was registered for player, then it will be automaticaly resolved. Otherwise, window "Select order of triggers" will be shown.
"R2D2RegenShield" is called - Host tries to regenerate 1 shield, gives feedback if success. When everything is done, "Triggers.FinishTrigger" is called.