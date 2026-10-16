[Українська](Runtime-Helpers-7) · [Русский](RU-Runtime-Helpers-7) · [English](EN-Runtime-Helpers-7) · [Deutsch](DE-Runtime-Helpers-7) · [Français](FR-Runtime-Helpers-7) · [Italiano](IT-Runtime-Helpers-7) · [Español](ES-Runtime-Helpers-7) · [繁體中文](ZH-TW-Runtime-Helpers-7) · [日本語](JA-Runtime-Helpers-7) · [한국어](KO-Runtime-Helpers-7)

# Funzioni ausiliarie 7

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-70d5a8bfb8058b88"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:412`.

**Risultato:** `true`.

**Chiamate:**
- [`ClassicUO.CSharp.CSharpCallbacks.IsRunning`](IT-Runtime-Helpers-B#helper-b47230c0e087c395): `IsRunning(runningName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

<a id="helper-7695f77f11e1d761"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:426`.

`when Length== 1:
                string routine = Convert.ToString(arguments[0]) ?? ""`

**Risultato:** `when`.

**Chiamate:** `Convert.ToString`.

**Chiamate:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](IT-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(routine)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Cancel`](IT-Runtime-Helpers-2#helper-26fe27ab5990004a): `Cancel(routine)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

<a id="helper-7d7058e815357301"></a>
## `ClassicUO.CSharp.CSharpCallbacks.HandlerName`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `value`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:335`.

`private static string HandlerName(object? value)`

**Risultato:** `string`.

**Risultato:** `name[5..].Trim()`; `name[6..].Trim()`; `name`.

**Chiamate:** `(Convert.ToString(value) ?? "").Trim`, `Convert.ToString`, `name.StartsWith`, `name[5..].Trim`, `name[6..].Trim`.

**Condizioni:** `name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`; `name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string HandlerName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        if (name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)) return name[5..].Trim();
        if (name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)) return name[6..].Trim();
        return name;
    }
```

<a id="helper-73460fb3f74c0e45"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `page`, `text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1979`.

`public void BookSetPageText(int page, string text)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetPageText: no open book."); return; } if (!book.YokoTrySetPageText(page, text)) Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long."); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetPageText: no open book."); return; } if (!book.YokoTrySetPageText(page, text)) Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long."); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](IT-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetPageText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void BookSetPageText(int page, string text) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetPageText: no open book."); return; }

            if (!book.YokoTrySetPageText(page, text))

                Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long.");

        });
```

<a id="helper-7e1c42317e683b25"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1577`.

`public void Bow()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.EmoteAction("bow"))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.EmoteAction("bow"))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.GameActions.EmoteAction`](IT-Runtime-Helpers-5#helper-55d79fed3ee50496): `GameActions.EmoteAction("bow")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

<a id="helper-75da68b15225de74"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:700`.

`public void CloseMenu()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { foreach (SessionMenu menu in _world.ServerMenus.Snapshot()) menu.CancelForYoko(); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { foreach (SessionMenu menu in _world.ServerMenus.Snapshot()) menu.CancelForYoko(); })`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CloseMenu() => Invoke(() =>

        {

            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())

                menu.CancelForYoko();

        });
```

<a id="helper-7be00ad6a37ef491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:167`.

`public int ColdResistance`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ColdResistance => Invoke(() => CurrentPlayer?.ColdResistance ?? 0);
```

<a id="helper-7643275ba2824145"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `message`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3905`.

`public void Error(string message)`

**Risultato:** `void`.

**Chiamate:** `ReportStatus`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](IT-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus(message)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Error(string message) => ReportStatus(message);
```

<a id="helper-79059a23d493a690"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2460`.

`public int FindCount()`

**Risultato:** `int`.

**Risultato:** `_findCount`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => _findCount;
```

<a id="helper-7a3c45512ac91231"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:138`.

`public int FindItem`

**Risultato:** `int`.

**Risultato:** `_findItem`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindItem => _findItem;
```

<a id="helper-70ac09ef1e1fcf41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`

Restituisce il valore dell’espressione seguente.

**Parametri:** `type`, `notoriety`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2854`.

`public int FindNotoriety(int type, int notoriety)`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); foreach (Mobile mobile in _world.Mobiles.Values) { if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety || mobile.Distance > State.FindDistance || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical) { continue; } RegisterFound(mobile); } return _findItem; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); foreach (Mobile mobile in _world.Mobiles.Values) { if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety || mobile.Distance > State.FindDistance || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical) { continue; } RegisterFound(mobile); } return _findItem; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](IT-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](IT-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](IT-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindNotoriety(int type, int notoriety)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                foreach (Mobile mobile in _world.Mobiles.Values)

                {

                    if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player

                        || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type

                        || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety

                        || mobile.Distance > State.FindDistance

                        || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical)

                    {

                        continue;

                    }

                    RegisterFound(mobile);

                }

                return _findItem;

            });

        }
```

<a id="helper-7e99ac1c31c5224d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:183`.

`public int GameServerPort`

**Risultato:** `int`.

**Risultato:** `Settings.GlobalSettings.Port`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GameServerPort => Settings.GlobalSettings.Port;
```

<a id="helper-7b13f416bc6d88d7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetHP(int id)`

**Risultato:** `int`.

**Risultato:** `WithEntity(id, e => e.Hits)`.

**Chiamate:** `WithEntity`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](IT-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Hits)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

<a id="helper-7a1aaaf8940159a3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:626`.

`public int GetLocked(int id)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

<a id="helper-7899f3921eaa1062"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:343`.

`public int GetPing()`

**Risultato:** `int`.

**Risultato:** `NetClient.Socket.Statistics.ServerPing`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => NetClient.Socket.Statistics.ServerPing;
```

<a id="helper-75e15a29cf70d31f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `buffer`, `offset`, `value`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3351`.

`static void Write32(byte[] buffer, int offset, int value)`

**Risultato:** `void`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
static void Write32(byte[] buffer, int offset, int value)

            {

                buffer[offset] = (byte)value;

                buffer[offset + 1] = (byte)(value >> 8);

                buffer[offset + 2] = (byte)(value >> 16);

                buffer[offset + 3] = (byte)(value >> 24);

            }
```

<a id="helper-7448292fe0f6224a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`

Restituisce il valore dell’espressione seguente.

