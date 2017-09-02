(Version 0.1.2)

R2-F2 is used as example

1. New [[Action|Actions]] is created - R2F2Action.
2. In "AttachToShip" we subscribe to Host's AfterGenerateAvailableActionsList event
3. In "R2F2AddAction" we create new instance of our new action and call host's "AddAvailableAction" to add or action to list of available actions. If ship is stressed or this action was already performed by ship, it will not be added to list of available actions. 

R2F2Action:
1. Initialized (name is set)
2. In "ActionTake":
   1.  changes ability of player's current ship
