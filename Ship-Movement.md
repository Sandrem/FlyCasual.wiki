When player commands to perform maneuver, following steps are performed:

1. Temporary subphase "SubPhases.MovementExecutionSubPhase" is started.
2. During initialization of the subphase:
* Flag "IsManeuverPerformed" is set to mark ship as already activated.
* Highlight of ships is turned off.
* Obstacles Hit is cleared.
* Method "Perform" of ship's "AssignedManeuver" field is called.
3. Assigned maneuver handles following steps:
* Ship's event OnMovementStart is called (Bumps are cleared, range ruler is returned, required movement template is moved to the ship's position)
* Hides context menu
* Created a new MovementPrediction
4. MovementPrediction performs next steps:
* Turns off ship stand collider
* Calls "PlanMovement" from the assigned movement - temporary invisible ship stands are created accoring to future movement
* Calls to launch "GetResults" after 2 frames
* "GetResults" finds last ship position that doesn't bump into ship and saved progress of maneuver execution before bump. Also is stores any bumps and asteroid hits.
* Turns on ship stand collider
* Destroys temporary invisible ship stands
* Launchs actual ship movement animation
* "LaunchShipMovement" saved to the ship information aboul bumps and asteroid hits, plays sound of ship flight, sets progress of maneuver to last successfull position
* flag "isMoving" is set to true
* During each frame "UpdateMovementExecution" of assigned maneuver is called, where position and angle of ship stand is changed. Then "CheckFinish" is called.
* "CheckFinish" finishs movement if progress of movement is reached progress to last successfull position. "FinishMovement" is called.
* "FinishMovement" turns off flag "isMoving" to stop movement animation.
* Movement template is returned to default place.
* "FinishMovement" coroutine is started.
* Ship's rotation helpers objects's rotation is restored.
* Ship's event OnMovementExecuted is called (Check of stress).
* Ship's event OnMovementFinish is called (Check of asteroid damage).
* Ship's event OnPositionFinishis called (Check of leaving the board).
* Ship's flag "IsAttackPerformed" is set to false.
* Subphase "MovementExecutionSubPhase" is ended.