**Parametri:** `tradeNumber`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:266`.

`public string GetTradeOpponentName(int tradeNumber)`

**Risultato:** `string`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return gump?.OpponentName ?? string.Empty; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return gump?.OpponentName ?? string.Empty; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](IT-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetTradeOpponentName(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return gump?.OpponentName ?? string.Empty;

        });
```

<a id="helper-7213a8dbb9051512"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes`

Restituisce il valore dell’espressione seguente.

**Parametri:** `pattern`, `startTime`, `endTime`, `limit`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2108`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Risultato:** `int`.

**Risultato:** `FindJournal(pattern, start, end, limit, false, true)`.

**Chiamate:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, false, true);

        }
```

<a id="helper-70412d60af616687"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalSystemBetweenTimes`

Restituisce il valore dell’espressione seguente.

**Parametri:** `pattern`, `startTime`, `endTime`, `limit`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2122`.

`public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Risultato:** `int`.

**Risultato:** `FindJournal(pattern, start, end, limit, true, true)`.

**Chiamate:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, true, true);

        }
```

<a id="helper-7c40fe2ad071ff48"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`

Restituisce il valore dell’espressione seguente.

**Parametri:** `x`, `y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:675`.

`public int IsWaterTile(int x, int y)`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`](IT-Runtime-Helpers-4#helper-42378e27d1bdc949): `AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Land land ? land.TileData.IsWet

                : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length

                    && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0);
```

<a id="helper-7ed422daabc82f70"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:141`.

`public int LastCorpse`

**Risultato:** `int`.

**Risultato:** `Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0))`.

**Chiamate:** `Invoke`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int LastCorpse => Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0));
```

<a id="helper-761d2d1a6c5d63f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int MaxMana`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MaxMana => Invoke(() => CurrentPlayer?.ManaMax ?? 0);
```

<a id="helper-7261a5608a571268"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`

Restituisce il valore dell’espressione seguente.

**Parametri:** `sourceContainerId`, `type`, `color`, `targetContainerId`, `x`, `y`, `z`, `delayMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1451`.

`public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)`

**Risultato:** `int`.

**Risultato:** `MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0`.

**Chiamate:** `MoveContainerItems`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)

            => MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0;
```

<a id="helper-7b5a3501085f9747"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:173`.

`public int Race`

**Risultato:** `int`.

**Risultato:** `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

<a id="helper-75060c8b443810f6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3098`.

`public void SelectGump(int id)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id); if (_selectedServerGump == null && id >= 0 && id < gumps.Count) { _selectedServerGump = gumps[id]; } if (_selectedServerGump == null) { Error($"UO.SelectGump: gump {id} was not found"); } })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id); if (_selectedServerGump == null && id >= 0 && id < gumps.Count) { _selectedServerGump = gumps[id]; } if (_selectedServerGump == null) { Error($"UO.SelectGump: gump {id} was not found"); } })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SelectGump: gump {id} was not found")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(int id) => Invoke(() =>

        {

            List<Gump> gumps = ServerGumpsUnsafe();

            _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id);

            if (_selectedServerGump == null && id >= 0 && id < gumps.Count)

            {

                _selectedServerGump = gumps[id];

            }

            if (_selectedServerGump == null)

            {

                Error($"UO.SelectGump: gump {id} was not found");

            }

        });
```

<a id="helper-7f6262f238ee69ed"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Restituisce il valore dell’espressione seguente.

**Parametri:** `gumpIndex`, `triggerId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2966`.

`public int SendGumpSelect(int gumpIndex, int triggerId)`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex); return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found"); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex); return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found"); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](IT-Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);

            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");

        });
```

<a id="helper-726bf434367a64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `type`, `color`, `quantity`, `maxPrice`, `name`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3824`.

`public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`](IT-Runtime-Helpers-0#helper-02c417b4faec279a): `SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name) =>

            Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name));
```

<a id="helper-75867d3798246055"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`

Restituisce il valore dell’espressione seguente.

**Parametri:** `figureId`, `kind`, `coord`, `x1`, `y1`, `x2`, `y2`, `brushColor`, `brushStyle`, `color`, `worldNum`, `text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2529`.

`public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.UI.Gumps.WorldMapGump.SetYokoMapFigure`](IT-Runtime-Helpers-E#helper-e126081b55dfc6ea): `WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

            => Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```

<a id="helper-7a9010838e65ce91"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `enabled`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:316`.

`public void SetPauseScriptOnDisconnectStatus(int enabled)`

**Risultato:** `void`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetPauseScriptOnDisconnectStatus(int enabled) => _manager.PauseScriptsOnDisconnect = enabled != 0;
```

<a id="helper-754697a929f033e8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`

Restituisce il valore dell’espressione seguente.

**Parametri:** `pattern`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3992`.

`private static string[] SplitPatterns(string pattern)`

**Risultato:** `string[]`.

**Risultato:** `(pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)`.

**Chiamate:** `(pattern ?? string.Empty).Split`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitPatterns(string pattern) => (pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
```

<a id="helper-78aa6e9faffa305f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `type`, `x`, `y`, `z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:854`.

`public void TargetToTile(int type, int x, int y, int z)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.TargetManager.IsServerTarget) _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.TargetManager.IsServerTarget) _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z); })`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>

        {

            if (_world.TargetManager.IsServerTarget)

                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);

        });
```

<a id="helper-7ea4efb7a9a3052c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1957`.

`public void TextPrint(string text)`

**Risultato:** `void`.

**Chiamate:** `_textWindow.RemoveRange`, `_textWindow.Add`, `Invoke`.

**Condizioni:** `_textWindow.Count >= MaxTextWindowLines`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible"); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible"); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](IT-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](IT-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text)

        {

            if (_textWindow.Count >= MaxTextWindowLines)

                _textWindow.RemoveRange(0,

                    _textWindow.Count - MaxTextWindowLines + 1);

            _textWindow.Add(text ?? string.Empty);

            _textWindowOpen = true;

            Invoke(() =>

            {

                YokoTextWindowGump.Show(_world, _textWindow);

                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");

            });

        }
```

<a id="helper-77d599ee68442880"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryProbeServerPing`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `timeoutMs`, `pingMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:347`.

`private bool TryProbeServerPing(int timeoutMs, out int pingMs)`

**Risultato:** `bool`.

**Risultato:** `false`; `pingMs >= 0`.

