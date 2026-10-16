[Українська](Runtime-Helpers-3) · [Русский](RU-Runtime-Helpers-3) · [English](EN-Runtime-Helpers-3) · [Deutsch](DE-Runtime-Helpers-3) · [Français](FR-Runtime-Helpers-3) · [Italiano](IT-Runtime-Helpers-3) · [Español](ES-Runtime-Helpers-3) · [繁體中文](ZH-TW-Runtime-Helpers-3) · [日本語](JA-Runtime-Helpers-3) · [한국어](KO-Runtime-Helpers-3)

# Вспомогательные функции 3

Внутренний код реализации, не самостоятельный скрипт.

<a id="helper-349ecec66fbf14e9"></a>
## `ClassicUO.Configuration.ProfileManager.ValidateFields`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Profile profile`

**Источник:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:393`.

`internal static void ValidateFields(Profile profile)`

**Результат:** `void`.

**Условия:**

- `profile == null`
- `string.IsNullOrEmpty(profile.ServerName)`
- `string.IsNullOrEmpty(profile.Username)`
- `string.IsNullOrEmpty(profile.CharacterName)`

**Вызовы:**

- `Math.Clamp`
- `string.IsNullOrEmpty`
- `BackNewbieAutomationManager.ClampAutoLootDelay`
- `BackNewbieRuleLists.CreateDefault`
- `BackNewbieRuleLists.Normalize`
- `BackNewbieItemLabelManager.NormalizeProfile`
- `profile.BackNewbieSpellCastTimeOverrides.Remove`

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static void ValidateFields(Profile profile)
        {
            if (profile == null)
            {
                return;
            }

            profile.BackNewbieObstacleScanDistance = Math.Clamp(profile.BackNewbieObstacleScanDistance, 0, 5);
// …
            if (string.IsNullOrEmpty(profile.ServerName))
// …
                throw new InvalidDataException();
// …
            if (string.IsNullOrEmpty(profile.Username))
// …
                throw new InvalidDataException();
// …
            if (string.IsNullOrEmpty(profile.CharacterName))
// …
                throw new InvalidDataException();
// …
            if (profile.WindowClientBounds.X < 600)
// …
            if (profile.WindowClientBounds.Y < 480)
// …
                if (spellId <= 0)
// …
            profile.YokoIdeCommandSidebarWidth = Math.Clamp(profile.YokoIdeCommandSidebarWidth, 360, 560);
            profile.YokoIdeInspectorApiHeight = Math.Clamp(profile.YokoIdeInspectorApiHeight, 54, 260);
            profile.YokoIdeInspectorCommandHeight = Math.Clamp(profile.YokoIdeInspectorCommandHeight, 60, 520);
            profile.YokoIdeBottomPrimaryPercent = Math.Clamp(profile.YokoIdeBottomPrimaryPercent, 35, 70);
            profile.YokoIdeBottomWatchPercent = Math.Clamp(profile.YokoIdeBottomWatchPercent, 15, 35);
            profile.YokoAutoloadWidth = Math.Clamp(profile.YokoAutoloadWidth, 980, 1800);
            profile.YokoAutoloadHeight = Math.Clamp(profile.YokoAutoloadHeight, 620, 1200);
        }
```


<a id="helper-35dcfb73b56513e6"></a>
## `ClassicUO.Game.GameActions.RequestPartyInviteByTarget`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:564`.

`public static void RequestPartyInviteByTarget()`

**Результат:** `void`.

**Вызовы:** `Socket.Send_PartyInviteRequest`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyInviteByTarget()
        {
            Socket.Send_PartyInviteRequest();
        }
```

<a id="helper-3762872d9bf17b0c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:824`.

`public int AttackLast()`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { LastTargetInfo last = _world.TargetManager.LastTargetInfo; if (!last.IsEntity) return 0; GameActions.Attack(_world, last.Serial); return 1; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { LastTargetInfo last = _world.TargetManager.LastTargetInfo; if (!last.IsEntity) return 0; GameActions.Attack(_world, last.Serial); return 1; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.Attack`](RU-Runtime-Helpers-B#helper-bae6455f81a15f1e): `GameActions.Attack(_world, last.Serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int AttackLast() => Invoke(() =>

        {

            LastTargetInfo last = _world.TargetManager.LastTargetInfo;

            if (!last.IsEntity)

                return 0;



            GameActions.Attack(_world, last.Serial);

            return 1;

        });
```

<a id="helper-3ca1db594292222e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `spellId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2452`.

`public int Cast(int spellId)`

**Результат:** `int`.

**Результат:** `0`; `1`.

**Вызовы:** `IsOnline`, `Dead`, `Invoke`.

**Условия:** `spellId <= 0 || IsOnline() == 0 || Dead() != 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#helper-c5014b34d35385e7): `IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](RU-Runtime-Helpers-C#helper-c9210c4308db32c5): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.CastSpell`](RU-Runtime-Helpers-C#helper-cd6399ec010df0cb): `GameActions.CastSpell(ToClassicUOCastIndex(spellId))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToClassicUOCastIndex`](RU-Runtime-Helpers-6#helper-6396faf76b8c66a5): `ToClassicUOCastIndex(spellId)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Cast(int spellId)

        {

            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)

                return 0;

            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));

            return 1;

        }
```

<a id="helper-3c55a22e7586f433"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`

Возвращает значение выражения ниже.

**Параметры:** `currentX`, `currentY`, `currentZ`, `destinationX`, `destinationY`, `map`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3660`.

`public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map)`

**Результат:** `int[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex) { return new[] { 0, currentZ }; } // Validate before the identity shortcut and before coordinate arithmetic. // Otherwise an absent map cell can report success without touching terrain. int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize; if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2 || blocks[map, 0] <= 0 || blocks[map, 1] <= 0 || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1] || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1]) return new[] { 0, currentZ }; int deltaX = destinationX - currentX; int deltaY = destinationY - currentY; if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1) return new[] { 0, currentZ }; int dx = Math.Sign(deltaX); int dy = Math.Sign(deltaY); int direction = dx == 0 ? (dy < 0 ? 0 : dy > 0 ? 4 : -1) : dy == 0 ? (dx > 0 ? 2 : 6) : dx > 0 ? (dy < 0 ? 1 : 3) : (dy > 0 ? 5 : 7); if (direction < 0) return new[] { 1, currentZ }; Direction actualDirection = (Direction)direction; int x = currentX; int y = currentY; sbyte z = (sbyte)currentZ; bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z) && x == destinationX && y == destinationY; return new[] { passable ? 1 : 0, (int)z }; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex) { return new[] { 0, currentZ }; } // Validate before the identity shortcut and before coordinate arithmetic. // Otherwise an absent map cell can report success without touching terrain. int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize; if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2 || blocks[map, 0] <= 0 || blocks[map, 1] <= 0 || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1] || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1]) return new[] { 0, currentZ }; int deltaX = destinationX - currentX; int deltaY = destinationY - currentY; if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1) return new[] { 0, currentZ }; int dx = Math.Sign(deltaX); int dy = Math.Sign(deltaY); int direction = dx == 0 ? (dy < 0 ? 0 : dy > 0 ? 4 : -1) : dy == 0 ? (dx > 0 ? 2 : 6) : dx > 0 ? (dy < 0 ? 1 : 3) : (dy > 0 ? 5 : 7); if (direction < 0) return new[] { 1, currentZ }; Direction actualDirection = (Direction)direction; int x = currentX; int y = currentY; sbyte z = (sbyte)currentZ; bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z) && x == destinationX && y == destinationY; return new[] { passable ? 1 : 0, (int)z }; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>

        {

            if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex)

            {

                return new[] { 0, currentZ };

            }



            // Validate before the identity shortcut and before coordinate arithmetic.

            // Otherwise an absent map cell can report success without touching terrain.

            int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;

            if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue

                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue

                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue

                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2

                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0

                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]

                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1])

                return new[] { 0, currentZ };



            int deltaX = destinationX - currentX;

            int deltaY = destinationY - currentY;

            if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1)

                return new[] { 0, currentZ };



            int dx = Math.Sign(deltaX);

            int dy = Math.Sign(deltaY);

            int direction = dx == 0

                ? (dy < 0 ? 0 : dy > 0 ? 4 : -1)

                : dy == 0

                    ? (dx > 0 ? 2 : 6)

                    : dx > 0

                        ? (dy < 0 ? 1 : 3)

                        : (dy > 0 ? 5 : 7);

            if (direction < 0) return new[] { 1, currentZ };



            Direction actualDirection = (Direction)direction;

            int x = currentX;

            int y = currentY;

            sbyte z = (sbyte)currentZ;

            bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z)

                && x == destinationX && y == destinationY;

            return new[] { passable ? 1 : 0, (int)z };

        });
