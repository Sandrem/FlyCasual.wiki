(For version 0.1.2)

New token is created as child of class "Tokens.GenericToken"

Fields:
* Name - Name of the token
* flag "Temporary" - if token must be removed at the End Phase
* Action - List of [[action effects|Actions]] that are granted by token. Example: focus and evade tokens.
* flag "CanBeUsed" - you can block Action of this token
* Count - how many tokens of this type are assigned to this ship (Target Lock tokens with different letter are counted as different types)
* Tooltip - path to image for tooltip. Used for tokens, that are granted by card effects.