**Chiamate:** `Math.Max`, `Invoke`, `NetClient.Socket.Statistics.GetPingEchoGeneration`, `Wait`, `Math.Min`.

**Condizioni:** `request.Token < 0`; `NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation`; `timeout == 0`; `remaining <= 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected) return (-1, -1); return NetClient.Socket.Statistics.SendPingProbe(); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected) return (-1, -1); return NetClient.Socket.Statistics.SendPingProbe(); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait((int)Math.Min(10, remaining))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private bool TryProbeServerPing(int timeoutMs, out int pingMs)

        {

            int timeout = Math.Max(0, timeoutMs);

            (int Token, int Generation) request = Invoke(() =>

            {

                if (!_world.InGame || !NetClient.Socket.IsConnected)

                    return (-1, -1);



                return NetClient.Socket.Statistics.SendPingProbe();

            });



            if (request.Token < 0)

            {

                pingMs = -1;

                return false;

            }



            long deadline = Environment.TickCount64 + timeout;

            do

            {

                if (NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation)

                {

                    pingMs = NetClient.Socket.Statistics.ServerPing;

                    return pingMs >= 0;

                }



                if (timeout == 0)

                    break;



                long remaining = deadline - Environment.TickCount64;

                if (remaining <= 0)

                    break;



                Wait((int)Math.Min(10, remaining));

            }

            while (true);



            pingMs = -1;

            return false;

        }
```

<a id="helper-77f7bed12f84aed1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1301`.

`public void UnsetReceivingContainer()`

**Risultato:** `void`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

<a id="helper-712e0fa86f80746d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:777`.