```

<a id="helper-385eb9360b147d46"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `actionIndex`, `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1499`.

`public void ClientMarkChar(int actionIndex, int id)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (actionIndex is 1 or 3) { _world.TargetManager.LastTargetInfo.SetEntity((uint)id); } if (actionIndex is 2 or 3) { _world.TargetManager.LastAttack = (uint)id; } if (actionIndex < 1 || actionIndex > 3) { Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)"); } })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (actionIndex is 1 or 3) { _world.TargetManager.LastTargetInfo.SetEntity((uint)id); } if (actionIndex is 2 or 3) { _world.TargetManager.LastAttack = (uint)id; } if (actionIndex < 1 || actionIndex > 3) { Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)"); } })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>

        {

            if (actionIndex is 1 or 3)

            {

                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);

            }

            if (actionIndex is 2 or 3)

            {

                _world.TargetManager.LastAttack = (uint)id;

            }

            if (actionIndex < 1 || actionIndex > 3)

            {

                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");

            }

        });
```

<a id="helper-3422af6b90270cdd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:184`.

`public string ClientPath`

**Результат:** `string`.

**Результат:** `CUOEnviroment.ExecutablePath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string ClientPath => CUOEnviroment.ExecutablePath;
```

<a id="helper-3e7af55ca025133f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`

Возвращает значение выражения ниже.

**Параметры:** `types`, `colors`, `containers`, `recursive`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2713`.

`public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); HashSet<ushort> wantedTypes = BuildFindIdentityMask(types); HashSet<ushort> wantedColors = BuildFindIdentityMask(colors); int[] wantedContainers = containers == null || containers.Length == 0 ? new[] { -1 } : containers; int effectiveRange = ResolveFindRange(State.FindDistance); foreach (Item item in _world.Items.Values) { if (!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes) || !wantedContainers.Any(container => MatchesFindContainer(item, container, effectiveRange, recursive))) { continue; } RegisterFound(item); } if (wantedContainers.Any(IsGroundFindContainer)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)) { continue; } RegisterFound(mobile); } } return _findItem; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); HashSet<ushort> wantedTypes = BuildFindIdentityMask(types); HashSet<ushort> wantedColors = BuildFindIdentityMask(colors); int[] wantedContainers = containers == null || containers.Length == 0 ? new[] { -1 } : containers; int effectiveRange = ResolveFindRange(State.FindDistance); foreach (Item item in _world.Items.Values) { if (!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes) || !wantedContainers.Any(container => MatchesFindContainer(item, container, effectiveRange, recursive))) { continue; } RegisterFound(item); } if (wantedContainers.Any(IsGroundFindContainer)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)) { continue; } RegisterFound(mobile); } } return _findItem; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](RU-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BuildFindIdentityMask`](RU-Runtime-Helpers-9#helper-96667aa95b5e28a8): `BuildFindIdentityMask(types)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BuildFindIdentityMask`](RU-Runtime-Helpers-9#helper-96667aa95b5e28a8): `BuildFindIdentityMask(colors)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`](RU-Runtime-Helpers-A#helper-aa4f8d1550616c58): `ResolveFindRange(State.FindDistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](RU-Runtime-Helpers-E#helper-e34580175037abcd): `MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](RU-Runtime-Helpers-B#helper-bb55b71da8d952dc): `MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(item)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(item)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`](RU-Runtime-Helpers-0#helper-087a9041e28ceb07): `MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`](RU-Runtime-Helpers-8#helper-8ebb5cf079577d68): `MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                HashSet<ushort> wantedTypes = BuildFindIdentityMask(types);

                HashSet<ushort> wantedColors = BuildFindIdentityMask(colors);

                int[] wantedContainers = containers == null || containers.Length == 0 ? new[] { -1 } : containers;

                int effectiveRange = ResolveFindRange(State.FindDistance);



                foreach (Item item in _world.Items.Values)

                {

                    if (!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes)

                        || !wantedContainers.Any(container => MatchesFindContainer(item, container, effectiveRange, recursive)))

                    {

                        continue;

                    }



                    RegisterFound(item);

                }



                if (wantedContainers.Any(IsGroundFindContainer))

                {

                    foreach (Mobile mobile in _world.Mobiles.Values)

                    {

                        if (!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes))

                        {

                            continue;

                        }



                        RegisterFound(mobile);

                    }

                }



                return _findItem;

            });

        }
```

<a id="helper-317a2f2f2d849370"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3884`.

`public int GetAutoSellDelay()`

**Результат:** `int`.

**Результат:** `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

<a id="helper-37c73cf1b3760623"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3891`.

`public string[] GetBuffBarInfo()`

**Результат:** `string[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player?.BuffIcons.Values .Select(buff => string.Join("|", (int)buff.Type, buff.Graphic, buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks), buff.Text ?? string.Empty)) .ToArray() ?? Array.Empty<string>())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player?.BuffIcons.Values .Select(buff => string.Join("|", (int)buff.Type, buff.Graphic, buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks), buff.Text ?? string.Empty)) .ToArray() ?? Array.Empty<string>())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values

            .Select(buff => string.Join("|",

                (int)buff.Type,

                buff.Graphic,

                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),

                buff.Text ?? string.Empty))

            .ToArray() ?? Array.Empty<string>());
```

<a id="helper-352001114b04db6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`

Возвращает значение выражения ниже.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3039`.

`public string[] GetGumpButtonsDescription(int index)`

**Результат:** `string[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump) .Where(IsButtonControl).Select(DescribeControl).ToArray(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump) .Where(IsButtonControl).Select(DescribeControl).ToArray(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](RU-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](RU-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump)

                .Where(IsButtonControl).Select(DescribeControl).ToArray();

        });
