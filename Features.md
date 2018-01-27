### Separate damage decks

Priority: High

Description: At the moment both players use shared critical hits deck. Players draw random card from the deck. This random value is synchronized betweek clients each time when player draws card. Assigned facedown cards and faceup cards are two different lists of GenericShip.

Task: Use separate damage decks. Generate order of cards in decks during start of the battle and shuffling. Use seed for randomization. Synchronize seed between clients during start of the battle and shuffling. Use "IsFaceup" property for GenericCritCard. Use properties FacedownCritCards and FaceupCritCards for GenericShip.

Blocks: Kylo Ren (pilot and crew)

### Activation during combat

Priority: High

Description: At the moment there is no activation during combat. Attack is started when both attacker and defender are selected. Player can activate ships in any order, and, if first attack attempt was failed, re-activate them later, after attacks of another ships

Task: UI/UX must be planned first.

Blocks: Fenn Rau (rebel)

### Docking/Deploy - complete support

Prioirity: High/Medium

Description: At the moment not all rules are supported

Task: If deployed ship cannot be placed nowhere due to collisions with another ships - it must be destroyed. If host ship is destroyed - docked ship must be deployed, it gains facedown damage card and cannot attack this round.