`public void UseObject(int id)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.DoubleClick(_world, (uint)id))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.DoubleClick(_world, (uint)id))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.GameActions.DoubleClick`](IT-Runtime-Helpers-5#helper-5745986541241ad9): `GameActions.DoubleClick(_world, (uint)id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

<a id="helper-7f3960604d6a8f53"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`, `oneShot`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:107`.

`public static void OverrideLastCharacter(string name, bool oneShot = false)`

**Risultato:** `void`.

**Chiamate:** `string.IsNullOrEmpty`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static void OverrideLastCharacter(string name, bool oneShot = false)
        {
            LastCharacterNameOverride = name ?? string.Empty;
            LastCharacterNameOverrideOneShot = oneShot && !string.IsNullOrEmpty(LastCharacterNameOverride);
        }
```

<a id="helper-71c69994389db7f5"></a>
## `ClassicUO.Game.Managers.UIManager.GetGump`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:277`.

`public static T GetGump<T>(uint? serial = null)`

**Risultato:** `T`.

**Risultato:** `t`; `null`.

**Condizioni:** `serial.HasValue`; `!c.IsDisposed && c.LocalSerial == serial.Value && c is T t`; `!c.IsDisposed && c is T t`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static T GetGump<T>(uint? serial = null) where T : Control
        {
            if (serial.HasValue)
            {
                for (LinkedListNode<Gump> last = Gumps.Last; last != null; last = last.Previous)
                {
                    Control c = last.Value;

                    if (!c.IsDisposed && c.LocalSerial == serial.Value && c is T t)
                    {
                        return t;
                    }
                }
            }
            else
            {
                for (LinkedListNode<Gump> first = Gumps.First; first != null; first = first.Next)
                {
                    Control c = first.Value;

                    if (!c.IsDisposed && c is T t)
                    {
                        return t;
                    }
                }
            }

            return null;
        }
```

<a id="helper-702ffdfad01fe639"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AppendIdeOutput`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `scriptKey`, `text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:679`.

`internal void AppendIdeOutput(string scriptKey, string text)`

**Risultato:** `void`.

**Chiamate:** `_ideToolBuffers.AppendOutput`.

**Chiamate:**
- [`ClassicUO.Game.Managers.YokoIdeToolBuffers.AppendOutput`](IT-Runtime-Helpers-6#helper-6910f60fa9266472): `_ideToolBuffers.AppendOutput(scriptKey, text)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void AppendIdeOutput(string scriptKey, string text) =>
            _ideToolBuffers.AppendOutput(scriptKey, text);
```

<a id="helper-7540976776b4b53b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetPendingTargetSerials`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3347`.

`internal int[] GetPendingTargetSerials()`

**Risultato:** `int[]`.

**Risultato:** `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray()`.

**Chiamate:** `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray`, `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select`, `_pendingTargets.ToArray().Where`, `_pendingTargets.ToArray`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal int[] GetPendingTargetSerials() =>
            // Zero denotes a queued tile/cancellation. Waiting() and timed casts
            // need to count these entries as well as object serials.
            _pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray();
```

<a id="helper-72227f05419d5088"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`

Passa il lavoro al thread di gioco e rispetta l’annullamento.

**Parametri:** `callback`, `cancellationToken`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3457`.

`internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)`

**Risultato:** `T`.

**Risultato:** `callback()`; `result.Task.GetAwaiter().GetResult()`.

**Chiamate:** `nameof`, `cancellationToken.ThrowIfCancellationRequested`, `Volatile.Read`, `callback`, `EnqueueMainThreadAction`, `result.Task.Wait`, `result.Task.GetAwaiter().GetResult`, `result.Task.GetAwaiter`.

**Condizioni:** `callback == null`; `Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)
        {
            if (callback == null)
                throw new ArgumentNullException(nameof(callback));
            cancellationToken.ThrowIfCancellationRequested();
            if (Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId)
                return callback();

            var result = new TaskCompletionSource<T>(TaskCreationOptions.RunContinuationsAsynchronously);
            EnqueueMainThreadAction(() =>
            {
                if (cancellationToken.IsCancellationRequested)
                {
                    result.TrySetCanceled(cancellationToken);
                    return;
                }

                try
                {
                    result.TrySetResult(callback());
                }
                catch (Exception ex)
                {
                    result.TrySetException(ex);
                }
            }, () => result.TrySetCanceled());

            result.Task.Wait(cancellationToken);
            return result.Task.GetAwaiter().GetResult();
        }
```

<a id="helper-7beb168b26946777"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.MarkRuntimeStateChanged`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3804`.

`private void MarkRuntimeStateChanged()`

**Risultato:** `void`.

**Chiamate:** `Interlocked.Increment`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void MarkRuntimeStateChanged() =>
            Interlocked.Increment(ref _runtimeStateRevision);
```

<a id="helper-7f8e9cdda7f8f815"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `serial`, `owner`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3287`.

`internal void QueueTarget(uint serial, CancellationToken owner = default)`

**Risultato:** `void`.

**Chiamate:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.Enqueue`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void QueueTarget(uint serial, CancellationToken owner = default)
        {
            lock (_pendingTargetLock)
            {
                owner.ThrowIfCancellationRequested();
                _pendingTargets.Enqueue(new PendingTarget(serial, owner));
            }
        }
```

<a id="helper-7709df549ab14e0e"></a>
## `ClassicUO.Game.UI.Gumps.Gump.OnButtonClick`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int buttonID`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:142`.

`public override void OnButtonClick(int buttonID)`

**Risultato:** `void`.

**Condizioni:**

- `SessionState is { } state`
- `!IsDisposed && (LocalSerial != 0 || ServerSerial != 0)`
- `CanMove`

**Chiamate:**

- `state.OnButtonClick`
- `switches.Add`
- `entries.Add`
- `GameActions.ReplyGump`
- `switches.ToArray`
- `entries.ToArray`
- `UIManager.SavePosition`
- `UIManager.RemovePosition`
- `Dispose`

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public override void OnButtonClick(int buttonID)
        {
            if (SessionState is { } state)
            {
                state.OnButtonClick(buttonID);
                return;
            }
            if (!IsDisposed && (LocalSerial != 0 || ServerSerial != 0))
// …
                if (CanMove)
// …
                else
                {
                    UIManager.RemovePosition(ServerSerial);
                }

                Dispose();
            }
        }
```


<a id="helper-783a446417259bc1"></a>
## `ClassicUO.Game.World.ResolveProfileServerName`

Analizza o risolve l’argomento secondo le regole mostrate nel codice.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/World.cs:258`.

`internal string ResolveProfileServerName()`

**Risultato:** `string`.

**Risultato:** `_profileServerIdentity`.

**Chiamate:** `string.IsNullOrWhiteSpace`, `Path.Combine`, `ProfileShardIdentity.Resolve`.

**Condizioni:** `string.IsNullOrWhiteSpace(_profileServerIdentity)`.

**Chiamate:**
- [`ClassicUO.Configuration.ProfileShardIdentity.Resolve`](IT-Runtime-Helpers-A#helper-a56ae50d7d4259f4): `ProfileShardIdentity.Resolve( runtimeName, Settings.GlobalSettings.IP, Settings.GlobalSettings.Port, _selectedProfileShardHost, defaultSettingsPath, authoritativeEndpoint: _sessionAccount != null )`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal string ResolveProfileServerName()

        {

            if (string.IsNullOrWhiteSpace(_profileServerIdentity))

            {

                string runtimeName = string.IsNullOrWhiteSpace(ServerName) || ServerName == "_"

                    ? Settings.GlobalSettings.LastServerName

                    : ServerName;

                string defaultSettingsPath = Path.Combine(

                    CUOEnviroment.ExecutablePath,

                    Settings.SETTINGS_FILENAME

                );



                _profileServerIdentity = ProfileShardIdentity.Resolve(

                    runtimeName,

                    Settings.GlobalSettings.IP,

                    Settings.GlobalSettings.Port,

                    _selectedProfileShardHost,

                    defaultSettingsPath,

                    authoritativeEndpoint: _sessionAccount != null

                );

            }



            return _profileServerIdentity;

        }
```

<a id="helper-756e27fce6e13197"></a>
## `InjectionScript.Runtime.InjectionApiUO.CheckLag`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `timeout`, `retries`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3847`.

`public int CheckLag(InjectionValue timeout, InjectionValue retries)`

**Risultato:** `int`.

**Risultato:** `1`; `0`.

**Chiamate:** `Math.Max`, `NumberConversions.ToInt`, `bridge.CheckLag`.

**Condizioni:** `bridge.CheckLag(timeoutMs) != 0`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(retries)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](IT-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<a id="helper-7b246506ce8aa342"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4951`.

`private InjectionValue CompactGetWorldItems(InjectionValue[] values)`

**Risultato:** `InjectionValue`.

**Risultato:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(filtered.Select(id => new InjectionValue(id)).ToArray())`.

**Chiamate:** `ResolveType`, `NumberConversions.ToInt`, `ResolveCompactDistance`, `bridge.GetFindDistance`, `TryResolveWorldItemQueryContainer`, `Array.Empty<InjectionValue>`, `ToBoolean`, `ResolveCompactMaxZ`.

**Condizioni:** `values.Length > 3 && !TryResolveWorldItemQueryContainer(values[3], out container)`; `nearest`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](IT-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](IT-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`](IT-Runtime-Helpers-2#helper-2c708eba7e8f2261): `TryResolveWorldItemQueryContainer(values[3], out container)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](IT-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](IT-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](IT-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](IT-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](IT-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](IT-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](IT-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](IT-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(distanceObject)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(zObject)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(container > 0 ? container : id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetWorldItems(InjectionValue[] values)

        {

            int type = values.Length > 0 ? ResolveType(values[0]) : -1;

            int color = values.Length > 1 ? NumberConversions.ToInt(values[1]) : -1;

            int distance = values.Length > 2 ? ResolveCompactDistance(values[2]) : bridge.GetFindDistance();

            int container = 0;

            if (values.Length > 3 && !TryResolveWorldItemQueryContainer(values[3], out container))

                return new InjectionValue(Array.Empty<InjectionValue>());

            bool nearest = values.Length > 4 && ToBoolean(values[4]);

            int maxZ = values.Length > 5 ? ResolveCompactMaxZ(values[5]) : bridge.GetFindVertical();



            IEnumerable<int> source = container > 0 ? bridge.GetContent(container) : bridge.GetWorldItems();

            HashSet<int> ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            int selfZ = bridge.GetZ(bridge.Self);



            IEnumerable<int> filtered = source

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id =>

                {

                    int distanceObject = container > 0 ? container : id;

                    return distance < 0 || bridge.GetDistance(distanceObject) <= distance;

                })

                .Where(id =>

                {

                    int zObject = container > 0 ? container : id;

                    return maxZ < 0 || Math.Abs(bridge.GetZ(zObject) - selfZ) <= maxZ;

                });



            if (nearest)

                filtered = filtered.OrderBy(id => bridge.GetDistance(container > 0 ? container : id)).ThenBy(id => id);



            return new InjectionValue(filtered.Select(id => new InjectionValue(id)).ToArray());

        }
```

<a id="helper-7443d91d56d78e93"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `spellName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6614`.

`private int? ConvertSpellName(string spellName)`

**Risultato:** `int?`.

**Risultato:** `classicUoSpellId`; `spellId`; `null`.

**Chiamate:** `(spellName ?? string.Empty).Trim().Replace`, `(spellName ?? string.Empty).Trim`, `bridge.ResolveSpell`, `spellNameToSpellId.TryGetValue`, `NumberConversions.TryStr2Int`.

**Condizioni:** `classicUoSpellId > 0`; `spellNameToSpellId.TryGetValue(requested, out var spellId)`; `NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveSpell`](IT-Runtime-Helpers-2#helper-2227732bc31b1be4): `bridge.ResolveSpell(requested)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(requested, out spellId)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int? ConvertSpellName(string spellName)

        {

            string requested = (spellName ?? string.Empty).Trim().Replace('_', ' ');

            int classicUoSpellId = bridge.ResolveSpell(requested);

            if (classicUoSpellId > 0)

                return classicUoSpellId;



            if (spellNameToSpellId.TryGetValue(requested, out var spellId))

                return spellId;



            if (NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0)

                return spellId;



            return null;

        }
```

<a id="helper-73a4608ab82c8f8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Restituisce il valore dell’espressione seguente.

**Parametri:** `type`, `color`, `container`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5314`.

`public int Count(int type, int color, int container)`

**Risultato:** `int`.

**Risultato:** `bridge.Count(type, color, container)`.

**Chiamate:** `bridge.Count`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](IT-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(type, color, container)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int container)

            => bridge.Count(type, color, container);
```

<a id="helper-7f10b330acaf02c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Date`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6027`.

`public int Date()`

**Risultato:** `int`.

**Risultato:** `(now.Year % 100) * 10000 + now.Month * 100 + now.Day`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<a id="helper-7e2f3bcc3adc75c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `easyValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2498`.

`private static int DecodeEasyUoId(string easyValue)`

**Risultato:** `int`.

**Risultato:** `unchecked((int)value)`.

**Chiamate:** `(easyValue ?? string.Empty).ToUpperInvariant`.

**Condizioni:** `character < 'A' || character > 'Z'`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static int DecodeEasyUoId(string easyValue)

        {

            uint value = 0;

            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())

            {

                if (character < 'A' || character > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(character - 'A'));

            }

            return unchecked((int)value);

        }
```

<a id="helper-71e8848d1c868570"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `text`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5500`.

`public void DeleteJournal(InjectionValue text)`

**Risultato:** `void`.

**Chiamate:** `DeleteJournal`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](IT-Runtime-Helpers-6#helper-64562784cdf6cc56): `DeleteJournal((string)text)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

<a id="helper-799f5b754d15a611"></a>
## `InjectionScript.Runtime.InjectionApiUO.EUO2Inj`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `easyValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3483`.

`public string EUO2Inj(InjectionValue easyValue)`

**Risultato:** `string`.

**Risultato:** `NumberConversions.ToHex(unchecked((int)value))`.

**Chiamate:** `easyValue.ToString().ToUpperInvariant`, `easyValue.ToString`, `NumberConversions.ToHex`.

**Condizioni:** `c < 'A' || c > 'Z'`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<a id="helper-7f1675c567b2c112"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1777`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7b60ca5d159440b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1814`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](IT-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<a id="helper-7c38c5d10758ead5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1816`.

**Risultato:** `InjectionValue.True`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](IT-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<a id="helper-70cefee220f133ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1241`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](IT-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<a id="helper-75e69258751b6f16"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1315`.

**Risultato:** `new InjectionValue(bridge.GetAutoReconnect())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](IT-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<a id="helper-7cb9ade25d5acaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1370`.

**Risultato:** `new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](IT-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](IT-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<a id="helper-7d4fbd6a2829aca8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1564`.

**Risultato:** `new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a id="helper-773dbe2e8f23effc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1539`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](IT-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7548cbe7e24542d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1248`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](IT-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-77c6b6b10f4b9960"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1367`.

**Risultato:** `new InjectionValue(bridge.Exists(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<a id="helper-78ff6b4281589647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1640`.

**Risultato:** `new InjectionValue(Waiting())`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](IT-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<a id="helper-72b8d5fc64d5e7f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2035`.

**Risultato:** `new InjectionValue(bridge.JournalMatchCount())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](IT-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<a id="helper-7779ba0956bfcc20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1957`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](IT-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7784e001c8ba1ba0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1906`.

**Risultato:** `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](IT-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<a id="helper-7a35ccd56cf11be0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1537`.

**Risultato:** `new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](IT-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<a id="helper-7e84cbf9516be394"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1708`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](IT-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<a id="helper-7ce7397bff30c9c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1709`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](IT-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<a id="helper-7753cf59007b65e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1707`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](IT-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<a id="helper-770d91d53b0686e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1536`.

**Risultato:** `new InjectionValue(ReadPredictedCoordinate(3))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](IT-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<a id="helper-74c7c5f8331e76b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1597`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](IT-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7ac371d6ed6165e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2863`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](IT-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a id="helper-7332653f8ee70df2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2962`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](IT-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<a id="helper-785a24104a2d26a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3025`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<a id="helper-7c2cd0ef9771fda9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2871`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<a id="helper-7de8216d2a645787"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `type`, `color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4688`.

`public string FindType(InjectionValue type, InjectionValue color)`

**Risultato:** `string`.

**Risultato:** `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`; `FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false)`.

**Chiamate:** `color.String.Equals`, `FindType`, `ResolveType`, `ConvertContainer`, `NumberConversions.ToInt`.

**Condizioni:** `color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](IT-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```

<a id="helper-74a835b808fee54b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5587`.

`public int GetFoundedTextID()`

**Risultato:** `int`.

**Risultato:** `foundedTextId >= 0 ? foundedTextId : 0`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```

<a id="helper-79dc02fd3f22786f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5588`.

`public int GetFoundedTextIndex()`

**Risultato:** `int`.

**Chiamate:** `reader.FindJournalEntryIndex`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

<a id="helper-7bd938355a6f56f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5590`.

`public string GetFoundedTextSerial()`

**Risultato:** `string`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

<a id="helper-721b1565cbfbcc77"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3715`.

`public string GetGraphics(string id)`

**Risultato:** `string`.

**Risultato:** `GetGraphics(GetObject(id))`.

**Chiamate:** `GetGraphics`, `GetObject`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](IT-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<a id="helper-7472c7736b7b8a35"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Restituisce il valore dell’espressione seguente.

**Parametri:** `identifier`, `key`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3334`.

`public InjectionValue GetGump(string identifier, int key)`

**Risultato:** `InjectionValue`.

**Risultato:** `LastGump(identifier, key)`.

**Chiamate:** `LastGump`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](IT-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, key)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