```

<a id="helper-335a7ffc7dec04ca"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalText`

Возвращает значение выражения ниже.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2169`.

`public string GetJournalText(int index)`

**Результат:** `string`.

**Результат:** `GetJournalEntry(index)?.Text ?? string.Empty`.

**Вызовы:** `GetJournalEntry`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](RU-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index) => GetJournalEntry(index)?.Text ?? string.Empty;
```

<a id="helper-3063d097ac255001"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`, `map`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3646`.

`public int GetSurfaceZ(int x, int y, int map)`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetSurfaceZ: map {map} is not the currently loaded map {_world.MapIndex}"); return 0; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) return land.AverageZ; } return 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetSurfaceZ: map {map} is not the currently loaded map {_world.MapIndex}"); return 0; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) return land.AverageZ; } return 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetSurfaceZ: map {map} is not the currently loaded map {_world.MapIndex}")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetSurfaceZ(int x, int y, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetSurfaceZ: map {map} is not the currently loaded map {_world.MapIndex}");

                return 0;

            }



            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Land land) return land.AverageZ;

            }

            return 0;

        });
```

<a id="helper-3b3a2e4bb1083701"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`

Возвращает значение выражения ниже.

**Параметры:** `group`, `tileId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3763`.

`public string GetTileDataName(int group, int tileId)`

**Результат:** `string`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty; if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty; return string.Empty; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty; if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty; return string.Empty; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetTileDataName(int group, int tileId) => Invoke(() =>

        {

            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)

                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;

            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)

                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;

            return string.Empty;

        });
```

<a id="helper-3381bc5a5da7d9bf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`, `map`, `tileStart`, `tileEnd`, `uoPath`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3790`.

`public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath)`

**Результат:** `int[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } var result = new List<int>(); for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile.Graphic < tileStart || tile.Graphic > tileEnd) continue; result.Add(tile.Graphic); result.Add(tile.X); result.Add(tile.Y); result.Add(tile.Z); } return result.ToArray(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } var result = new List<int>(); for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile.Graphic < tileStart || tile.Graphic > tileEnd) continue; result.Add(tile.Graphic); result.Add(tile.X); result.Add(tile.Y); result.Add(tile.Z); } return result.ToArray(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");

                return Array.Empty<int>();

            }

            var result = new List<int>();

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)

                    continue;

                result.Add(tile.Graphic);

                result.Add(tile.X);

                result.Add(tile.Y);

                result.Add(tile.Z);

            }

            return result.ToArray();

        });
```

<a id="helper-39519c232bd67abc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:142`.

`public int LastStatus`

**Результат:** `int`.

**Результат:** `Invoke(() => unchecked((int)_world.LastStatus))`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => unchecked((int)_world.LastStatus))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => unchecked((int)_world.LastStatus))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastStatus => Invoke(() => unchecked((int)_world.LastStatus));
```

<a id="helper-3233fd8bd13bf59f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:159`.

`public int Mana`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.Mana ?? 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Mana ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Mana ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Mana => Invoke(() => CurrentPlayer?.Mana ?? 0);
```

<a id="helper-3e5bed6dcd51e7e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `delayMs`, `quantity`, `type`, `price`, `destination`, `x`, `y`, `z`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1445`.

`public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.CancelVendorPrices(); _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.CancelVendorPrices(); _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.CancelVendorPrices`](RU-Runtime-Helpers-A#helper-ada81dc119967e82): `_manager.CancelVendorPrices()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)

            => Invoke(() =>

            {

                _manager.CancelVendorPrices();

                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);

            });
```

<a id="helper-3b0194126ceaafa7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:161`.

`public int MaxWeight`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.WeightMax ?? 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.WeightMax ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.WeightMax ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight => Invoke(() => CurrentPlayer?.WeightMax ?? 0);
```

<a id="helper-325b0fc7a7004202"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `direction`, `speed`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1779`.

`public void MoveBoat(int direction, int speed)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void MoveBoat(int direction, int speed) => Invoke(() =>

            _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))));
```

<a id="helper-36856a299c9b6306"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `filePath`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2018`.

`public void OpenIDE(string filePath)`

**Результат:** `void`.

**Вызовы:** `string.IsNullOrWhiteSpace`, `Path.IsPathRooted`, `Path.Combine`, `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => YokoScriptEditorGump.Open(_world, requested))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => YokoScriptEditorGump.Open(_world, requested))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.UI.Gumps.YokoScriptEditorGump.Open`](RU-Runtime-Helpers-B#helper-b8575291c9fbd169): `YokoScriptEditorGump.Open(_world, requested)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(string filePath)

        {

            string requested = string.IsNullOrWhiteSpace(filePath)

                ? null

                : Path.IsPathRooted(filePath) ? filePath : Path.Combine(_manager.AutoloadPath, filePath);

            Invoke(() => YokoScriptEditorGump.Open(_world, requested));

        }
```

<a id="helper-37aafedad230a938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1531`.

`public void RClick(int x, int y)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](RU-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](RU-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0008, 0x0010)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0008, 0x0010);

        });
```

<a id="helper-317327557b75a109"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3811`.

`public void RemoveUserStatic(int id)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.RemoveUserStatic(id))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.RemoveUserStatic(id))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RemoveUserStatic`](RU-Runtime-Helpers-C#helper-c374fa5a922418c9): `_manager.RemoveUserStatic(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void RemoveUserStatic(int id) => Invoke(() => _manager.RemoveUserStatic(id));
```

<a id="helper-33453f381be53e7c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`

Возвращает значение выражения ниже.

**Параметры:** `command`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4238`.

`private static GameController RequireGameView(string command)`

**Результат:** `GameController`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static GameController RequireGameView(string command) => Client.Game

            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

<a id="helper-3d375a1f8be97ca8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`

Разбирает или находит значение аргумента по правилам, показанным в коде.

**Параметры:** `abilityNameOrId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2423`.

`public int ResolveAbility(string abilityNameOrId)`

**Результат:** `int`.

**Результат:** `ResolveClassicUOAbilityId(abilityNameOrId)`.

**Вызовы:** `ResolveClassicUOAbilityId`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOAbilityId`](RU-Runtime-Helpers-B#helper-b083f7323bfa4e89): `ResolveClassicUOAbilityId(abilityNameOrId)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

<a id="helper-3323251b48c006f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`

Разбирает или находит значение аргумента по правилам, показанным в коде.

**Параметры:** `spellNameOrId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2375`.

`internal static int ResolveClassicUOSpellId(string spellNameOrId)`

**Результат:** `int`.

**Результат:** `numericSpell != null && numericSpell.ID == numericId ? numericId : 0`; `0`; `spell.ID`.

**Вызовы:** `(spellNameOrId ?? string.Empty).Trim`, `int.TryParse`, `SpellDefinition.FullIndexGetSpell`, `NormalizeSpellName`, `EnumerateClassicUOSpells`.

**Условия:** `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`; `normalized.Length == 0`; `NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static int ResolveClassicUOSpellId(string spellNameOrId)

        {

            string requested = (spellNameOrId ?? string.Empty).Trim();

            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))

            {

                SpellDefinition numericSpell = SpellDefinition.FullIndexGetSpell(numericId);

                return numericSpell != null && numericSpell.ID == numericId ? numericId : 0;

            }



            string normalized = NormalizeSpellName(requested);

            if (normalized.Length == 0)

                return 0;



            foreach (SpellDefinition spell in EnumerateClassicUOSpells())

            {

                if (NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized)

                    return spell.ID;

            }



            return 0;

        }
```

<a id="helper-37b931df20630f69"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `value`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3885`.

`public void SetAutoSellDelay(int value)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) return; ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue); ProfileManager.SaveCurrentProfile(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) return; ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue); ProfileManager.SaveCurrentProfile(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](RU-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellDelay(int value) => Invoke(() =>

        {

            if (ProfileManager.CurrentProfile == null) return;

            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);

            ProfileManager.SaveCurrentProfile();

        });
