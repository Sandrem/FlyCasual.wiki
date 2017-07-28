New critical hit card should be created as child of class "CriticalHitCard.GenericCriticalHit"

Fields:
* Name - Name of the critical hit card.
* Type - CriticalCardType.Ship or CriticalCardType.Pilot.
* CancelDiceResults - list of dice values that cancel crit during check. For example, DiceSide.Success and DiceSide.Crit. If list is empty (by default) - no dice checks are needed.
* ImageUrl - path to image of critical hit card. 

Method "ApplyEffect"
* Called when critical hit card is applied to the ship

Method "DiscardEffect"
* Called when critical hit card is flipped and lose it's effect