<a id="helper-731645e8f7334e3c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3721`.

`public string GetLayer(InjectionValue id)`

**Risultato:** `string`.

**Risultato:** `ConvertLayer(bridge.GetLayer(GetObject(id)))`.

**Chiamate:** `ConvertLayer`, `bridge.GetLayer`, `GetObject`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](IT-Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](IT-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<a id="helper-7a1dc780695f5b7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3875`.

`public int GetRun()`

**Risultato:** `int`.

**Risultato:** `bridge.GetRun(bridge.Self)`.

**Chiamate:** `bridge.GetRun`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](IT-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a id="helper-7c2c437d03dd3523"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3667`.

`public int GetZ()`

**Risultato:** `int`.

**Risultato:** `GetZ("self")`.

**Chiamate:** `GetZ`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-F#helper-fec2024fe8a09d3d): `GetZ("self")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a id="helper-752272810a7d883a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3669`.

`public int GetZ(int id)`

**Risultato:** `int`.

**Risultato:** `bridge.GetZ(id)`.

**Chiamate:** `bridge.GetZ`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a id="helper-788f5e1f7de35554"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4470`.

`public int Grab(InjectionValue id)`

**Risultato:** `int`.

**Risultato:** `CompactGrab(new[] { id })`.

**Chiamate:** `CompactGrab`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](IT-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a id="helper-747b55d2b75aa6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Restituisce il valore dell’espressione seguente.

**Parametri:** `amount`, `id`, `container`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4474`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)`

**Risultato:** `int`.

**Risultato:** `CompactGrab(new[] { amount, id, container })`.

**Chiamate:** `CompactGrab`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](IT-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { amount, id, container })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)

            => CompactGrab(new[] { amount, id, container });
```