```

<a id="helper-3faa5230498c7973"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `length`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3900`.

`public void SetJournalLength(int length)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetJournalLength(length))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetJournalLength(length))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetJournalLength`](RU-Runtime-Helpers-C#helper-cbc72c0261a8d1b6): `_manager.SetJournalLength(length)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

<a id="helper-3943568c1fcaa32b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:605`.

`public int StealthCnt()`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !player.IsHidden) { _stealthCount = 0; _lastStealthX = player?.X ?? -1; _lastStealthY = player?.Y ?? -1; return 0; } if (_lastStealthX >= 0 && _lastStealthY >= 0) { _stealthCount += Math.Max(Math.Abs(player.X - _lastStealthX), Math.Abs(player.Y - _lastStealthY)); } _lastStealthX = player.X; _lastStealthY = player.Y; return _stealthCount; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !player.IsHidden) { _stealthCount = 0; _lastStealthX = player?.X ?? -1; _lastStealthY = player?.Y ?? -1; return 0; } if (_lastStealthX >= 0 && _lastStealthY >= 0) { _stealthCount += Math.Max(Math.Abs(player.X - _lastStealthX), Math.Abs(player.Y - _lastStealthY)); } _lastStealthX = player.X; _lastStealthY = player.Y; return _stealthCount; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => Invoke(() =>

        {

            PlayerMobile player = _world.Player;

            if (player == null || !player.IsHidden)

            {

                _stealthCount = 0;

                _lastStealthX = player?.X ?? -1;

                _lastStealthY = player?.Y ?? -1;

                return 0;

            }



            if (_lastStealthX >= 0 && _lastStealthY >= 0)

            {

                _stealthCount += Math.Max(Math.Abs(player.X - _lastStealthX), Math.Abs(player.Y - _lastStealthY));

            }

            _lastStealthX = player.X;

            _lastStealthY = player.Y;

            return _stealthCount;

        });
```

<a id="helper-37051420ade6521c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1781`.

`public void StopBoat()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void StopBoat() => Invoke(() =>

            _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0));
```

<a id="helper-316ddc6a2743f0f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3903`.

`public void Track(int x, int y)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Track(int x, int y) => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y));
```

<a id="helper-30d163f0a3f82410"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`

Возвращает значение выражения ниже.

**Параметры:** `windowIndex`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:651`.

`public string TradeName(int windowIndex)`

**Результат:** `string`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return gump?.OpponentName ?? string.Empty; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return gump?.OpponentName ?? string.Empty; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](RU-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(windowIndex)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string TradeName(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return gump?.OpponentName ?? string.Empty;

        });
```

<a id="helper-300738f8b2e1d3f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1610`.

