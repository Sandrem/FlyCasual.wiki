New upgrade should be created as child of class "Upgrade.GenericUpgrade"

For squad builder only constructor of upgrade is called.
In constructor following values must be initialized:
* Type as UpgradeSlot
* Name
* ShortName (used in info panel with ship's status)
* ImageUrl (link to card image, used for tooltip)
* flag "isUnique" (not working at the moment)

Method "AttachToShip" is called when upgrade is installed in ship during battle initialization.
* Call base method (it sets host for upgrade)
* Here all "subscibe to event" should be created.

To add new action for ship with installed upgrade:
* Create new [[ActionsList.GenericAction|Actions]]
* On "host.AfterAvailableActionListIsBuilt" add this action to list of available actions
(Example: Marksmanship)