<a id="helper-77759895f17add8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Restituisce il valore dell’espressione seguente.

**Parametri:** `firstId`, `secondId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3329`.

`public int GumpExists(InjectionValue firstId, InjectionValue secondId)`

**Risultato:** `int`.

**Risultato:** `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.

**Chiamate:** `bridge.GumpExists`, `NumberConversions.ToInt`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](IT-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(secondId)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<a id="helper-747d9022e3296b9e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Inj2EUO`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `serialValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3469`.

`public string Inj2EUO(InjectionValue serialValue)`

**Risultato:** `string`.

**Risultato:** `"A"`; `result.ToString()`.

**Chiamate:** `NumberConversions.ToInt`, `result.Insert`, `result.ToString`.

**Condizioni:** `value == 0`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<a id="helper-7961ca739090ec56"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastGump`

Restituisce il valore dell’espressione seguente.

**Parametri:** `identifier`, `key`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3332`.

`public InjectionValue LastGump(string identifier, int key)`

**Risultato:** `InjectionValue`.

**Risultato:** `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.

**Chiamate:** `ConvertGumpValue`, `bridge.GetGumpValue`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](IT-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](IT-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<a id="helper-700ab046583b1c4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MaxWeight`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4002`.

`public int MaxWeight()`

**Risultato:** `int`.

**Risultato:** `bridge.MaxWeight`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](IT-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```

<a id="helper-7749288b170cd1b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`, `timeoutMs`, `maxSteps`, `maxDistance`, `avoidMobiles`, `openDoorsOverride`, `stopOnStuck`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2099`.

`private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,

            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)`

**Risultato:** `int`.

**Risultato:** `0`; `1`.

**Chiamate:** `PortablePathSearch.ValidPoint`, `bridge.IsOnline`, `Math.Max`, `Math.Min`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`, `Math.Abs`.

**Condizioni:** `!PortablePathSearch.ValidPoint(x, y, z)`; `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.

**Chiamate:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](IT-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](IT-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`](IT-Runtime-Helpers-6#helper-6305c09aff24a0c3): `bridge.MoveTo( x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors, state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier), Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ, optimized, state.MoveBetweenTwoCorners != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](IT-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](IT-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`](IT-Runtime-Helpers-2#helper-2bc0657030c1388e): `IsCurrentRequest()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`](IT-Runtime-Helpers-F#helper-f2b7989475d167a7): `StopOwnRequest()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`](IT-Runtime-Helpers-E#helper-e67ac025750db13c): `bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,
            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,
            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)
        {
            if (!PortablePathSearch.ValidPoint(x, y, z)) return 0;
            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                return 0;
            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                return 0;

// …
            if (!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)) return 0;
// …
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return 0;
            if (requestedDistance <= safeAccuracy && Math.Abs(z - currentZ) <= safeAccuracyZ)
                return 1;
// …
            if (started == 0)
                return 0;
// …
                if (ownership == null) bridge.StopMoving();
// …
                if (!IsCurrentRequest()) return 0;
                if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
// …
                    return 0;
// …
                if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
// …
                    return 0;
// …
                if (timeoutMs > 0 && (timeSource.Now - startedAt).TotalMilliseconds >= timeoutMs)
// …
                    return 0;
// …
                if (moved)