`public void UsePrimaryAbility()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.UsePrimaryAbility(_world))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.UsePrimaryAbility(_world))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.UsePrimaryAbility`](RU-Runtime-Helpers-2#helper-22a8303679c3cd2e): `GameActions.UsePrimaryAbility(_world)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void UsePrimaryAbility() => Invoke(() => GameActions.UsePrimaryAbility(_world));
```

<a id="helper-3d478c40d0adc9f0"></a>
## `ClassicUO.Game.Scenes.LoginScene.ResolveReconnectPassword`

Разбирает или находит значение аргумента по правилам, показанным в коде.

**Параметры:** `account`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs:339`.

`internal static string ResolveReconnectPassword(string account)`

**Результат:** `string`.

**Результат:** `Crypter.Decrypt(_cachedPassword)`; `Crypter.Decrypt(Settings.GlobalSettings.Password)`; `string.Empty`.

**Вызовы:** `string.Equals`, `Crypter.Decrypt`.

**Условия:** `_hasCachedCredentials
                && string.Equals(account, _cachedAccount, StringComparison.Ordinal)`; `string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static string ResolveReconnectPassword(string account)
        {
            if (_hasCachedCredentials
                && string.Equals(account, _cachedAccount, StringComparison.Ordinal))
            {
                return Crypter.Decrypt(_cachedPassword);
            }

            if (string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal))
                return Crypter.Decrypt(Settings.GlobalSettings.Password);

            return string.Empty;
        }
```

<a id="helper-3fa4f449936d4630"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.RemoveYokoMapFigure`

Возвращает значение выражения ниже.

**Параметры:** `figureId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:95`.

`internal static int RemoveYokoMapFigure(int figureId)`

**Результат:** `int`.

**Результат:** `_yokoMapFigures.Remove(figureId) ? 1 : 0`.

**Вызовы:** `_yokoMapFigures.Remove`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static int RemoveYokoMapFigure(int figureId) => _yokoMapFigures.Remove(figureId) ? 1 : 0;
```

<a id="helper-30ca52745a44fe4b"></a>
## `ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `world`, `lines`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/YokoTextWindowGump.cs:46`.

`internal static YokoTextWindowGump Show(World world, IReadOnlyList<string> lines)`

**Результат:** `YokoTextWindowGump`.

**Результат:** `gump`.

**Вызовы:** `UIManager.GetGump<YokoTextWindowGump>`, `UIManager.Add`, `gump.SetLines`, `gump.SetInScreen`, `gump.BringOnTop`.

**Условия:** `gump == null || gump.IsDisposed`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static YokoTextWindowGump Show(World world, IReadOnlyList<string> lines)
        {
            YokoTextWindowGump gump = UIManager.GetGump<YokoTextWindowGump>();
            if (gump == null || gump.IsDisposed)
            {
                gump = new YokoTextWindowGump(world);
                UIManager.Add(gump);
            }
            gump.SetLines(lines);
            gump.SetInScreen();
            gump.BringOnTop();
            return gump;
        }
```

<a id="helper-3eaa5219448f6758"></a>
## `ClassicUO.Game.World.RemoveItemFromContainer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `obj`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/World.cs:604`.

`public void RemoveItemFromContainer(Item obj)`

**Результат:** `void`.

**Вызовы:** `SerialHelper.IsMobile`, `UIManager.GetGump<PaperDollGump>`, `.RequestUpdateContents`, `SerialHelper.IsItem`, `UIManager.GetGump<ContainerGump>`, `Get`, `container.Remove`, `obj.RemoveFromTile`.

**Условия:** `containerSerial != 0xFFFF_FFFF`; `SerialHelper.IsMobile(containerSerial)`; `SerialHelper.IsItem(containerSerial)`; `container != null`.

**Вызовы:**
- [`ClassicUO.Game.SerialHelper.IsMobile`](RU-Runtime-Helpers-6#helper-63ed1fa127b36fd3): `SerialHelper.IsMobile(containerSerial)`.
- [`ClassicUO.Game.Managers.UIManager.GetGump`](RU-Runtime-Helpers-7#helper-71c69994389db7f5): `UIManager.GetGump<PaperDollGump>(containerSerial)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.UIManager.GetGump`](RU-Runtime-Helpers-D#helper-d385a7d6cddfdb1b): `UIManager.GetGump<PaperDollGump>(containerSerial)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.SerialHelper.IsItem`](RU-Runtime-Helpers-E#helper-e74b2c6236acd8dc): `SerialHelper.IsItem(containerSerial)`.
- [`ClassicUO.Game.Managers.UIManager.GetGump`](RU-Runtime-Helpers-7#helper-71c69994389db7f5): `UIManager.GetGump<ContainerGump>(containerSerial)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.UIManager.GetGump`](RU-Runtime-Helpers-D#helper-d385a7d6cddfdb1b): `UIManager.GetGump<ContainerGump>(containerSerial)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.World.Get`](RU-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `Get(containerSerial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void RemoveItemFromContainer(Item obj)

        {

            uint containerSerial = obj.Container;



            // if entity is running the "dying" animation we have to reset container too.

            // SerialHelper.IsValid(containerSerial) is not ideal in this case

            if (containerSerial != 0xFFFF_FFFF)

            {

                if (SerialHelper.IsMobile(containerSerial))

                {

                    UIManager.GetGump<PaperDollGump>(containerSerial)?.RequestUpdateContents();

                }

                else if (SerialHelper.IsItem(containerSerial))

                {

                    UIManager.GetGump<ContainerGump>(containerSerial)?.RequestUpdateContents();

                }



                Entity container = Get(containerSerial);



                if (container != null)

                {

                    container.Remove(obj);

                }



                obj.Container = 0xFFFF_FFFF;

            }



            obj.Next = null;

            obj.Previous = null;

            obj.RemoveFromTile();

        }
```

<a id="helper-300ad5ea123b474b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`

Возвращает значение выражения ниже.

**Параметры:** `name`, `argumentCount`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5288`.

`public int ApiSignatureExists(string name, int argumentCount)`

**Результат:** `int`.

**Результат:** `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0`.

**Вызовы:** `metadata.NativeSubrutineExists`, `NormalizeApiName`.

**Вызовы:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](RU-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](RU-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<a id="helper-326cd9f5f9963fb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`

Возвращает значение выражения ниже.

**Параметры:** `kind`, `serial`, `graphic`, `x`, `y`, `z`, `hue`, `group`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6421`.

`private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)`

**Результат:** `InjectionValue`.

**Вызовы:** `bridge.GetTileDataProperties`, `Array.Empty<int>`, `bridge.GetTileFlags`, `bridge.GetTileDataName`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](RU-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(group, graphic)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](RU-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(group, graphic)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](RU-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(group, graphic)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)

        {

            int[] properties = bridge.GetTileDataProperties(group, graphic) ?? Array.Empty<int>();

            int layer = group == 0 || properties.Length < 2 ? 0 : properties[1];

            int height = group == 0 || properties.Length < 7 ? 0 : properties[6];

            return new InjectionValue(new[]

            {

                new InjectionValue(kind), new InjectionValue(serial), new InjectionValue(graphic),

                new InjectionValue(x), new InjectionValue(y), new InjectionValue(z), new InjectionValue(hue),

                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, graphic))),

                new InjectionValue(bridge.GetTileDataName(group, graphic)),

                new InjectionValue(layer), new InjectionValue(height)

            });

        }
```

<a id="helper-3355be612a124ba3"></a>
## `InjectionScript.Runtime.InjectionApiUO.CastAtTarget`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `spellName`, `target`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5958`.

`private int CastAtTarget(InjectionValue spellName, InjectionValue target)`

**Результат:** `int`.

**Результат:** `0`; `accepted`.

**Вызовы:** `ConvertSpellName`, `SystemMessage`, `GetObject`, `WaitTargetObject`, `bridge.Cast`, `Timer`, `bridge.CancelTarget`.

**Условия:** `!spellId.HasValue`; `targetSerial <= 0`; `accepted != 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](RU-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName((string)spellName)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Unknown spell name")`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(target)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: invalid target.")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(targetSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](RU-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(spellId.Value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](RU-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](RU-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int CastAtTarget(InjectionValue spellName, InjectionValue target)

        {

            var spellId = ConvertSpellName((string)spellName);

            if (!spellId.HasValue)

            {

                SystemMessage("Unknown spell name");

                return 0;

            }



            int targetSerial = GetObject(target);

            if (targetSerial <= 0)

            {

                SystemMessage("UO.Cast: invalid target.");

                return 0;

            }



            // The target cursor must be prepared before ClassicUO sends the cast.

            // Fast shards can return the cursor immediately, so queuing it after

            // Cast would intermittently miss the target.

            WaitTargetObject(targetSerial);

            int accepted = bridge.Cast(spellId.Value);

            if (accepted != 0)

                ticksSpell = Timer();

            else

                bridge.CancelTarget();

            return accepted;

        }
```

<a id="helper-37be45f6071c39dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `fromX`, `fromY`, `fromZ`, `toX`, `toY`, `toZ`, `map`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2079`.

`private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)`

**Результат:** `bool`.

**Результат:** `false`; `x == toX && y == toY && Math.Abs((long)z - toZ) <= 20`.

**Вызовы:** `Math.Abs`, `state.BadLocations.Contains`, `bridge.CheckWorldStep`, `bridge.CheckLosCell`.

**Условия:** `fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue`; `twice > -dy`; `twice < dx`; `state.BadLocations.Contains(x + "," + y)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](RU-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(oldX, oldY, z, x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell`](RU-Runtime-Helpers-2#helper-291d8d111c8c766d): `bridge.CheckLosCell(x, y, z, map, losOptions)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell`](RU-Runtime-Helpers-2#helper-291d8d111c8c766d): `bridge.CheckLosCell(x, oldY, z, map, losOptions)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell`](RU-Runtime-Helpers-2#helper-291d8d111c8c766d): `bridge.CheckLosCell(oldX, y, z, map, losOptions)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)

        {

            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue)

                return false;

            int x = fromX;

            int y = fromY;

            int z = fromZ;

            int dx = Math.Abs(toX - fromX);

            int dy = Math.Abs(toY - fromY);

            int sx = fromX < toX ? 1 : -1;

            int sy = fromY < toY ? 1 : -1;

            int error = dx - dy;

            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)

            {

                int oldX = x;

                int oldY = y;

                int twice = error * 2;

                if (twice > -dy) { error -= dy; x += sx; }

                if (twice < dx) { error += dx; y += sy; }

                if (state.BadLocations.Contains(x + "," + y)) return false;

                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);

                if (step.Length == 0 || step[0] == 0) return false;

                if (step.Length > 1) z = step[1];



                int losOptions = state.LosOptions;

                if (losOptions != 0)

                {

                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)

                        return false;



                    // Sphere corner-check compatibility: for diagonal ray steps,

                    // optionally require both adjacent cardinal cells to remain clear.

                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)

                    {

                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0

                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)

                            return false;

                    }

                }

            }

            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;

        }
