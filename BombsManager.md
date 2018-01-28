BombsManager is static class that is used for work with bombs.

1) Work with mines.

When mine is set, it must be registed by method RegisterMines. As parameters, GenericBomb upgrade and List<GameObject> placed mine templates are passed.

When mine is detonated, UnregisterMine is called. As parameter, GameObject of placed mine is passed.

To get bomb-upgrade by GameObject of placed mine, use function GetMineByObject