// …
                    if (!string.IsNullOrWhiteSpace(stepCallback)
// …
                        return 0;
// …
                    if (maxSteps > 0 && observedSteps >= maxSteps
// …
                        return 0;
// …
                else if (stopOnStuck && bridge is IApiPathPlanningState planning && planning.IsPathPlanning())
// …
                else if (stopOnStuck && (timeSource.Now - lastProgressAt).TotalMilliseconds >= 1000d)
// …
                    return 0;
// …
            if (!IsCurrentRequest()) return 0;
// …
            if ((currentX != lastX || currentY != lastY || currentZ != lastZ)
// …
```

Il file di origine contiene il codice completo; seguono estratti esatti.

<a id="helper-7252ce62bf60c66b"></a>
## `InjectionScript.Runtime.InjectionApiUO.Picking`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3387`.

`public int Picking()`

**Risultato:** `int`.

**Risultato:** `bridge.Picking()`.

**Chiamate:** `bridge.Picking`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](IT-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<a id="helper-728aeedd59e7f6e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `min`, `max`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6045`.

`public int Random(int min, int max)`

**Risultato:** `int`.

**Risultato:** `min`; `(int)(min + (long)random.Next((int)count))`; `(int)(min + (long)(sample % (ulong)count))`.

**Chiamate:** `random.Next`, `random.NextBytes`, `BitConverter.ToUInt32`.

**Condizioni:** `min > max`; `min == max`; `count <= int.MaxValue`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Random(int min, int max)

        {

            if (min > max)

                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");

            if (min == max) return min;

            long count = (long)max - min + 1;

            lock (randomSync)

            {

                if (count <= int.MaxValue)

                    return (int)(min + (long)random.Next((int)count));



                // Inclusive Int32.MaxValue and the full signed range must not

                // overflow. Rejection avoids modulo bias; reuse the four bytes.

                const ulong domain = 1UL << 32;

                ulong limit = domain - domain % (ulong)count;

                uint sample;

                do

                {

                    random.NextBytes(randomRangeBytes);

                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);

                } while (sample >= limit);

                return (int)(min + (long)(sample % (ulong)count));

            }

        }
```

<a id="helper-7bea7bf982fd78fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`

Analizza o risolve l’argomento secondo le regole mostrate nel codice.

**Parametri:** `value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5199`.

`private int ResolveCompactMaxZ(InjectionValue value)`

**Risultato:** `int`.

**Risultato:** `parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed)`.

**Chiamate:** `NumberConversions.ToInt`, `bridge.GetFindVertical`, `Math.Max`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactMaxZ(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed);

        }
```

<a id="helper-768e8e197d391cd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Say`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `message`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5388`.

`public void Say(string message)`

**Risultato:** `void`.

**Chiamate:** `bridge.Say`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](IT-Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<a id="helper-73e809a5f83cd494"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Restituisce il valore dell’espressione seguente.

**Parametri:** `name`, `quality`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6022`.

`public int Snap(string name, int quality)`

**Risultato:** `int`.

**Risultato:** `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

**Chiamate:** `bridge.Snap`, `Math.Max`, `Math.Min`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](IT-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a id="helper-7a14a2c9e3eca7f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Restituisce il valore dell’espressione seguente.

**Parametri:** `name`, `quality`, `includeUi`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6023`.

`public int Snap(string name, int quality, bool includeUi)`

**Risultato:** `int`.

**Risultato:** `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi)`.

**Chiamate:** `bridge.Snap`, `Math.Max`, `Math.Min`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](IT-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi);
```

<a id="helper-7815ddb7b91c6fe1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `recording`, `name`, `arguments`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2739`.

`private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)`

**Risultato:** `bool`.

**Risultato:** `false`; `!string.IsNullOrWhiteSpace(name)`.

**Chiamate:** `Array.Empty<InjectionValue>`, `string.IsNullOrWhiteSpace`, `recording.Split`, `fields[0].Equals`, `DecodeRecordingText`, `Math.Max`, `TryDeserializeRecordedValue`.

**Condizioni:** `string.IsNullOrWhiteSpace(recording)`; `fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)`; `!TryDeserializeRecordedValue(fields[index], out values[index - 2])`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeRecordingText`](IT-Runtime-Helpers-F#helper-fe62b19e041044cb): `DecodeRecordingText(fields[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`](IT-Runtime-Helpers-A#helper-a8d69e725c1f48c7): `TryDeserializeRecordedValue(fields[index], out values[index - 2])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)

        {

            name = string.Empty;

            arguments = Array.Empty<InjectionValue>();

            if (string.IsNullOrWhiteSpace(recording)) return false;



            string[] fields = recording.Split(new[] { '\t' }, StringSplitOptions.None);

            if (fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)) return false;

            try

            {

                name = DecodeRecordingText(fields[1]);

                var values = new InjectionValue[Math.Max(0, fields.Length - 2)];

                for (int index = 2; index < fields.Length; index++)

                    if (!TryDeserializeRecordedValue(fields[index], out values[index - 2])) return false;

                arguments = values;

                return !string.IsNullOrWhiteSpace(name);

            }

            catch (FormatException)

            {

                name = string.Empty;

                arguments = Array.Empty<InjectionValue>();

                return false;

            }

        }
```

<a id="helper-7c3322fdf58085fd"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseFromGround`

Restituisce il valore dell’espressione seguente.

**Parametri:** `type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4181`.

`public int UseFromGround(InjectionValue type)`

**Risultato:** `int`.

**Risultato:** `UseFromGround(type, new InjectionValue(-1))`.

**Chiamate:** `UseFromGround`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](IT-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a id="helper-781ec0078ea6e9dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `id1`, `id2`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4276`.

`public void WaitTargetObject(int id1, int id2)`

**Risultato:** `void`.

**Chiamate:** `bridge.WaitTargetObject`, `Timer`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](IT-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(id1, id2)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            bridge.WaitTargetObject(id1, id2);

            ticksTarget = Timer();

        }
```

<a id="helper-7079f0ee6b874760"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `startTime`, `maxDelay`, `text`, `equals`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5519`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)`

**Risultato:** `void`.

**Chiamate:** `WaitingForJournalText`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

<a id="helper-79ad20afd9049d96"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:404`.

`values`

**Risultato:** `values`.

**Risultato:** `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

**Chiamate:** `CompactFindType`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](IT-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a id="helper-7919b7b812b312c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:856`.

`values`

**Risultato:** `values`.

**Chiamate:** `follow.Follow`, `GetObject`, `NumberConversions.ToInt`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a id="helper-7f5e154982b75158"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1067`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.Flying(serial)`.

**Chiamate:** `bridge.Flying`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-71dd229996974103"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1034`.