```

<a id="helper-333d17afc18c5d7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactStepQ`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2298`.

`private int CompactStepQ(InjectionValue[] values)`

**Результат:** `int`.

**Результат:** `-1`; `bridge.StepQueued(direction, running)`; `bridge.StepControlled(direction, running, timeout, queue, waitForAck)`.

**Вызовы:** `bridge.IsOnline`, `NumberConversions.ToInt`, `ToBoolean`, `Math.Max`, `bridge.TryOpenDoorForStep`, `bridge.OpenDoor`, `bridge.StepQueued`, `bridge.StepControlled`.

**Условия:** `values == null || values.Length < 2 || values.Length > 5`; `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `state.MoveOpenDoor != 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryOpenDoorForStep`](RU-Runtime-Helpers-B#helper-b3fbce0c537d7d22): `bridge.TryOpenDoorForStep(direction)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](RU-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepQueued`](RU-Runtime-Helpers-0#helper-0dc4740f8b32d2ac): `bridge.StepQueued(direction, running)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepControlled`](RU-Runtime-Helpers-A#helper-a52b827070bd7eea): `bridge.StepControlled(direction, running, timeout, queue, waitForAck)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactStepQ(InjectionValue[] values)

        {

            if (values == null || values.Length < 2 || values.Length > 5)

                throw new NativeSubrutineException("UO.StepQ expects direction,run[,timeout[,queue[,waitForAck]]].");

            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                return -1;

            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                return -1;



            int direction = NumberConversions.ToInt(values[0]) & 7;

            bool running = ToBoolean(values[1]);

            int timeout = values.Length > 2 ? Math.Max(0, NumberConversions.ToInt(values[2])) : 0;

            bool queue = values.Length <= 3 || ToBoolean(values[3]);

            bool waitForAck = values.Length > 4 && ToBoolean(values[4]);



            state.LastStepUsedDoor = 0;

            if (state.MoveOpenDoor != 0)

            {

                state.LastStepUsedDoor = bridge.TryOpenDoorForStep(direction);

                if (state.LastStepUsedDoor == 0)

                    bridge.OpenDoor();

            }

            if (values.Length <= 2)

                return bridge.StepQueued(direction, running);

            return bridge.StepControlled(direction, running, timeout, queue, waitForAck);

        }
```

<a id="helper-3a9452d01780895a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Возвращает значение выражения ниже.

**Параметры:** `type`, `color`, `container`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5312`.

`public int Count(InjectionValue type, InjectionValue color, InjectionValue container)`

**Результат:** `int`.

**Результат:** `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.

**Вызовы:** `Count`, `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](RU-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<a id="helper-35cf24539e81de11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `index`, `fields`, `figureText`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1159`.

`bool TryMapFigureArg(int index, out int[] fields, out string figureText)`

**Результат:** `bool`.

**Результат:** `false`; `true`.

**Вызовы:** `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `(value.String ?? string.Empty).Split`, `raw.Select(part => new InjectionValue(part)).ToArray`, `raw.Select`, `NumberConversions.TryStr2Int`, `NumberConversions.ToInt`, `parts[10].ToString`.

**Условия:** `index >= arguments.Length`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String`; `parts.Length < 9`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(parts[i].String, out fields[i])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(parts[i])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(parts[9].String, out fields[9])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(parts[9])`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `parts[10].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
bool TryMapFigureArg(int index, out int[] fields, out string figureText)
            {
                fields = Array.Empty<int>();
                figureText = string.Empty;
                if (index >= arguments.Length)
                    return false;

                InjectionValue value = arguments[index];
                InjectionValue[] parts;
                if (value.Kind == InjectionValueKind.Array)
// …
                else if (value.Kind == InjectionValueKind.String)
// …
                    return false;
// …
                if (parts.Length < 9)
                    return false;
// …
                    if (parts[i].Kind == InjectionValueKind.String)
// …
                        if (!NumberConversions.TryStr2Int(parts[i].String, out fields[i]))
                            return false;
// …
                if (parts.Length > 9)
// …
                    if (parts[9].Kind == InjectionValueKind.String)
// …
                        if (!NumberConversions.TryStr2Int(parts[9].String, out fields[9]))
                            return false;
// …
                if (parts.Length > 10)
// …
                return true;
// …
```

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

<a id="helper-32ffd4a835a5d606"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1538`.

**Результат:** `new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](RU-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-3cd9c5950d82e4d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1818`.

**Результат:** `new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](RU-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<a id="helper-3c581e99cee5b27f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1646`.

**Результат:** `new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](RU-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-306d12871cfc2393"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1609`.

**Результат:** `InjectionValue.Unit`.

**Условия:** `bridge is IApiGumpAccess gumpAccess`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](RU-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-370b10fb1e8f9df6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1492`.

**Результат:** `new InjectionValue(bridge.Dexterity)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](RU-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<a id="helper-302da9162eb9d8ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1616`.

**Результат:** `new InjectionValue(bridge.DragItem(Arg(0), Arg(1)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](RU-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<a id="helper-37f9ac3837ce0734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1617`.

**Результат:** `new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](RU-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-32658dbfd60faba1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1389`.

**Результат:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](RU-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3787d50e993604b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1598`.

**Результат:** `new InjectionValue(bridge.GetGumpCount())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](RU-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<a id="helper-3dea6746a82d7400"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1449`.

**Результат:** `new InjectionValue(value)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](RU-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-30b91a6684eafd46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1337`.

**Результат:** `new InjectionValue(state.RunMountTimer)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<a id="helper-360b98374ee0570c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1509`.

**Результат:** `new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](RU-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<a id="helper-3ee46aa96884a1b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1391`.

**Результат:** `new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](RU-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3cd57e690d4f6d37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1274`.

**Результат:** `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)))`.

**Условия:** `arguments.Length > 3`; `arguments.Length > 2`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](RU-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](RU-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](RU-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a id="helper-39f3a6828881564b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1700`.

**Результат:** `new InjectionValue(bridge.InParty())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](RU-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<a id="helper-31ceefd5d2745d00"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1513`.

**Результат:** `new InjectionValue(bridge.IsHouse(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](RU-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<a id="helper-3168d49df456227a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2033`.

**Результат:** `new InjectionValue(GetJournalText(Arg(0)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](RU-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a id="helper-30302ce04e3fb103"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1493`.

**Результат:** `new InjectionValue(bridge.MaxMana)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](RU-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<a id="helper-3eee58472c3d56a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1904`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](RU-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-375a2e2749cb27c5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1731`.

**Результат:** `new InjectionValue(removed)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](RU-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<a id="helper-3681766f89a6de1f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1629`.

**Результат:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](RU-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](RU-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<a id="helper-30393936340ab850"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2934`.

**Условия:** `arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](RU-Runtime-Helpers-F#helper-fd3614fee3c8d926): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](RU-Runtime-Helpers-A#helper-ab39ba7d19f5ec47): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "infotile":

                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)

                        break;

                    SystemMessage(bridge.GetTileInfoText(

                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),

                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),

                        bridge.WorldNumber));

                    break;
```

<a id="helper-3f06b7493510c8ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3022`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](RU-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<a id="helper-3a60414d2527c7fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2977`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](RU-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<a id="helper-3990a714d447d5bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3032`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<a id="helper-37309b211b6d5c48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3055`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](RU-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<a id="helper-33895f859f1c4a3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2905`.

**Условия:** `arguments.Length >= 2`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](RU-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a id="helper-37310f1df27789e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Возвращает значение выражения ниже.

**Параметры:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionOrKind`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3663`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)`

**Результат:** `int`.

**Результат:** `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

**Вызовы:** `FindMobile`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](RU-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)

            => FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"));
```

<a id="helper-380ec0ced0eb342f"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Возвращает значение выражения ниже.

**Параметры:** `type`, `color`, `containerId`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4703`.

`public string FindType(int type, int color, int containerId)`

**Результат:** `string`.

**Результат:** `FindType(type, color, containerId, -1, false)`.

**Вызовы:** `FindType`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](RU-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(type, color, containerId, -1, false)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId)

            => FindType(type, color, containerId, -1, false);
```

<a id="helper-3927ec42cdd5cad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFlags`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3880`.

`public int GetFlags(InjectionValue id)`

**Результат:** `int`.

**Результат:** `bridge.GetFlags(GetObject(id))`.

**Вызовы:** `bridge.GetFlags`, `GetObject`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`](RU-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce): `bridge.GetFlags(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

<a id="helper-3a7f7a6a10f3a52f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3716`.

`public string GetGraphics(int id)`

**Результат:** `string`.

**Результат:** `$"0x{bridge.GetGraphics(id):X4}"`.

**Вызовы:** `bridge.GetGraphics`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

<a id="helper-3483b7adf5b7a959"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`, `map`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6273`.

`public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)`

**Результат:** `InjectionValue`.

**Результат:** `ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.

**Вызовы:** `ToArray`, `bridge.GetLandscapeTile`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](RU-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](RU-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<a id="helper-3d1ad995edb94a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3699`.

`public int GetNotoriety(string id)`

**Результат:** `int`.

**Результат:** `GetNotoriety(GetObject(id))`.

**Вызовы:** `GetNotoriety`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](RU-Runtime-Helpers-2#helper-233922806957f2b4): `GetNotoriety(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

<a id="helper-3bb5c75fbeec5653"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3844`.

`public int GetPing()`

**Результат:** `int`.

**Результат:** `bridge.GetPing()`.

**Вызовы:** `bridge.GetPing`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](RU-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a id="helper-379443e621178acc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetShopList`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6438`.

`public InjectionValue GetShopList()`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray())`.

**Вызовы:** `(bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray`, `(bridge.GetShopList() ?? Array.Empty<string>()).Select`, `bridge.GetShopList`, `Array.Empty<string>`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](RU-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<a id="helper-387ce7e60dc28bc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3659`.

`public int GetX()`

**Результат:** `int`.

**Результат:** `GetX("self")`.

**Вызовы:** `GetX`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](RU-Runtime-Helpers-2#helper-27cc446e7a443f4f): `GetX("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```

<a id="helper-3488b2e2badf1f09"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMineTile`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3405`.

`public int IsMineTile(InjectionValue x, InjectionValue y)`

**Результат:** `int`.

**Результат:** `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.

**Вызовы:** `bridge.IsMineTile`, `NumberConversions.ToInt`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](RU-Runtime-Helpers-5#helper-51970045b9265b56): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<a id="helper-3926f7f50155d8c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMoving`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3871`.

`public int IsMoving()`

**Результат:** `int`.

**Результат:** `bridge.IsMoving()`.

**Вызовы:** `bridge.IsMoving`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](RU-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<a id="helper-390b4557b5fb67a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOn`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3627`.

`public void MoveOn()`

**Результат:** `void`.

**Вызовы:** `bridge.EnableMove`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](RU-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<a id="helper-32a7e0e316faee7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `handler`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6160`.

`private static string NormalizeLegacyEventHandler(string handler)`

**Результат:** `string`.

**Результат:** `value`.

**Вызовы:** `(handler ?? string.Empty).Trim`, `value.StartsWith`, `value.Substring(5).Trim`, `value.Substring`, `value.Substring(6).Trim`.

**Условия:** `value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`; `value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeLegacyEventHandler(string handler)

        {

            string value = (handler ?? string.Empty).Trim();

            if (value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase))

                value = value.Substring(5).Trim();

            else if (value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase))

                value = value.Substring(6).Trim();

            return value;

        }
```

<a id="helper-315706dd791672f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveType`

Разбирает или находит значение аргумента по правилам, показанным в коде.

**Параметры:** `type`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4038`.

`private int ResolveType(InjectionValue type)`

**Результат:** `int`.

**Результат:** `graphic`; `NumberConversions.ToInt(type)`.

**Вызовы:** `state.Types.TryGet`, `NumberConversions.ToInt`.

**Условия:** `type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic)`.

**Вызовы:**
- [`InjectionScript.Runtime.State.NamedTypes.TryGet`](RU-Runtime-Helpers-7#helper-76408205f9d00dfc): `state.Types.TryGet(type.String, out int graphic)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(type)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int ResolveType(InjectionValue type)

        {

            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))

                return graphic;

            return NumberConversions.ToInt(type);

        }
```

<a id="helper-38b2c70842d3db41"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `result`, `pattern`, `ignoreCase`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5578`.

`private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)`

**Результат:** `void`.

**Вызовы:** `SelectJournalEntry`, `reader.ReadJournalSearchResult`, `ReadJournalSnapshot`, `FindJournalPatternId`.