**Risultato:** `bridge.MaxWeight`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](IT-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

<a id="helper-7d51d3220950c429"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Risultato:** `bridge.Strength`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](IT-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-792afe6d25ddc95a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7cd04e3477019c82"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-77179be6b00a1085"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7bf19327e53cb5e6"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `name`, `argumentValues`, `subrutineDefinition`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:34`.

`public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)`

**Risultato:** `bool`.

**Risultato:** `false`; `true`; `subrutineDefinition != null`.

**Chiamate:** `byName.TryGetValue`, `argumentValues.ToArray`, `arities.TryGetValue`, `StringComparer.OrdinalIgnoreCase.Compare`, `candidate.GetSignature`, `wildcard.GetSignature`.

**Condizioni:** `!byName.TryGetValue(name, out var arities)`; `!arities.TryGetValue(arguments.Count, out var overloads)`; `kind == InjectionValueKind.Any`; `kind == arguments[i].Kind`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)
        {
            subrutineDefinition = null;
            // A script procedure is not a native. Avoid scanning the entire API
            // (over 1600 registrations) twice for every ordinary helper call.
            if (!byName.TryGetValue(name, out var arities)) return false;
            var arguments = argumentValues as IReadOnlyList<InjectionValue> ?? argumentValues.ToArray();
            if (!arities.TryGetValue(arguments.Count, out var overloads)) return false;
            NativeSubrutineDefinition allAny = null, wildcard = null;
            int bestWildcardCount = int.MaxValue;
            foreach (var candidate in overloads)
            {
                bool compatible = true, exact = true;
                int anyCount = 0;
                for (int i = 0; i < arguments.Count; i++)
                {
                    var kind = candidate.ParameterKinds[i];
                    if (kind == InjectionValueKind.Any) anyCount++;
                    if (kind == arguments[i].Kind) continue;
                    exact = false;
                    if (kind != InjectionValueKind.Any) { compatible = false; break; }
                }
                if (exact && compatible) { subrutineDefinition = candidate; return true; }
                if (!compatible) continue;
                if (anyCount == arguments.Count) { allAny = candidate; continue; }
                if (anyCount < bestWildcardCount || (anyCount == bestWildcardCount
                    && StringComparer.OrdinalIgnoreCase.Compare(candidate.GetSignature(), wildcard.GetSignature()) < 0))
                { wildcard = candidate; bestWildcardCount = anyCount; }
            }
            // Preserve existing dispatch precedence: exact, all-Any adapter,
            // then the most specific mixed signature with its stable tie-break.
            subrutineDefinition = allAny ?? wildcard;
            return subrutineDefinition != null;
        }
```

<a id="helper-7985caf31d158bf7"></a>
## `InjectionScript.Runtime.PortablePathSearch.Find`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `accuracy`, `accuracyZ`, `maxSteps`, `diagonal`, `checkStep`, `checkCancellation`, `scheduleSlice`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:26`.

`internal static (int X, int Y, int Z)[] Find(

            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,

            int accuracy, int accuracyZ, int maxSteps, bool diagonal,

            Func<int, int, int, int, int, int?> checkStep, Action checkCancellation, Action<Action> scheduleSlice)`

**Risultato:** `(int X, int Y, int Z)[]`.

**Risultato:** `empty`; `result`.

**Chiamate:** `Array.Empty<(int, int, int)>`, `ValidPoint`, `Comparer<Node>.Create`, `Math.Min`, `Estimate`, `open.Add`, `checkCancellation`, `scheduleSlice`.

**Condizioni:** `!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ)`; `start.Estimate > limit`.

**Chiamate:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](IT-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](IT-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(finishX, finishY, finishZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](IT-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(startX, startY)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](IT-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(x, y)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](IT-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(x, y, z.Value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static (int X, int Y, int Z)[] Find(
            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int accuracy, int accuracyZ, int maxSteps, bool diagonal,
            Func<int, int, int, int, int, int?> checkStep, Action checkCancellation, Action<Action> scheduleSlice)
        {
            var empty = Array.Empty<(int, int, int)>();
            if (!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ))
                return empty;

            int Estimate(int x, int y)
// …
                return diagonal ? Math.Max(dx, dy) : dx + dy;
// …
                if (order == 0) order = a.Estimate.CompareTo(b.Estimate);
                return order == 0 ? a.Order.CompareTo(b.Order) : order;
// …
            if (start.Estimate > limit) return empty;
// …
                    if (sliceNodes > 1 && Stopwatch.GetTimestamp() - sliceStarted >= Stopwatch.Frequency / 1000)
                        return;
// …
                    if (best[current.Point] != current) continue;
// …
                    if (current.Estimate == 0 && Math.Abs(finishZ - p.Z) <= accuracyZ)
// …
                        return;
// …
                    if (expanded++ >= ExpansionLimit) { completed = true; return; }
                    if (current.Steps >= limit) continue;
// …
                        if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue) continue;
// …
                        if (steps + estimate > limit) continue;
// …
                        if (!z.HasValue || !ValidPoint(x, y, z.Value)) continue;
// …
                        if (best.TryGetValue(key, out Node previous) && previous.Steps <= steps) continue;
// …
                        if (previous != null) open.Remove(previous);
// …
            return result;
// …
```

Il file di origine contiene il codice completo; seguono estratti esatti.

<a id="helper-76408205f9d00dfc"></a>
## `InjectionScript.Runtime.State.NamedTypes.TryGet`

Restituisce il valore dell’espressione seguente.

**Parametri:** `name`, `graphic`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:30`.

`public bool TryGet(string name, out int graphic)`

**Risultato:** `bool`.

**Risultato:** `values.TryGetValue((name ?? string.Empty).Trim(), out graphic)`.

**Chiamate:** `values.TryGetValue`, `(name ?? string.Empty).Trim`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out int graphic)
        {
            lock (gate) return values.TryGetValue((name ?? string.Empty).Trim(), out graphic);
        }
```

<a id="helper-7a1287893d4f497e"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Set`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`, `value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:16`.

`public void Set(string name, T value)`

**Risultato:** `void`.

**Chiamate:** `items.ContainsKey`, `items.Add`, `.Invoke`.

**Condizioni:** `!items.ContainsKey(name)`; `notify`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, T value)

        {

            bool notify = true;



            lock (itemsLock)

            {

                if (!items.ContainsKey(name))

                {

                    items.Add(name, value);

                    notify = true;

                }

                else

                    items[name] = value;

            }



            if (notify)

                KeyAdded?.Invoke(name);

        }
```