**Условия:** `selectedJournalEntry != null`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](RU-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(result <= 0 ? null : bridge is IApiJournalReader reader ? reader.ReadJournalSearchResult() : ReadJournalSnapshot(result - 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](RU-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(result - 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`](RU-Runtime-Helpers-F#helper-f79bf12bbaa43b6e): `FindJournalPatternId(selectedJournalEntry.Text, pattern, false, ignoreCase)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)

        {

            SelectJournalEntry(result <= 0 ? null : bridge is IApiJournalReader reader

                ? reader.ReadJournalSearchResult() : ReadJournalSnapshot(result - 1));

            if (selectedJournalEntry != null)

                foundedTextId = FindJournalPatternId(selectedJournalEntry.Text, pattern, false, ignoreCase);

        }
```

<a id="helper-31e45ff9f13dd58b"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Возвращает значение выражения ниже.

**Параметры:** `serial`, `gumpId`, `triggerId`, `timeout`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3323`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)`

**Результат:** `int`.

**Вызовы:** `bridge.SendGumpSelect`, `NumberConversions.ToInt`, `Math.Max`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](RU-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(triggerId)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

<a id="helper-3d406969f53fec95"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetClassMask`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `args`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:71`.

`private int SetClassMask(InjectionValue[] args)`

**Результат:** `int`.

**Результат:** `1`.

**Вызовы:** `ReadClassName`, `required.Array.Any`, `required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray`, `required.Array.Select`, `ReadEquipmentGroup`, `groups.Any`.

**Условия:** `groups.Any(group => group.All(forbidden.Contains))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](RU-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`](RU-Runtime-Helpers-E#helper-e006074de6c0411e): `ReadEquipmentGroup(v, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`](RU-Runtime-Helpers-E#helper-e006074de6c0411e): `ReadEquipmentGroup(required, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`](RU-Runtime-Helpers-E#helper-e006074de6c0411e): `ReadEquipmentGroup(args[2], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int SetClassMask(InjectionValue[] args)
        {
            string name = ReadClassName(args[0]);
            InjectionValue required = args[1];
            HashSet<int>[] groups = required.Kind == InjectionValueKind.Array && required.Array.Any(v => v.Kind == InjectionValueKind.Array)
                ? required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray()
                : new[] { ReadEquipmentGroup(required, false) };
            HashSet<int> forbidden = args.Length == 3 ? ReadEquipmentGroup(args[2], true) : new HashSet<int>();
            if (groups.Any(group => group.All(forbidden.Contains)))
                throw new StatementFailedException("ClassMask: a required equipment group is entirely forbidden.");
            // Construct fully before replacing; invalid edits preserve the previous rule.
            var rule = new EquipmentClassRule(groups, forbidden);
            lock (classRulesSync) classRules[name] = rule;
            return 1;
        }
```

<a id="helper-3f3fc06f0774abbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEquip`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `name`, `equipSet`, `supportedLayers`, `successMessage`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5633`.

`private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)`

**Результат:** `void`.

**Вызовы:** `equipSet.Set`, `GetEquips`, `SystemMessage`.

**Вызовы:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetEquips`](RU-Runtime-Helpers-9#helper-9cc85319d5610697): `GetEquips(supportedLayers)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(successMessage)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)

        {

            equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)));



            SystemMessage(successMessage);

        }
```

<a id="helper-3d8a5f52e74cacb2"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4461`.

`public void SetReceivingContainer(int id)`

**Результат:** `void`.

**Вызовы:** `bridge.UnsetReceivingContainer`, `bridge.SetReceivingContainer`.

**Условия:** `id <= 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](RU-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](RU-Runtime-Helpers-D#helper-dea455047ce3c896): `bridge.SetReceivingContainer(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a id="helper-3de91eb0fe7f52a4"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

Возвращает значение выражения ниже.

**Параметры:** `windowIndex`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3392`.

`public int TradeCheck(InjectionValue windowIndex)`

**Результат:** `int`.

**Результат:** `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.

**Вызовы:** `bridge.TradeCheck`, `NumberConversions.ToInt`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](RU-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```

<a id="helper-3e1aa8178a082c81"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeContainer`

Возвращает значение выражения ниже.

**Параметры:** `windowIndex`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3389`.

`public string TradeContainer(InjectionValue windowIndex)`

**Результат:** `string`.

**Результат:** `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.

**Вызовы:** `NumberConversions.ToHex`, `bridge.TradeContainer`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`](RU-Runtime-Helpers-2#helper-278d1f2efa1df76b): `bridge.TradeContainer(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```

<a id="helper-3ebd18055033b48c"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkill`

Возвращает значение выражения ниже.

**Параметры:** `skillName`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5853`.

`public int UseSkill(string skillName)`

**Результат:** `int`.

**Результат:** `UseSkillCore(skillName) ? 1 : 0`.

**Вызовы:** `UseSkillCore`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](RU-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<a id="helper-313e2091bc968b14"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Результат:** `bridge.GetDir(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](RU-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-3bed05febef9b825"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4697`.

`values`

**Результат:** `values`.

**Вызовы:** `FindFilteredMobileSerial`, `CombineMask`, `NumberConversions.ToInt`, `bridge.GetFindVertical`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](RU-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](RU-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](RU-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a id="helper-3b33ff494f4be826"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:374`.

`values`

**Результат:** `values`.

**Вызовы:** `FindMobile`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](RU-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-349450745b0ef0ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4640`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactFindNotoriety(values))`.

**Вызовы:** `CompactFindNotoriety`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](RU-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a id="helper-382e3a79cf31bede"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**Результат:** `bridge.ColdResistance`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](RU-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-32d7aea6182bd4ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Результат:** `bridge.Intelligence`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](RU-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-32bc987b795fa389"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.GetLocked(serial)`.

**Вызовы:** `bridge.GetLocked`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-3745760ae2b1009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:907`.

`values`

**Результат:** `values`.

**Результат:** `CompactGetPathArray3D(values)`.

**Вызовы:** `CompactGetPathArray3D`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](RU-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a id="helper-3e83ff8d4824923d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1052`.

**Результат:** `bridge.WorldNumber`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

<a id="helper-32330721e3724d05"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1070`.

**Результат:** `bridge.GetName(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

<a id="helper-3f96de6c201325eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1057`.

**Результат:** `bridge.GetNotoriety(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-301bc1ded0b9d173"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:29`.

`args`

**Результат:** `args`.

**Результат:** `new InjectionValue(SetClassMask(args))`.

**Вызовы:** `SetClassMask`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](RU-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a id="helper-38bcdd043d862343"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-3e35189ea9b694e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-3af2b32770c25baa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-340ac0ae7b240ab4"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

Разбирает или находит значение аргумента по правилам, показанным в коде.

**Параметры:** `value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:19`.

`public static int ToInt(InjectionValue value)`

**Результат:** `int`.

**Результат:** `value.Integer`; `ToInt(value.String)`; `0`; `checked((int)value.Decimal)`.

**Вызовы:** `ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `ToInt(value.String)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static int ToInt(InjectionValue value)
        {
            switch (value.Kind)
            {
                case InjectionValueKind.Integer:
                    return value.Integer;
                case InjectionValueKind.String:
                    return ToInt(value.String);
                case InjectionValueKind.Array:
                    return 0;
                case InjectionValueKind.Decimal:
                    // Keep truncation toward zero, but reject NaN, infinities
                    // and overflow before a typed assignment or API call can
                    // store/use a runtime-dependent, silently corrupted value.
                    return checked((int)value.Decimal);
                case InjectionValueKind.Unit:
                    return 0;
                default:
                    throw new InvalidCastException($"Cannot convert {value.Kind} to Integer.");
            }
        }
```

<a id="helper-3bc5dc974a3b1bd4"></a>
## `InjectionScript.Runtime.State.NamedTypes.ValidateName`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:13`.

`public static string ValidateName(string name)`

**Результат:** `string`.

**Результат:** `key`.

**Вызовы:** `(name ?? string.Empty).Trim`, `key.Any`, `key.Contains`, `NumberConversions.TryStr2Int`, `key.Equals`.

**Условия:** `key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase)`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(key, out _)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static string ValidateName(string name)
        {
            string key = (name ?? string.Empty).Trim();
            if (key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.AddType requires a nonempty name, not a number, 'any', or a | mask.");
            return key;
        }
```

<a id="helper-3cf9192f0044e883"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.Get`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:108`.

`public string Get(string name)`

**Результат:** `string`.

**Вызовы:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- `Snapshot`
- `values.TryGetValue`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string Get(string name)

        {

            ArgumentException.ThrowIfNullOrWhiteSpace(name);

            var values = Snapshot();

            return values.TryGetValue(name, out var value) ? value : "N/A";

        }
```
