[uk](Runtime-Helpers-F) · [ru](RU-Runtime-Helpers-F) · [en](EN-Runtime-Helpers-F) · [de](DE-Runtime-Helpers-F) · [fr](FR-Runtime-Helpers-F) · [it](IT-Runtime-Helpers-F) · [es](ES-Runtime-Helpers-F) · [zh-tw](ZH-TW-Runtime-Helpers-F) · [ja](JA-Runtime-Helpers-F) · [ko](KO-Runtime-Helpers-F)

# Fonctions auxiliaires F

Code interne de l’implémentation ; ce n’est pas un script autonome.

<a id="helper-f8f3f61b41dd19dd"></a>
## `ClassicUO.CSharp.CSharpCallbacks.BindWorker`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:109`.

`private IDisposable BindWorker()`

**Résultat:** `IDisposable`.

**Résultat:** `new Release(() => Current.Value = previous)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private IDisposable BindWorker()
    {
        var previous = Current.Value;
        Current.Value = new Ambient(this, previous);
        return new Release(() => Current.Value = previous);
    }
```

<a id="helper-f59b50a9774532b9"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Subscribe`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `eventName`, `handler`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:227`.

`public IDisposable Subscribe(string eventName, Func<object?[], Task> handler)`

**Résultat:** `IDisposable`.

**Résultat:** `new Release(() => Remove(listener))`.

**Appels:** `ArgumentNullException.ThrowIfNull`, `Verify`, `events.Subscribe`, `listeners.Add`, `source.Dispose`.

**Conditions:** `events is null`.

**Appels:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](FR-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.
- [`ClassicUO.CSharp.CSharpCallbacks.Remove`](FR-Runtime-Helpers-6#helper-6111a5a7de81740f): `Remove(listener)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public IDisposable Subscribe(string eventName, Func<object?[], Task> handler)
    {
        ArgumentNullException.ThrowIfNull(handler);
        Verify();
        if (events is null) throw new InvalidOperationException("Client events require a connected C# event source.");
        var source = events.Subscribe(eventName);
        var listener = new Listener(eventName, source, handler);
        try { lock (sync) { Verify(); listeners.Add(listener); } }
        catch { source.Dispose(); throw; }
        return new Release(() => Remove(listener));
    }
```

<a id="helper-fcf5fb380fc8cfda"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Trigger`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `state`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:392`.

`private void Trigger(StateEvent state)`

**Résultat:** `void`.

**Appels:** `stateEvents.GetValueOrDefault`, `RemoveState`, `Exists`, `Start`, `host.HasCSharpScript`, `host.ExecuteCSharpScript`.

**Conditions:** `stateEvents.GetValueOrDefault(state.Name) != state`; `!state.Repeat`; `state.Handler.Length == 0`; `Exists(state.Handler)`.

**Appels:**
- [`ClassicUO.CSharp.CSharpCallbacks.RemoveState`](FR-Runtime-Helpers-6#helper-63341463bcc61a9e): `RemoveState(state.Name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](FR-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(state.Handler)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void Trigger(StateEvent state)
    {
        lock (sync) if (stateEvents.GetValueOrDefault(state.Name) != state) return;
        if (!state.Repeat) RemoveState(state.Name);
        if (state.Handler.Length == 0) return;
        if (Exists(state.Handler)) Start(state.Handler);
        else if (events is ICSharpScriptHost host && host.HasCSharpScript(state.Handler))
            host.ExecuteCSharpScript("exec \"" + state.Handler + "\"");
        else throw new ArgumentException($"Register the C# routine or load the C# event script '{state.Handler}' before enabling this handler.");
    }
```

<a id="helper-f8840b96e0fb1e99"></a>
## `ClassicUO.Game.GameActions.ChangeSkillLockStatus`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `skillindex`, `lockstate`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:729`.

`public static void ChangeSkillLockStatus(ushort skillindex, byte lockstate)`

**Résultat:** `void`.

**Appels:** `Socket.Send_SkillStatusChangeRequest`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static void ChangeSkillLockStatus(ushort skillindex, byte lockstate)
        {
            Socket.Send_SkillStatusChangeRequest(skillindex, lockstate);
        }
```

<a id="helper-f82f7b8c0202ae8a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:623`.

`public int CircleTrans()`

**Résultat:** `int`.

**Résultat:** `Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

<a id="helper-fe5fbb7fdda432f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2840`.

`public void CloseClientGump(int id)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray()) gump.Dispose(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray()) gump.Dispose(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](FR-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CloseClientGump(int id) => Invoke(() =>

        {

            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())

                gump.Dispose();

        });
```

<a id="helper-f62f9b3c10eabcd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlButtonId`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `control`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3951`.

`private static int ControlButtonId(Control control)`

**Résultat:** `int`.

**Résultat:** `control is Button b ? b.ButtonID : ((SessionGumpControl)control).ButtonId`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static int ControlButtonId(Control control) => control is Button b ? b.ButtonID : ((SessionGumpControl)control).ButtonId;
```

<a id="helper-fda6a446931d9cc3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1924`.

`public void DeleteJournal()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { JournalManager.Entries.Clear(); _journalLine = 0; _journalMatchCount = 0; _lastJournalMatch = null; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { JournalManager.Entries.Clear(); _journalLine = 0; _journalMatchCount = 0; _lastJournalMatch = null; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal() => Invoke(() =>

        {

            JournalManager.Entries.Clear();

            _journalLine = 0;

            _journalMatchCount = 0;

            _lastJournalMatch = null;

        });
```

<a id="helper-f76f5f03e7989549"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`

Lit la valeur actuelle du personnage dans le modèle local du client.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:152`.

`public int Dexterity`

**Résultat:** `int`.

**Résultat:** `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Dexterity : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Dexterity : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Dexterity : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Dexterity => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Dexterity : 0);
```

<a id="helper-f0d69cebbaf39a63"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2815`.

`public int GetGumpId(int index)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0))`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](FR-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

<a id="helper-f63415c959555d7e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2707`.

`public int[] GetIgnoreList()`

**Résultat:** `int[]`.

**Résultat:** `State.IgnoredSerials.OrderBy(serial => serial).ToArray()`.

**Appels:** `State.IgnoredSerials.OrderBy(serial => serial).ToArray`, `State.IgnoredSerials.OrderBy`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

<a id="helper-f3d033d016b3d9e6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:236`.

`public int GetMaxStamina(int id)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.StaminaMax ?? 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.StaminaMax ?? 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.StaminaMax ?? 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.Get`](FR-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetMaxStamina(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.StaminaMax ?? 0);
```

<a id="helper-fb7713c0209f6d32"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `timeoutMs`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:339`.

`public int GetPing(int timeoutMs)`

**Résultat:** `int`.

**Résultat:** `TryProbeServerPing(timeoutMs, out int pingMs) ? pingMs : -1`.

**Appels:** `TryProbeServerPing`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryProbeServerPing`](FR-Runtime-Helpers-7#helper-77d599ee68442880): `TryProbeServerPing(timeoutMs, out int pingMs)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetPing(int timeoutMs)

            => TryProbeServerPing(timeoutMs, out int pingMs) ? pingMs : -1;
```

<a id="helper-fb34eeee9450033d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `name`, `current`, `cap`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2093`.

`public double GetSkillValue(string name, bool current, bool cap)`

**Résultat:** `double`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null) return 0d; // Convert the protocol's tenths directly to the runtime's Double. // Widening Skill.Value/Base/Cap first preserves their Single rounding error. return (cap ? skill.CapFixed : current ? skill.ValueFixed : skill.BaseFixed) / 10d; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null) return 0d; // Convert the protocol's tenths directly to the runtime's Double. // Widening Skill.Value/Base/Cap first preserves their Single rounding error. return (cap ? skill.CapFixed : current ? skill.ValueFixed : skill.BaseFixed) / 10d; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindSkillUnsafe`](FR-Runtime-Helpers-A#helper-ab512bc96574676c): `FindSkillUnsafe(name)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public double GetSkillValue(string name, bool current, bool cap) => Invoke(() =>

        {

            Skill skill = FindSkillUnsafe(name);

            if (skill == null) return 0d;

            // Convert the protocol's tenths directly to the runtime's Double.

            // Widening Skill.Value/Base/Cap first preserves their Single rounding error.

            return (cap ? skill.CapFixed : current ? skill.ValueFixed : skill.BaseFixed) / 10d;

        });
```

<a id="helper-f0be3ce657e88344"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `stat`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2109`.

`public int GetStatLockState(int stat)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => stat switch { 0 => (int)(_world.Player?.StrLock ?? Lock.Up), 1 => (int)(_world.Player?.DexLock ?? Lock.Up), 2 => (int)(_world.Player?.IntLock ?? Lock.Up), _ => -1 })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => stat switch { 0 => (int)(_world.Player?.StrLock ?? Lock.Up), 1 => (int)(_world.Player?.DexLock ?? Lock.Up), 2 => (int)(_world.Player?.IntLock ?? Lock.Up), _ => -1 })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetStatLockState(int stat) => Invoke(() => stat switch

        {

            0 => (int)(_world.Player?.StrLock ?? Lock.Up),

            1 => (int)(_world.Player?.DexLock ?? Lock.Up),

            2 => (int)(_world.Player?.IntLock ?? Lock.Up),

            _ => -1

        });
```

<a id="helper-f260834213ea44e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip::ReadTooltip`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2387`.

`string ReadTooltip()`

**Résultat:** `string`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
string ReadTooltip() => Invoke(() =>

            {

                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))

                    return null;

                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;

                if (string.IsNullOrWhiteSpace(data)) return name;

                return name + Environment.NewLine + data;

            });
```

<a id="helper-f1fa2dac15e6c48d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `objectId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2437`.

`public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)`

**Résultat:** `(int ClilocID, string[] Parameters)[]`.

**Résultat:** `Array.Empty<(int, string[])>()`; `records`.

**Appels:** `Array.Empty<(int, string[])>`, `ReadRecords`, `Invoke`, `_cancellationToken.ThrowIfCancellationRequested`, `_cancellationToken.WaitHandle.WaitOne`.

**Conditions:** `serial == 0`; `records.Length != 0`; `Invoke(() => _world.OPL.Contains(serial))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.OPL.GetRecords(serial))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.OPL.GetRecords(serial))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords::ReadRecords`](FR-Runtime-Helpers-9#helper-921324ab123e2509): `ReadRecords()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.OPL.Contains(serial))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.OPL.Contains(serial))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)

        {

            uint serial = unchecked((uint)objectId);

            if (serial == 0)

                return Array.Empty<(int, string[])>();



            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));

            var records = ReadRecords();

            if (records.Length != 0)

                return records;



            if (Invoke(() => _world.OPL.Contains(serial)))

                return records;

            for (int waited = 0; waited < 120; waited += 10)

            {

                _cancellationToken.ThrowIfCancellationRequested();

                _cancellationToken.WaitHandle.WaitOne(10);

                records = ReadRecords();

                if (records.Length != 0)

                    return records;

            }



            _cancellationToken.ThrowIfCancellationRequested();

            return Array.Empty<(int, string[])>();

        }
```

<a id="helper-f5a53279216a0ff4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2222`.

`public int[] GetWeaponAbilities()`

**Résultat:** `int[]`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player?.Abilities .Select(value => (int)((byte)value & 0x7F)) .Where(value => value > 0) .ToArray() ?? Array.Empty<int>())`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player?.Abilities .Select(value => (int)((byte)value & 0x7F)) .Where(value => value > 0) .ToArray() ?? Array.Empty<int>())`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int[] GetWeaponAbilities() => Invoke(() => _world.Player?.Abilities

            .Select(value => (int)((byte)value & 0x7F))

            .Where(value => value > 0)

            .ToArray() ?? Array.Empty<int>());
```

<a id="helper-fdb81d8563a74fac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:225`.

`public int GetY(int id)`

**Résultat:** `int`.

**Résultat:** `WithEntity(id, e => e.Y)`.

**Appels:** `WithEntity`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](FR-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Y)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => WithEntity(id, e => e.Y);
```

<a id="helper-f754b355dd89436c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `message`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1564`.

`public void GlobalChatSend(string message)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_ChatMessageCommand(message ?? string.Empty))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_ChatMessageCommand(message ?? string.Empty))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatSend(string message) => Invoke(() => NetClient.Socket.Send_ChatMessageCommand(message ?? string.Empty));
```

<a id="helper-f1fd2cd2b705b17f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HasDoorAt`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`, `z`, `map`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1419`.

`public int HasDoorAt(int x, int y, int z, int map)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (Math.Abs(tile.Z - z) > 20) continue; bool isDoor = false; if (tile is Static staticTile) isDoor = staticTile.ItemData.IsDoor; else if (tile is Multi multiTile) isDoor = multiTile.ItemData.IsDoor; else if (tile is Item itemTile) isDoor = itemTile.ItemData.IsDoor; if (isDoor) return 1; } return 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (Math.Abs(tile.Z - z) > 20) continue; bool isDoor = false; if (tile is Static staticTile) isDoor = staticTile.ItemData.IsDoor; else if (tile is Multi multiTile) isDoor = multiTile.ItemData.IsDoor; else if (tile is Item itemTile) isDoor = itemTile.ItemData.IsDoor; if (isDoor) return 1; } return 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int HasDoorAt(int x, int y, int z, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

                return 0;

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (Math.Abs(tile.Z - z) > 20)

                    continue;



                bool isDoor = false;

                if (tile is Static staticTile)

                    isDoor = staticTile.ItemData.IsDoor;

                else if (tile is Multi multiTile)

                    isDoor = multiTile.ItemData.IsDoor;

                else if (tile is Item itemTile)

                    isDoor = itemTile.ItemData.IsDoor;



                if (isDoor)

                    return 1;

            }

            return 0;

        });
```

<a id="helper-fd3c134a852fbffb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1441`.

`public void HelpRequest()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(GameActions.RequestHelp)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(GameActions.RequestHelp)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void HelpRequest() => Invoke(GameActions.RequestHelp);
```

<a id="helper-f143eb7f3ad9292f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1531`.

`public int InParty()`

**Résultat:** `int`.

**Résultat:** `Invoke(() => _world.Party.Leader != 0 ? 1 : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Party.Leader != 0 ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Party.Leader != 0 ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

<a id="helper-f9c8d34ef23eef49"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`

Transmet le travail au thread du jeu et tient compte de l’annulation.

**Paramètres:** `callback`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4013`.

`private T Invoke<T>(Func<T> callback)`

**Résultat:** `T`.

**Résultat:** `_manager.InvokeOnGameThread(callback, _cancellationToken)`.

**Appels:** `_manager.InvokeOnGameThread`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`](FR-Runtime-Helpers-7#helper-72227f05419d5088): `_manager.InvokeOnGameThread(callback, _cancellationToken)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`](FR-Runtime-Helpers-6#helper-6d69523cc2d50ec1): `_manager.InvokeOnGameThread(callback, _cancellationToken)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private T Invoke<T>(Func<T> callback) => _manager.InvokeOnGameThread(callback, _cancellationToken);
```

<a id="helper-f441b7694ce5c2a7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:584`.

`public int IsMoving()`

**Résultat:** `int`.

**Résultat:** `Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

<a id="helper-f9c40f5c90b53d69"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `mobile`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3815`.

`private bool IsSelfMobile(Mobile mobile)`

**Résultat:** `bool`.

**Résultat:** `player != null && (ReferenceEquals(mobile, player) || mobile?.Serial == player.Serial)`.

**Appels:** `ReferenceEquals`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private bool IsSelfMobile(Mobile mobile)

        {

            PlayerMobile player = _world.Player;

            return player != null && (ReferenceEquals(mobile, player) || mobile?.Serial == player.Serial);

        }
```

<a id="helper-f2bbd82ff5829c85"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1390`.

`public void KeyPress(int key)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { RequireGameInput(); keybd_event((byte)key, 0, 0, UIntPtr.Zero); keybd_event((byte)key, 0, 2, UIntPtr.Zero); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { RequireGameInput(); keybd_event((byte)key, 0, 0, UIntPtr.Zero); keybd_event((byte)key, 0, 2, UIntPtr.Zero); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameInput`](FR-Runtime-Helpers-5#helper-5a0d392521ac4227): `RequireGameInput()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => Invoke(() =>

        {

            RequireGameInput();

            keybd_event((byte)key, 0, 0, UIntPtr.Zero);

            keybd_event((byte)key, 0, 2, UIntPtr.Zero);

        });
```

<a id="helper-f64758d6b573bfc5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3660`.

`public void LoadHotkeys()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_world.Macros.Load)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_world.Macros.Load)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void LoadHotkeys() => Invoke(_world.Macros.Load);
```

<a id="helper-f7bc54d369cf0f6d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindContainer`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `item`, `containerId`, `range`, `recursive`, `checkVertical`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3850`.

`private bool MatchesFindContainer(Item item, int containerId, int range, bool recursive, bool checkVertical = true)`

**Résultat:** `bool`.

**Résultat:** `item.RootContainer == _world.Player?.Serial`; `recursive ? IsInsideContainer(item, (uint)containerId) : item.Container == (uint)containerId`; `true`.

**Appels:** `Math.Abs`, `IsInsideContainer`.

**Conditions:** `containerId == -1 || containerId == 0`; `containerId == 1`; `containerId > 1`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindContainer(Item item, int containerId, int range, bool recursive, bool checkVertical = true)

        {

            if (containerId == -1 || containerId == 0)

                return item.RootContainer == _world.Player?.Serial;

            if (containerId == 1)

                return item.OnGround && item.Distance <= range

                    && (!checkVertical || _world.Player == null || Math.Abs(item.Z - _world.Player.Z) <= State.FindVertical);

            if (containerId > 1)

                return recursive ? IsInsideContainer(item, (uint)containerId) : item.Container == (uint)containerId;

            return true;

        }
```

<a id="helper-f125a59b04870f35"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`, `unknown`, `minTile`, `maxTile`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3282`.

`public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)`

**Résultat:** `string`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map is null) return "0x0000"; GameObject tile = _world.Map.GetTile(x, y); while (tile != null) { if (tile.Graphic >= minTile && tile.Graphic <= maxTile) { return $"0x{tile.Graphic:X4}"; } tile = tile.TNext; } return "0x0000"; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map is null) return "0x0000"; GameObject tile = _world.Map.GetTile(x, y); while (tile != null) { if (tile.Graphic >= minTile && tile.Graphic <= maxTile) { return $"0x{tile.Graphic:X4}"; } tile = tile.TNext; } return "0x0000"; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile) => Invoke(() =>

        {

            if (_world.Map is null) return "0x0000";

            GameObject tile = _world.Map.GetTile(x, y);

            while (tile != null)

            {

                if (tile.Graphic >= minTile && tile.Graphic <= maxTile)

                {

                    return $"0x{tile.Graphic:X4}";

                }

                tile = tile.TNext;

            }

            return "0x0000";

        });
```

<a id="helper-fa1dd6bd15c9fbeb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1409`.

`public void ReplyServerPrompt(string text)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

<a id="helper-fd3614fee3c8d926"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:944`.

`public int RequestInteractiveTileInfoTarget()`

**Résultat:** `int`.

**Résultat:** `0`.

**Appels:** `Invoke`.

**Conditions:** `!_interactiveCommands`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { bool valid = selected != null && selected is not Entity; string result = valid ? FormatTileInfo(selected, _world.MapIndex) : "UO.InfoTile: select a land or static map tile, not an item or mobile."; if (valid) OpenInteractiveInfoGump("C# Tile Information", result); PrintInteractiveResult(result); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.InfoTile: target a land or static map tile."); return 1; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { bool valid = selected != null && selected is not Entity; string result = valid ? FormatTileInfo(selected, _world.MapIndex) : "UO.InfoTile: select a land or static map tile, not an item or mobile."; if (valid) OpenInteractiveInfoGump("C# Tile Information", result); PrintInteractiveResult(result); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.InfoTile: target a land or static map tile."); return 1; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatTileInfo`](FR-Runtime-Helpers-2#helper-218ac297b5b5a7be): `FormatTileInfo(selected, _world.MapIndex)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`](FR-Runtime-Helpers-2#helper-263734bf178089ea): `OpenInteractiveInfoGump("C# Tile Information", result)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](FR-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult(result)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](FR-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.InfoTile: target a land or static map tile.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveTileInfoTarget()

        {

            if (!_interactiveCommands)

                return 0;



            return Invoke(() =>

            {

                _world.TargetManager.SetTargeting(selected =>

                {

                    bool valid = selected != null && selected is not Entity;

                    string result = valid

                        ? FormatTileInfo(selected, _world.MapIndex)

                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";

                    if (valid)

                        OpenInteractiveInfoGump("C# Tile Information", result);

                    PrintInteractiveResult(result);

                }, 0, TargetType.Neutral);

                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");

                return 1;

            });

        }
```

<a id="helper-f3521d4999bb4b41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `message`, `color`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1397`.

`public void Say(string message, int color)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { GameActions.Say(message ?? string.Empty, unchecked((ushort)color), allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND); ReportStatus($"UO.UOSayColor delivered through ClassicUO server speech (hue=0x{unchecked((ushort)color):X4})"); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { GameActions.Say(message ?? string.Empty, unchecked((ushort)color), allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND); ReportStatus($"UO.UOSayColor delivered through ClassicUO server speech (hue=0x{unchecked((ushort)color):X4})"); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](FR-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.UOSayColor delivered through ClassicUO server speech (hue=0x{unchecked((ushort)color):X4})")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Say(string message, int color) => Invoke(() =>

        {

            GameActions.Say(message ?? string.Empty, unchecked((ushort)color),

                allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND);

            ReportStatus($"UO.UOSayColor delivered through ClassicUO server speech (hue=0x{unchecked((ushort)color):X4})");

        });
```

<a id="helper-f02aef613d7d9541"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`

Lit la valeur actuelle du personnage dans le modèle local du client.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:134`.

`public int Self`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player ? unchecked((int)player.Serial) : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player ? unchecked((int)player.Serial) : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Self => Invoke(() => _world.Player is { IsDestroyed: false } player

            ? unchecked((int)player.Serial) : 0);
```

<a id="helper-f2ddd7d7cdb30875"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `reply`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3569`.

`public void SendShopReply(string reply)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Shops.Last is { } shop) { shop.Reply(reply); return; } ShopGump gump = UIManager.Gumps.OfType<ShopGump>().LastOrDefault(item => item.World == _world && !item.IsDisposed && item.ShopState == null); if (gump == null) Error("UO.SendShopReply: no active vendor offer"); else gump.SendYokoShopReply(reply); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Shops.Last is { } shop) { shop.Reply(reply); return; } ShopGump gump = UIManager.Gumps.OfType<ShopGump>().LastOrDefault(item => item.World == _world && !item.IsDisposed && item.ShopState == null); if (gump == null) Error("UO.SendShopReply: no active vendor offer"); else gump.SendYokoShopReply(reply); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.SendShopReply: no active vendor offer")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(string reply) => Invoke(() =>

        {

            if (_world.Shops.Last is { } shop) { shop.Reply(reply); return; }

            ShopGump gump = UIManager.Gumps.OfType<ShopGump>().LastOrDefault(item => item.World == _world && !item.IsDisposed && item.ShopState == null);

            if (gump == null)

                Error("UO.SendShopReply: no active vendor offer");

            else

                gump.SendYokoShopReply(reply);

        });
```

<a id="helper-f8d64fb3c413a3c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1526`.

`public void StopMoving()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.StopFollowing(); _world.Player?.Pathfinder.StopAutoWalk(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.StopFollowing(); _world.Player?.Pathfinder.StopAutoWalk(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`](FR-Runtime-Helpers-1#helper-1595c06522e71b22): `_manager.StopFollowing()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void StopMoving() => Invoke(() =>

        {

            _manager.StopFollowing();

            _world.Player?.Pathfinder.StopAutoWalk();

        });
```

<a id="helper-fb1485e00b69450c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `windowIndex`, `checkbox`, `state`, `setState`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:651`.

`public int TradeCheck(int windowIndex, int checkbox, int state, bool setState)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); if (gump == null || checkbox < 0 || checkbox > 1) return 0; if (setState && checkbox == 0 && gump.ImAccepting != (state != 0)) { gump.ImAccepting = state != 0; GameActions.AcceptTrade(gump.ID1, gump.ImAccepting); } return (checkbox == 0 ? gump.ImAccepting : gump.HeIsAccepting) ? 1 : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); if (gump == null || checkbox < 0 || checkbox > 1) return 0; if (setState && checkbox == 0 && gump.ImAccepting != (state != 0)) { gump.ImAccepting = state != 0; GameActions.AcceptTrade(gump.ID1, gump.ImAccepting); } return (checkbox == 0 ? gump.ImAccepting : gump.HeIsAccepting) ? 1 : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](FR-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(windowIndex)`.
- [`ClassicUO.Game.GameActions.AcceptTrade`](FR-Runtime-Helpers-5#helper-5679cb0a82d26ca2): `GameActions.AcceptTrade(gump.ID1, gump.ImAccepting)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(int windowIndex, int checkbox, int state, bool setState) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            if (gump == null || checkbox < 0 || checkbox > 1)

                return 0;

            if (setState && checkbox == 0 && gump.ImAccepting != (state != 0))

            {

                gump.ImAccepting = state != 0;

                GameActions.AcceptTrade(gump.ID1, gump.ImAccepting);

            }

            return (checkbox == 0 ? gump.ImAccepting : gump.HeIsAccepting) ? 1 : 0;

        });
```

<a id="helper-fdd0547985e4bde3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `windowIndex`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:641`.

`public int TradeOpponent(int windowIndex)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID2 ?? 0); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID2 ?? 0); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](FR-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(windowIndex)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TradeOpponent(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID2 ?? 0);

        });
```

<a id="helper-f94cf662ee168973"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `layer`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2022`.

`public int Unequip(int layer)`

**Résultat:** `int`.

**Résultat:** `UnequipExpected(layer, null)`.

**Appels:** `UnequipExpected`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnequipExpected`](FR-Runtime-Helpers-E#helper-e2529023bf9add7e): `UnequipExpected(layer, null)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Unequip(int layer) => UnequipExpected(layer, null);
```

<a id="helper-fc4696da57854248"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `nameOrId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:297`.

`public int UseVirtue(string nameOrId)`

**Résultat:** `int`.

**Résultat:** `0`; `1`.

**Appels:** `.Trim().ToLowerInvariant`, `.Trim`, `int.TryParse`, `Invoke`.

**Conditions:** `id < 1 || id > 8`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_InvokeVirtueRequest((byte)id))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_InvokeVirtueRequest((byte)id))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseVirtue(string nameOrId)

        {

            int id = nameOrId?.Trim().ToLowerInvariant() switch

            {

                "honor" => 1, "sacrifice" => 2, "valor" => 3,

                "compassion" => 4, "honesty" => 5, "humility" => 6,

                "justice" => 7, "spirituality" => 8,

                _ => int.TryParse(nameOrId, out int value) ? value : 0

            };

            if (id < 1 || id > 8) return 0;

            Invoke(() => NetClient.Socket.Send_InvokeVirtueRequest((byte)id));

            return 1;

        }
```

<a id="helper-f8090edc466b00b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id1`, `id2`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:826`.

`public void WaitTargetObject(int id1, int id2)`

**Résultat:** `void`.

**Appels:** `_manager.QueueTarget`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`](FR-Runtime-Helpers-7#helper-7f8e9cdda7f8f815): `_manager.QueueTarget((uint)id1, _cancellationToken)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`](FR-Runtime-Helpers-7#helper-7f8e9cdda7f8f815): `_manager.QueueTarget((uint)id2, _cancellationToken)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            _manager.QueueTarget((uint)id1, _cancellationToken);

            _manager.QueueTarget((uint)id2, _cancellationToken);

        }
```

<a id="helper-f9404e7d91891691"></a>
## `ClassicUO.Game.Managers.ClientFontManager.Invalidate`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClientFontManager.cs:182`.

`internal static void Invalidate()`

**Résultat:** `void`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal static void Invalidate()

        {

            unchecked

            {

                _revision++;

            }

        }
```

<a id="helper-f8e91e23441f8b8c"></a>
## `ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredText`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:34`.

`internal static void AddYokoIgnoredText(string text)`

**Résultat:** `void`.

**Appels:** `string.IsNullOrWhiteSpace`, `_yokoIgnoredText.Add`, `text.Trim`.

**Conditions:** `!string.IsNullOrWhiteSpace(text)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

<a id="helper-fa91d65ed671e3f8"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2810`.

`internal int GetScriptsCount()`

**Résultat:** `int`.

**Résultat:** `_running.Count(entry => !entry.Value.Cancellation.IsCancellationRequested)`.

**Appels:** `_running.Count`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptsCount() => _running.Count(entry => !entry.Value.Cancellation.IsCancellationRequested);
```

<a id="helper-f71902e6e1bf378b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.HasServerTargetCursor`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3322`.

`private bool HasServerTargetCursor()`

**Résultat:** `bool`.

**Résultat:** `_world.TargetManager.IsServerTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private bool HasServerTargetCursor() => _world.TargetManager.IsServerTarget;
```

<a id="helper-fd8feb842e687aea"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SelectFileEntryPoint`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `procedures`, `filePath`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2903`.

`internal static YokoProcedureInfo SelectFileEntryPoint(IEnumerable<YokoProcedureInfo> procedures, string filePath)`

**Résultat:** `YokoProcedureInfo`.

**Appels:** `(procedures ?? Enumerable.Empty<YokoProcedureInfo>())
                .Where(item => item.CanRun
                    && item.Kind.Equals("C#", StringComparison.Ordinal)
                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))
                .OrderBy(item => item.LineNumber)
                .FirstOrDefault`, `(procedures ?? Enumerable.Empty<YokoProcedureInfo>())
                .Where(item => item.CanRun
                    && item.Kind.Equals("C#", StringComparison.Ordinal)
                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))
                .OrderBy`, `(procedures ?? Enumerable.Empty<YokoProcedureInfo>())
                .Where`, `Enumerable.Empty<YokoProcedureInfo>`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal static YokoProcedureInfo SelectFileEntryPoint(IEnumerable<YokoProcedureInfo> procedures, string filePath)
        {
            // Discovery publishes one C# file/project entry. Helper methods
            // stay inside that program and are never separate file launches.
            return (procedures ?? Enumerable.Empty<YokoProcedureInfo>())
                .Where(item => item.CanRun
                    && item.Kind.Equals("C#", StringComparison.Ordinal)
                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))
                .OrderBy(item => item.LineNumber)
                .FirstOrDefault();
        }
```

<a id="helper-f9e5e3193e9db113"></a>
## `InjectionScript.Runtime.InjectionApi.GetWordCount`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `value`, `delimiter`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:47`.

`private static int GetWordCount(string value,string delimiter)`

**Résultat:** `int`.

**Résultat:** `SplitWords(value,delimiter).Length`.

**Appels:** `SplitWords`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](FR-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```

<a id="helper-f2ebe165524baff7"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `arguments`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3945`.

`private void AddType(InjectionValue[] arguments)`

**Résultat:** `void`.

**Appels:** `NamedTypes.ValidateName`, `state.Types.Set`, `ResolveType`, `SystemMessage`, `selection.SelectType`.

**Conditions:** `arguments[0].Kind != InjectionValueKind.String`; `arguments.Length == 2`; `arguments[1].Kind != InjectionValueKind.Integer && arguments[1].Kind != InjectionValueKind.String`; `!(bridge is IApiTypeSelectionBridge selection)`.

**Appels:**
- [`InjectionScript.Runtime.State.NamedTypes.ValidateName`](FR-Runtime-Helpers-3#helper-3bc5dc974a3b1bd4): `NamedTypes.ValidateName(arguments[0].String)`.
- [`InjectionScript.Runtime.State.NamedTypes.Set`](FR-Runtime-Helpers-2#helper-2953e9b90d7902b2): `state.Types.Set(name, ResolveType(arguments[1]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.AddType: select an item or mobile for '{name}'.")`.
- [`InjectionScript.Runtime.State.NamedTypes.Set`](FR-Runtime-Helpers-2#helper-2953e9b90d7902b2): `state.Types.Set(name, selected.Value)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.AddType: '{name}' = 0x{selected.Value:X4}.")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.AddType: selection cancelled or not an item/mobile; previous type preserved.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void AddType(InjectionValue[] arguments)

        {

            if (arguments[0].Kind != InjectionValueKind.String)

                throw new NativeSubrutineException("UO.AddType name must be a string.");

            string name = NamedTypes.ValidateName(arguments[0].String);

            if (arguments.Length == 2)

            {

                if (arguments[1].Kind != InjectionValueKind.Integer && arguments[1].Kind != InjectionValueKind.String)

                    throw new NativeSubrutineException("UO.AddType type must be an integer graphic or a registered type name.");

                state.Types.Set(name, ResolveType(arguments[1]));

                return;

            }

            if (!(bridge is IApiTypeSelectionBridge selection))

                throw new NativeSubrutineException("UO.AddType interactive selection is unavailable in this host.");

            SystemMessage($"UO.AddType: select an item or mobile for '{name}'.");

            int? selected = selection.SelectType();

            if (selected.HasValue)

            {

                state.Types.Set(name, selected.Value);

                SystemMessage($"UO.AddType: '{name}' = 0x{selected.Value:X4}.");

            }

            else

                SystemMessage("UO.AddType: selection cancelled or not an item/mobile; previous type preserved.");

        }
```

<a id="helper-f63ff3905cab5841"></a>
## `InjectionScript.Runtime.InjectionApiUO.Arm`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5594`.

`public void Arm(string name)`

**Résultat:** `void`.

**Appels:** `Equip`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](FR-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<a id="helper-fc74e9e407031700"></a>
## `InjectionScript.Runtime.InjectionApiUO.Cast`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `spellName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5833`.

`public int Cast(string spellName)`

**Résultat:** `int`.

**Résultat:** `0`; `CastCore(spellName) ? 1 : 0`.

**Appels:** `NumberConversions.TryStr2Int`, `(spellName ?? string.Empty).Trim`, `SystemMessage`, `CastCore`.

**Conditions:** `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.

**Appels:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](FR-Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<a id="helper-fd1bfe16034773e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4825`.

`private int CompactFindNotoriety(InjectionValue[] values)`

**Résultat:** `int`.

**Résultat:** `bridge.FindNotoriety(type, NumberConversions.ToInt(notoriety))`; `0`; `FindFilteredMobileSerial(type, notoriety, distance, nearest, maxZ, color, false)`.

**Appels:** `ResolveType`, `bridge.FindNotoriety`, `NumberConversions.ToInt`, `ResolveCompactDistance`, `bridge.GetFindDistance`, `ToBoolean`, `ResolveCompactMaxZ`, `bridge.GetFindVertical`.

**Conditions:** `values.Length == 2 && notoriety.Kind != InjectionValueKind.String

                && notoriety.Kind != InjectionValueKind.Array`; `values.Length > 6`; `container != -1 && container != 1`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`](FR-Runtime-Helpers-7#helper-70ac09ef1e1fcf41): `bridge.FindNotoriety(type, NumberConversions.ToInt(notoriety))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(notoriety)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](FR-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](FR-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](FR-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](FR-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](FR-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](FR-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(type, notoriety, distance, nearest, maxZ, color, false)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int CompactFindNotoriety(InjectionValue[] values)

        {

            int type = ResolveType(values[0]);

            InjectionValue notoriety = values[1];



            // Keep the exact two-argument Stealth/native contract on the bridge.

            // Extended overloads add the v50 distance/Z/color filters below.

            if (values.Length == 2 && notoriety.Kind != InjectionValueKind.String

                && notoriety.Kind != InjectionValueKind.Array)

                return bridge.FindNotoriety(type, NumberConversions.ToInt(notoriety));

            int distance = values.Length > 2 ? ResolveCompactDistance(values[2]) : bridge.GetFindDistance();

            bool nearest = values.Length > 3 && ToBoolean(values[3]);

            int maxZ = values.Length > 4 ? ResolveCompactMaxZ(values[4]) : bridge.GetFindVertical();

            int color = values.Length > 5 ? NumberConversions.ToInt(values[5]) : -1;

            if (values.Length > 6)

            {

                int container = ConvertContainer(values[6]);

                // Mobiles only exist in the world/ground search scope. An explicit

                // item/container serial cannot contain a Mobile, so the filtered

                // result must be empty instead of silently ignoring the argument.

                if (container != -1 && container != 1)

                    return 0;

            }

            return FindFilteredMobileSerial(type, notoriety, distance, nearest, maxZ, color, false);

        }
```

<a id="helper-f5c9f31e1c9de2e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2256`.

`private InjectionValue CompactGetPathArray3D(InjectionValue[] values)`

**Résultat:** `InjectionValue`.

**Appels:** `BuildPortablePath`, `NumberConversions.ToInt`, `ToBoolean`, `Math.Max`.

**Conditions:** `values == null || values.Length < 10 || values.Length > 16`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`](FR-Runtime-Helpers-B#helper-be0df3cfc7b5aefb): `BuildPortablePath( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]), NumberConversions.ToInt(values[6]), NumberConversions.ToInt(values[7]), NumberConversions.ToInt(values[8]), true, ToBoolean(values[9]), values.Length > 10 ? Math.Max(0, NumberConversions.ToInt(values[10])) : 0, values.Length > 11 ? Math.Max(0, NumberConversions.ToInt(values[11])) : 0, values.Length > 12 && ToBoolean(values[12]), values.Length > 13 && ToBoolean(values[13]), values.Length > 14 && ToBoolean(values[14]), values.Length <= 15 || ToBoolean(values[15]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[6])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[7])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[8])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[9])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[10])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[11])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[12])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[13])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[14])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[15])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetPathArray3D(InjectionValue[] values)

        {

            if (values == null || values.Length < 10 || values.Length > 16)

                throw new NativeSubrutineException("UO.GetPathArray3D expects 10..16 arguments.");

            return BuildPortablePath(

                NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]),

                NumberConversions.ToInt(values[6]), NumberConversions.ToInt(values[7]), NumberConversions.ToInt(values[8]),

                true, ToBoolean(values[9]),

                values.Length > 10 ? Math.Max(0, NumberConversions.ToInt(values[10])) : 0,

                values.Length > 11 ? Math.Max(0, NumberConversions.ToInt(values[11])) : 0,

                values.Length > 12 && ToBoolean(values[12]),

                values.Length > 13 && ToBoolean(values[13]),

                values.Length > 14 && ToBoolean(values[14]),

                values.Length <= 15 || ToBoolean(values[15]));

        }
```

<a id="helper-fe13ff5d3dc984d4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactUseType`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3981`.

`private int CompactUseType(InjectionValue[] values)`

**Résultat:** `int`.

**Résultat:** `0`; `selected`.

**Appels:** `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`, `ResolveCompactDistance`, `bridge.GetFindDistance`, `ToBoolean`, `ResolveCompactMaxZ`, `bridge.GetFindVertical`.

**Conditions:** `values == null || values.Length == 0`; `values.Length > 6`; `nearest`; `selected == 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](FR-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](FR-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](FR-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](FR-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](FR-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](FR-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](FR-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.EnumerateUseTypeItems`](FR-Runtime-Helpers-C#helper-cc6e7d40a0e0de3f): `EnumerateUseTypeItems(container)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](FR-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](FR-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveUseTypeWorldHeight`](FR-Runtime-Helpers-F#helper-fe0c53e53dc16c27): `ResolveUseTypeWorldHeight(id, worldHeights, heightChain)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found for UO.UseType.")`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](FR-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(selected)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int CompactUseType(InjectionValue[] values)

        {

            if (values == null || values.Length == 0)

                throw new NativeSubrutineException("UO.UseType requires at least type.");

            if (values.Length > 6)

                throw new NativeSubrutineException("UO.UseType accepts at most type, color, container, distance, nearest, maxZ.");



            int type = ResolveType(values[0]);

            int color = values.Length > 1 ? NumberConversions.ToInt(values[1]) : -1;

            int container = values.Length > 2 ? ConvertContainer(values[2]) : -1;

            int distance = values.Length > 3 ? ResolveCompactDistance(values[3]) : bridge.GetFindDistance();

            bool nearest = values.Length <= 4 || ToBoolean(values[4]);

            int maxZ = values.Length > 5 ? ResolveCompactMaxZ(values[5]) : bridge.GetFindVertical();

            int selfZ = bridge.GetZ(bridge.Self);

            HashSet<int> ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);



            // A contained item's stored Z belongs to its container, not to the world.

            // Cache ancestors for this selection so stacks in the same bag do not

            // repeatedly cross the client bridge to resolve the same owner.

            var worldHeights = new Dictionary<int, int?>();

            var heightChain = new List<int>();



            IEnumerable<int> candidates = EnumerateUseTypeItems(container)

                .Where(id => id > 0 && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => maxZ < 0 || ResolveUseTypeWorldHeight(id, worldHeights, heightChain) is int z

                    && Math.Abs((long)z - selfZ) <= maxZ);



            if (nearest)

                candidates = candidates.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);



            int selected = candidates.FirstOrDefault();

            if (selected == 0)

            {

                SystemMessage("No matching item found for UO.UseType.");

                return 0;

            }



            UseObject(selected);

            return selected;

        }
```

<a id="helper-ff030e1413b18c29"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4092`.

`private int CompactWaitTarget(InjectionValue[] values)`

**Résultat:** `int`.

**Résultat:** `directTarget`; `0`; `selected`.

**Appels:** `TryGetObject`, `WaitTargetObject`, `NumberConversions.ToInt`, `SystemMessage`, `bridge.CancelNextTarget`, `ResolveCompactDistance`, `bridge.GetFindDistance`, `ToBoolean`.

**Conditions:** `values == null || values.Length == 0`; `TryGetObject(targetValue, out int directTarget) && directTarget > 0`; `targetSentinel != 0 && targetSentinel != -1`; `selected <= 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(targetValue, out int directTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(directTarget)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTarget: invalid direct target.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](FR-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](FR-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](FR-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](FR-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[6])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](FR-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredTargetSerial`](FR-Runtime-Helpers-9#helper-99b9fb0ed2baaaca): `FindFilteredTargetSerial(type, color, distance, notoriety, nearest, maxZ)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTarget: no object matches the requested filters; next target request canceled.")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(selected)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int CompactWaitTarget(InjectionValue[] values)

        {

            if (values == null || values.Length == 0)

                throw new NativeSubrutineException("UO.WaitTarget requires at least target.");



            InjectionValue targetValue = values[0];

            if (TryGetObject(targetValue, out int directTarget) && directTarget > 0)

            {

                WaitTargetObject(directTarget);

                return directTarget;

            }



            int targetSentinel = NumberConversions.ToInt(targetValue);

            if (targetSentinel != 0 && targetSentinel != -1)

            {

                SystemMessage("UO.WaitTarget: invalid direct target.");

                bridge.CancelNextTarget();

                return 0;

            }



            InjectionValue type = values.Length > 1 ? values[1] : InjectionValue.MinusOne;

            int color = values.Length > 2 ? NumberConversions.ToInt(values[2]) : -1;

            int distance = values.Length > 3 ? ResolveCompactDistance(values[3]) : bridge.GetFindDistance();

            InjectionValue notoriety = values.Length > 4 ? values[4] : InjectionValue.MinusOne;

            bool nearest = values.Length <= 5 || ToBoolean(values[5]);

            int maxZ = values.Length > 6 ? ResolveCompactMaxZ(values[6]) : bridge.GetFindVertical();



            int selected = FindFilteredTargetSerial(type, color, distance, notoriety, nearest, maxZ);

            if (selected <= 0)

            {

                SystemMessage("UO.WaitTarget: no object matches the requested filters; next target request canceled.");

                bridge.CancelNextTarget();

                return 0;

            }



            WaitTargetObject(selected);

            return selected;

        }
```

<a id="helper-f2f5e82fcd56a770"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertLayer`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `layer`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6412`.

`private string ConvertLayer(int layer)`

**Résultat:** `string`.

**Appels:** `layerNumberToName.TryGetValue`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private string ConvertLayer(int layer) => layerNumberToName.TryGetValue(layer, out string name)

            ? name

            : $"0x{layer:X2}";
```

<a id="helper-fdb6ac45845269ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dead`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3759`.

`public int Dead(InjectionValue id)`

**Résultat:** `int`.

**Résultat:** `Dead()`; `serial > 0 ? bridge.IsDead(serial) : 0`.

**Appels:** `GetObject`, `Dead`, `bridge.IsDead`.

**Conditions:** `serial == bridge.Self`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](FR-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](FR-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<a id="helper-fe62b19e041044cb"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeRecordingText`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2800`.

`private static string DecodeRecordingText(string value)`

**Résultat:** `string`.

**Résultat:** `Encoding.UTF8.GetString(Convert.FromBase64String(value ?? string.Empty))`.

**Appels:** `Encoding.UTF8.GetString`, `Convert.FromBase64String`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string DecodeRecordingText(string value)

            => Encoding.UTF8.GetString(Convert.FromBase64String(value ?? string.Empty));
```

<a id="helper-f319dd5066d7e4f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `id`, `amount`, `timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5245`.

`public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)`

**Résultat:** `int`.

**Résultat:** `0`; `result`; `1`.

**Appels:** `GetObject`, `NumberConversions.ToInt`, `Math.Max`, `bridge.DragItem`, `DateTime.UtcNow.AddMilliseconds`, `bridge.Picking`, `bridge.Wait`, `SystemMessage`.

**Conditions:** `serial == 0`; `result == 0 || timeoutMs <= 0`; `bridge.Picking() != 0`; `DateTime.UtcNow >= deadline`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](FR-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](FR-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a id="helper-fc00d50d9cab870e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `layer`, `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5740`.

`public int Equip(string layer, string id)`

**Résultat:** `int`.

**Résultat:** `Equip(layer, GetObject(id))`.

**Appels:** `Equip`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](FR-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<a id="helper-f89f9eff6553a20c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1152`.

`string[] StringArrayArg(int index)`

**Résultat:** `string[]`.

**Résultat:** `Array.Empty<string>()`.

**Appels:** `Array.Empty<string>`, `arguments[index].Array.Select(value => value.ToString()).ToArray`, `arguments[index].Array.Select`, `Text`.

**Conditions:** `index >= arguments.Length`.

**Appels:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
string[] StringArrayArg(int index)

            {

                if (index >= arguments.Length) return Array.Empty<string>();

                return arguments[index].Kind == InjectionValueKind.Array

                    ? arguments[index].Array.Select(value => value.ToString()).ToArray()

                    : new[] { Text(index) };

            }
```

<a id="helper-fe538a1750e9b41d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1742`.

**Résultat:** `new InjectionValue(legacyId)`.

**Conditions:** `arguments[0].Kind != InjectionValueKind.Array`; `arguments[0].Kind == InjectionValueKind.String && !NumberConversions.TryStr2Int(arguments[0].String, out graphic)`; `arguments[0].Array.Length < 4`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](FR-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](FR-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]), NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](FR-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a id="helper-fc46178a6c1a60e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1288`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](FR-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "autosell":

                    bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<a id="helper-fcfa5ca733504de5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1596`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](FR-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<a id="helper-f163501b231ae31c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2007`.

`new []`

**Résultat:** `[]`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](FR-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](FR-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](FR-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<a id="helper-fb3378221a657d3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1231`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-fcdccc334718ea55"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1485`.

**Résultat:** `new InjectionValue(bridge.FindFullQuantity())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](FR-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](FR-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "countex":

                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);

                    return new InjectionValue(bridge.FindFullQuantity());
```

<a id="helper-f230bc603d709397"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1303`.

**Résultat:** `new InjectionValue(state.DisconnectedTime.ToOADate())`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](FR-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<a id="helper-f10bb012b7c803ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1497`.

**Résultat:** `new InjectionValue(bridge.FireResistance)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](FR-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<a id="helper-fba3d54c9d334e2a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1591`.

**Résultat:** `StringArray(bridge.GetMenuItems(Text(0), true))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](FR-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<a id="helper-fd4389d20cfb353e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1372`.

**Résultat:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`](FR-Runtime-Helpers-B#helper-bb0f8ec9e3c6066a): `bridge.GetStamina(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](FR-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getstam": return new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina);
```

<a id="helper-fcebda33d6606690"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1425`.

**Résultat:** `new InjectionValue(bridge.GetTooltip(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](FR-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<a id="helper-fef7d3a8ed043652"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1516`.

**Résultat:** `new InjectionValue(bridge.GetTradeOpponent(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](FR-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<a id="helper-f699f03db152709c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1915`.

**Résultat:** `new InjectionValue(bridge.GlobalChatActiveChannel())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](FR-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<a id="helper-f22f86662f5910e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1918`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](FR-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<a id="helper-fd308f0d26dad287"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1910`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-f9cab30a51909ffd"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1511`.

**Résultat:** `new InjectionValue(bridge.IsContainer(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](FR-Runtime-Helpers-8#helper-88b67d2b832dbfba): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<a id="helper-f92edbe70ba8eb0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1364`.

**Résultat:** `new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<a id="helper-f6f5f16c273c671c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1837`.

**Résultat:** `new InjectionValue(state.LastStepUsedDoor)`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a id="helper-f7b8d2ff632f4086"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1907`.

**Résultat:** `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<a id="helper-f57d4a0c8a2f4e9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1701`.

**Résultat:** `new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](FR-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-f40b6fb3331204e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1503`.

**Résultat:** `new InjectionValue(bridge.FollowersMax)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](FR-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<a id="helper-f388616b2852ce1d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1558`.

**Résultat:** `new InjectionValue(bridge.ProfileName)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](FR-Runtime-Helpers-A#helper-afe83dff6caaf76f): `bridge.ProfileName`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<a id="helper-ff20f15b59b31eb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1679`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](FR-Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<a id="helper-f18b689d444fc74d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1965`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](FR-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](FR-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a id="helper-f164857b005353fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1319`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`](FR-Runtime-Helpers-9#helper-96e0e556261c7083): `bridge.SetAutoBuyDelay(state.AutoBuyDelay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setautobuydelay":

                    state.AutoBuyDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);

                    return InjectionValue.Unit;
```

<a id="helper-fdb48d3c8e2796ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2018`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setglobal":

                    state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2);

                    return InjectionValue.Unit;
```

<a id="helper-f7bbd8d82fe16e41"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1343`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](FR-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](FR-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-f1b52d1eb691c526"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1526`.

**Résultat:** `new InjectionValue(bridge.StartScript(Text(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`](FR-Runtime-Helpers-6#helper-6daa5764082c0242): `bridge.StartScript(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "startscript": return new InjectionValue(bridge.StartScript(Text(0)));
```

<a id="helper-f9b0c8595e148d08"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1335`.

**Résultat:** `new InjectionValue(state.MoveThroughNpc)`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a id="helper-ffaf14642f854e72"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `index`, `fallback`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2826`.

`int Arg(int index, int fallback = 0)`

**Résultat:** `int`.

**Résultat:** `fallback`; `serial`; `NumberConversions.ToInt(arguments[index])`.

**Appels:** `TryGetObject`, `NumberConversions.ToInt`.

**Conditions:** `index >= arguments.Length`; `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[index])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
int Arg(int index, int fallback = 0)

            {

                if (index >= arguments.Length) return fallback;

                if (arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)) return serial;

                return NumberConversions.ToInt(arguments[index]);

            }
```

<a id="helper-fe4fd1249a6c11f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2887`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](FR-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<a id="helper-f515f9c3254e6c2f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2963`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<a id="helper-f39840976ee8ced2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2975`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](FR-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a id="helper-f777f9c0ed1a103c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2971`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](FR-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](FR-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<a id="helper-f79bf12bbaa43b6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `journalText`, `patternsText`, `equals`, `ignoreCase`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5533`.

`private static int FindJournalPatternId(string journalText, string patternsText, bool equals, bool ignoreCase)`

**Résultat:** `int`.

**Résultat:** `-1`; `i`.

**Appels:** `(patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select(pattern => pattern.Trim())

                .Where(pattern => pattern.Length > 0)

                .ToArray`, `(patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select(pattern => pattern.Trim())

                .Where`, `(patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select`, `(patternsText ?? string.Empty)

                .Split`, `candidate.Equals`, `candidate.IndexOf`.

**Conditions:** `patterns.Length == 0`; `found`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static int FindJournalPatternId(string journalText, string patternsText, bool equals, bool ignoreCase)

        {

            string[] patterns = (patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select(pattern => pattern.Trim())

                .Where(pattern => pattern.Length > 0)

                .ToArray();

            if (patterns.Length == 0)

                return -1;



            string candidate = journalText ?? string.Empty;

            StringComparison comparison = ignoreCase ? StringComparison.OrdinalIgnoreCase : StringComparison.Ordinal;

            for (int i = 0; i < patterns.Length; i++)

            {

                bool found = equals

                    ? candidate.Equals(patterns[i], comparison)

                    : candidate.IndexOf(patterns[i], comparison) >= 0;

                if (found)

                    return i;

            }

            return -1;

        }
```

<a id="helper-fdd414f5fdb81c43"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `minX`, `minY`, `maxX`, `maxY`, `map`, `tileTypes`, `statics`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2394`.

`private InjectionValue FindPortableTiles(int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics)`

**Résultat:** `InjectionValue`.

**Résultat:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(result.ToArray())`.

**Appels:** `Array.Empty<int>`, `Math.Min`, `Math.Max`, `Array.Empty<InjectionValue>`, `bridge.Wait`, `scheduler.ExecutePathQuerySlice`, `ScanSlice`, `result.ToArray`.

**Conditions:** `(uint)minX > ushort.MaxValue || (uint)minY > ushort.MaxValue

                || (uint)maxX > ushort.MaxValue || (uint)maxY > ushort.MaxValue

                || (uint)map > byte.MaxValue`; `((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L`; `map != bridge.WorldNumber`; `bridge is IApiPathQueryScheduler scheduler`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](FR-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](FR-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles::ScanSlice`](FR-Runtime-Helpers-C#helper-c646d91f9c8089a5): `ScanSlice()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](FR-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private InjectionValue FindPortableTiles(int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics)
        {
            if ((uint)minX > ushort.MaxValue || (uint)minY > ushort.MaxValue
                || (uint)maxX > ushort.MaxValue || (uint)maxY > ushort.MaxValue
                || (uint)map > byte.MaxValue)
                throw new NativeSubrutineException("Tile coordinates must be 0..65535 and map 0..255.");

            var result = new List<InjectionValue>();
            var wanted = new HashSet<int>(tileTypes ?? Array.Empty<int>());
            int firstX = Math.Min(minX, maxX);
// …
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("Tile search area is limited to 1,000,000 cells per call.");
            if (map != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());
// …
                if (map != bridge.WorldNumber) { mapChanged = true; return; }
// …
                    if (cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000) break;
                    if (!statics)
// …
                        if (tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0])))
// …
                            if (wanted.Count == 0 || wanted.Contains(records[i]))
// …
                    if (++y > lastY) { y = firstY; x++; }
// …
                if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(ScanSlice);
// …
                if (mapChanged) return new InjectionValue(Array.Empty<InjectionValue>());
// …
            return new InjectionValue(result.ToArray());
// …
```

Le fichier source contient le code complet ; les extraits exacts suivent.

<a id="helper-f980607d06f5862f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDir`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3637`.

`public int GetDir()`

**Résultat:** `int`.

**Résultat:** `GetDir("self")`.

**Appels:** `GetDir`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-F#helper-fd1142a34d004147): `GetDir("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```

<a id="helper-fd1142a34d004147"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDir`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3638`.

`public int GetDir(string id)`

**Résultat:** `int`.

**Résultat:** `GetDir(GetObject(id))`.

**Appels:** `GetDir`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-5#helper-524e6476c4489f1e): `GetDir(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```

<a id="helper-f963441b411eda08"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3614`.

`public string GetGraphics()`

**Résultat:** `string`.

**Résultat:** `GetGraphics(bridge.Self)`.

**Appels:** `GetGraphics`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](FR-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```

<a id="helper-f4bc12154782bfdc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetInfo`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `arg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3602`.

`private string GetInfo(string arg)`

**Résultat:** `string`.

**Résultat:** `GetName("self")`; `"UNKNOWN"`.

**Appels:** `arg.Equals`, `GetName`.

**Conditions:** `arg.Equals("character", StringComparison.Ordinal)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<a id="helper-fbbd6498d44d9eb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetKey`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `direction`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3483`.

`private int GetKey(int direction)`

**Résultat:** `int`.

**Résultat:** `33`; `39`; `34`; `40`; `35`; `37`.

**Conditions:** `direction == 0`; `direction == 1`; `direction == 2`; `direction == 3`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int GetKey(int direction)

        {

            if (direction == 0)

                return 33;

            else if (direction == 1)

                return 39;

            else if (direction == 2)

                return 34;

            else if (direction == 3)

                return 40;

            else if (direction == 4)

                return 35;

            else if (direction == 5)

                return 37;

            else if (direction == 6)

                return 36;

            else if (direction == 7)

                return 38;



            throw new NativeSubrutineException($"Invalid movement direction {direction}. Expected a value from 0 through 7.");

        }
```

<a id="helper-f6aaa9b12f9ebb7d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetSerial`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3742`.

`public string GetSerial(string id)`

**Résultat:** `string`.

**Résultat:** `NumberConversions.ToHex(GetObject(id))`.

**Appels:** `NumberConversions.ToHex`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<a id="helper-f77c0bca38007aa5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStatus`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3927`.

`public void GetStatus(int id)`

**Résultat:** `void`.

**Appels:** `bridge.GetStatus`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](FR-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a id="helper-fec2024fe8a09d3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3568`.

`public int GetZ(string id)`

**Résultat:** `int`.

**Résultat:** `GetZ(GetObject(id))`.

**Appels:** `GetZ`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](FR-Runtime-Helpers-7#helper-752272810a7d883a): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<a id="helper-fb1ebcc94971dab1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3768`.

`public int Hidden(int id)`

**Résultat:** `int`.

**Résultat:** `bridge.Hidden(id)`.

**Appels:** `bridge.Hidden`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```

<a id="helper-f539198b3c3c5dc6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5221`.

`public void Ignore(string id)`

**Résultat:** `void`.

**Appels:** `Ignore`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](FR-Runtime-Helpers-6#helper-648ab5d0b9c490ae): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a id="helper-faeff96fcf78e8f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6053`.

`private static bool IsSupportedLegacyEventName(string name)`

**Résultat:** `bool`.

**Appels:** `string.Equals`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static bool IsSupportedLegacyEventName(string name)

            => string.Equals(name, "SeeNewPlayer", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "Death", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "ChangeHitPoints", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "ChangeMana", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "ChangeStamina", StringComparison.OrdinalIgnoreCase);
```

<a id="helper-fee22eee2bf104fb"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastMessage`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3774`.

`public string LastMessage()`

**Résultat:** `string`.

**Résultat:** `bridge.LastMessage()`.

**Appels:** `bridge.LastMessage`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`](FR-Runtime-Helpers-1#helper-11649e9542d02552): `bridge.LastMessage()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```

<a id="helper-f6bcf6b694790e60"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesMobileFilters`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `id`, `filters`, `selfX`, `selfY`, `selfZ`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3683`.

`private bool MatchesMobileFilters(int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ)`

**Résultat:** `bool`.

**Résultat:** `false`; `true`.

**Appels:** `bridge.GetDistance`, `bridge.GetZ`, `bridge.GetX`, `bridge.GetY`, `bridge.GetGraphics`, `IsHumanBody`, `ExpandMobileFilters`, `(raw ?? "all").Trim().ToLowerInvariant`.

**Conditions:** `bridge.IsDead(id) == 0`; `bridge.IsDead(id) != 0`; `distance > 4`; `distance < 5 || distance > 9`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](FR-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.IsHumanBody`](FR-Runtime-Helpers-6#helper-6f695e00ebdfe0ea): `IsHumanBody(graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExpandMobileFilters`](FR-Runtime-Helpers-E#helper-e215608e1efc0d2c): `ExpandMobileFilters(filters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](FR-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](FR-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private bool MatchesMobileFilters(int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ)

        {

            int distance = bridge.GetDistance(id);

            int z = bridge.GetZ(id);

            int x = bridge.GetX(id);

            int y = bridge.GetY(id);

            int graphic = bridge.GetGraphics(id);

            bool human = IsHumanBody(graphic);

            foreach (string raw in ExpandMobileFilters(filters))

            {

                switch ((raw ?? "all").Trim().ToLowerInvariant())

                {

                    case "": case "all": break;

                    case "dead": if (bridge.IsDead(id) == 0) return false; break;

                    case "alive": if (bridge.IsDead(id) != 0) return false; break;

                    case "near": if (distance > 4) return false; break;

                    case "medium": if (distance < 5 || distance > 9) return false; break;

                    case "far": if (distance < 10) return false; break;

                    case "below": if (z >= selfZ) return false; break;

                    case "above": if (z <= selfZ) return false; break;

                    case "north": if (y >= selfY) return false; break;

                    case "south": if (y <= selfY) return false; break;

                    case "east": if (x <= selfX) return false; break;

                    case "west": if (x >= selfX) return false; break;

                    case "human": if (!human) return false; break;

                    case "npc": if (bridge.IsNpc(id) == 0 || !human) return false; break;

                    case "mob": if (bridge.IsNpc(id) == 0 || human) return false; break;

                    default: throw new NativeSubrutineException($"Unknown FindMobile filter '{raw}'.");

                }

            }

            return true;

        }
```

<a id="helper-f2b7989475d167a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2136`.

`void StopOwnRequest()`

**Résultat:** `void`.

**Appels:** `bridge.StopMoving`, `ownership.StopMovementRequest`.

**Conditions:** `ownership == null`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
void StopOwnRequest()

            {

                if (ownership == null) bridge.StopMoving();

                else ownership.StopMovementRequest(requestId);

            }
```

<a id="helper-fa5b876104294249"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`

Analyse ou résout l’argument selon les règles indiquées dans le code.

**Paramètres:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5058`.

`private HashSet<int> ParseTypeMask(InjectionValue value)`

**Résultat:** `HashSet<int>`.

**Appels:** `ParseIntMask`, `value.Array.Select(ResolveEntry).ToArray`, `value.Array.Select`, `ResolveEntry`.

**Appels:**
- [`InjectionScript.Runtime.State.NamedTypes.TryGet`](FR-Runtime-Helpers-7#helper-76408205f9d00dfc): `state.Types.TryGet(parts[i], out int graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](FR-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(value.Kind == InjectionValueKind.Array ? new InjectionValue(value.Array.Select(ResolveEntry).ToArray()) : ResolveEntry(value))`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask::ResolveEntry`](FR-Runtime-Helpers-8#helper-85d4ef8753484605): `ResolveEntry(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private HashSet<int> ParseTypeMask(InjectionValue value)

        {

            InjectionValue ResolveEntry(InjectionValue entry)

            {

                if (entry.Kind != InjectionValueKind.String) return entry;

                string[] parts = (entry.String ?? string.Empty).Split('|');

                for (int i = 0; i < parts.Length; i++)

                    if (state.Types.TryGet(parts[i], out int graphic))

                        parts[i] = graphic.ToString(CultureInfo.InvariantCulture);

                return new InjectionValue(string.Join("|", parts));

            }

            return ParseIntMask(value.Kind == InjectionValueKind.Array

                ? new InjectionValue(value.Array.Select(ResolveEntry).ToArray()) : ResolveEntry(value));

        }
```

<a id="helper-f745a2499208f808"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadClassName`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:42`.

`private static string ReadClassName(InjectionValue value)`

**Résultat:** `string`.

**Résultat:** `name`.

**Appels:** `(value.String ?? string.Empty).Trim`, `name.IndexOfAny`, `name.Equals`.

**Conditions:** `name.Length == 0 || name == "-1" || name.IndexOfAny(new[] { '|', ',', ';' }) >= 0
                || name.Equals("any", StringComparison.OrdinalIgnoreCase) || name.Equals("all", StringComparison.OrdinalIgnoreCase)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string ReadClassName(InjectionValue value)
        {
            string name = value.Kind == InjectionValueKind.String ? (value.String ?? string.Empty).Trim() : string.Empty;
            if (name.Length == 0 || name == "-1" || name.IndexOfAny(new[] { '|', ',', ';' }) >= 0
                || name.Equals("any", StringComparison.OrdinalIgnoreCase) || name.Equals("all", StringComparison.OrdinalIgnoreCase))
                throw new StatementFailedException("ClassMask: use a nonempty class name without | , ; or reserved any/all/-1.");
            return name;
        }
```

<a id="helper-f57873b3e2886c31"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5460`.

`private JournalEntrySnapshot ReadJournalSnapshot(int index)`

**Résultat:** `JournalEntrySnapshot`.

**Résultat:** `reader.ReadJournalEntry(index)`; `null`.

**Appels:** `reader.ReadJournalEntry`, `bridge.JournalEntryCount`, `bridge.GetJournalText`, `bridge.JournalSerialInt`, `bridge.JournalName`, `NumberConversions.ToInt`, `bridge.JournalColor`, `bridge.JournalFont`.

**Conditions:** `bridge is IApiJournalReader reader`; `index < 0 || index >= bridge.JournalEntryCount()`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](FR-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalText`](FR-Runtime-Helpers-3#helper-335a7ffc7dec04ca): `bridge.GetJournalText(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerialInt`](FR-Runtime-Helpers-1#helper-1b2354c5dc859bf6): `bridge.JournalSerialInt(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalName`](FR-Runtime-Helpers-B#helper-b344f7e45cbbfa56): `bridge.JournalName(index)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(bridge.JournalColor(index))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](FR-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont`](FR-Runtime-Helpers-E#helper-e228572b9238c4f4): `bridge.JournalFont(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMessageType`](FR-Runtime-Helpers-B#helper-b39963fa619af8bb): `bridge.JournalMessageType(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType`](FR-Runtime-Helpers-5#helper-52d28ee1e9bb909e): `bridge.JournalTextType(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp`](FR-Runtime-Helpers-5#helper-5dfb6d70b2500a05): `bridge.JournalTimestamp(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private JournalEntrySnapshot ReadJournalSnapshot(int index)

        {

            if (bridge is IApiJournalReader reader)

                return reader.ReadJournalEntry(index);

            if (index < 0 || index >= bridge.JournalEntryCount())

                return null;

            return new JournalEntrySnapshot(0, index, bridge.GetJournalText(index), bridge.JournalSerialInt(index),

                bridge.JournalName(index), NumberConversions.ToInt(bridge.JournalColor(index)), bridge.JournalFont(index),

                bridge.JournalMessageType(index), bridge.JournalTextType(index), bridge.JournalTimestamp(index));

        }
```

<a id="helper-fe0c53e53dc16c27"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveUseTypeWorldHeight`

Analyse ou résout l’argument selon les règles indiquées dans le code.

**Paramètres:** `id`, `cache`, `chain`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4026`.

`private int? ResolveUseTypeWorldHeight(int id, Dictionary<int, int?> cache, List<int> chain)`

**Résultat:** `int?`.

**Résultat:** `height`.

**Appels:** `chain.Clear`, `cache.TryGetValue`, `chain.Add`, `bridge.ContainerOf`, `bridge.GetZ`.

**Conditions:** `cache.TryGetValue(id, out height)`; `parent <= 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](FR-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int? ResolveUseTypeWorldHeight(int id, Dictionary<int, int?> cache, List<int> chain)

        {

            chain.Clear();

            int? height = null;

            for (int depth = 0; depth < 128; depth++)

            {

                if (cache.TryGetValue(id, out height))

                    break;

                // A repeated unresolved ancestor is malformed cyclic container data.

                cache[id] = null;

                chain.Add(id);

                int parent = bridge.ContainerOf(id);

                if (parent <= 0)

                {

                    height = bridge.GetZ(id);

                    break;

                }

                id = parent;

            }

            foreach (int visited in chain)

                cache[visited] = height;

            return height;

        }
```

<a id="helper-f235666fb4823fd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `entry`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5471`.

`private void SelectJournalEntry(JournalEntrySnapshot entry)`

**Résultat:** `void`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void SelectJournalEntry(JournalEntrySnapshot entry)

        {

            selectedJournalEntry = entry;

            foundedTextIndex = entry?.Index ?? -1;

            foundedTextId = -1;

        }
```

<a id="helper-f1e1a34fe9b9b2fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `name`, `stateValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6001`.

`public void SetEvent(InjectionValue name, InjectionValue stateValue)`

**Résultat:** `void`.

**Appels:** `SetEvent`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](FR-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```

<a id="helper-f593fce9237202cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetGump`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `identifier`, `key`, `stateValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3238`.

`public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)`

**Résultat:** `void`.

**Appels:** `bridge.SetGumpValue`, `identifier.ToString`, `NumberConversions.ToInt`, `stateValue.ToString`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `stateValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a id="helper-ffca0e5f05af8228"></a>
## `InjectionScript.Runtime.InjectionApiUO.SkillVal`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `skillName`, `variant`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5803`.

`public int SkillVal(string skillName, int variant)`

**Résultat:** `int`.

**Résultat:** `0`; `bridge.SkillVal(id)`; `baseValue`; `baseValue - skillValBaselines[id]`; `bridge.SkillLockVal(id)`.

**Appels:** `ConvertSkillName`, `SystemMessage`, `bridge.SkillBaseVal`, `skillValBaselines.ContainsKey`, `bridge.SkillVal`, `bridge.SkillLockVal`.

**Conditions:** `!skillId.HasValue`; `!skillValBaselines.ContainsKey(id)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](FR-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(skillName)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.SkillVal: unknown skill name.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`](FR-Runtime-Helpers-4#helper-40bf33ad295e7cf3): `bridge.SkillBaseVal(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillVal`](FR-Runtime-Helpers-4#helper-46786296a80d20dd): `bridge.SkillVal(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillLockVal`](FR-Runtime-Helpers-5#helper-53ae71b856587264): `bridge.SkillLockVal(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.SkillVal: variant must be 0, 1, 2 or 3.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName, int variant)

        {

            int? skillId = ConvertSkillName(skillName);

            if (!skillId.HasValue)

            {

                SystemMessage("UO.SkillVal: unknown skill name.");

                return 0;

            }



            int id = skillId.Value;

            int baseValue = bridge.SkillBaseVal(id);

            if (!skillValBaselines.ContainsKey(id))

                skillValBaselines[id] = baseValue;



            switch (variant)

            {

                case 0:

                    return bridge.SkillVal(id);

                case 1:

                    return baseValue;

                case 2:

                    return baseValue - skillValBaselines[id];

                case 3:

                    return bridge.SkillLockVal(id);

                default:

                    SystemMessage("UO.SkillVal: variant must be 0, 1, 2 or 3.");

                    return 0;

            }

        }
```

<a id="helper-f5c47458d1e7c6ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryGetObject`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `name`, `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3834`.

`public bool TryGetObject(InjectionValue name, out int id)`

**Résultat:** `bool`.

**Résultat:** `true`; `TryGetObject(name.String, out id)`; `false`.

**Appels:** `TryGetObject`.

**Conditions:** `name.Kind == InjectionValueKind.Integer`; `name.Kind == InjectionValueKind.Decimal`; `name.Kind == InjectionValueKind.String`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name.String, out id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public bool TryGetObject(InjectionValue name, out int id)

        {

            if (name.Kind == InjectionValueKind.Integer)

            {

                id = name.Integer;

                return true;

            }

            if (name.Kind == InjectionValueKind.Decimal)

            {

                id = unchecked((int)name.Decimal);

                return true;

            }

            if (name.Kind == InjectionValueKind.String)

                return TryGetObject(name.String, out id);



            id = -1;

            return false;

        }
```

<a id="helper-f0d77fe7952b4f1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Undress`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5608`.

`public int Undress()`

**Résultat:** `int`.

**Résultat:** `Unequip(dressLayers, "Clothing removed.")`.

**Appels:** `Unequip`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](FR-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(dressLayers, "Clothing removed.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```

<a id="helper-fdd3c128357cc5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillCore`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `skillName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5758`.

`private bool UseSkillCore(string skillName)`

**Résultat:** `bool`.

**Résultat:** `false`; `true`.

**Appels:** `ConvertSkillName`, `SystemMessage`, `bridge.UseSkill`, `Timer`.

**Conditions:** `!skillId.HasValue`; `bridge.UseSkill(skillId.Value) == 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](FR-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(skillName)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Unknown action skill name")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`](FR-Runtime-Helpers-D#helper-de012349ac43ec5f): `bridge.UseSkill(skillId.Value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private bool UseSkillCore(string skillName)

        {

            var skillId = ConvertSkillName(skillName);

            if (!skillId.HasValue)

            {

                SystemMessage("Unknown action skill name");

                return false;

            }



            if (bridge.UseSkill(skillId.Value) == 0)

                return false;

            ticksSkill = Timer();

            return true;

        }
```

<a id="helper-f2568455b9f36ecf"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3972`.

`public int UseType(int type, string color)`

**Résultat:** `int`.

**Résultat:** `UseType(type, NumberConversions.ToInt(color))`.

**Appels:** `UseType`, `NumberConversions.ToInt`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](FR-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a id="helper-ffb51c852a49da33"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:866`.

`values`

**Résultat:** `values`.

**Résultat:** ``.

**Appels:**
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](FR-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a id="helper-f2cd726d2294c454"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Résultat:** `bridge.Followers`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](FR-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-f89966cadf85464b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1059`.

`serial`

**Résultat:** `serial`.

**Résultat:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Appels:** `bridge.Exists`, `IsDeadState`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](FR-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](FR-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-fb415a648c9de4cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1061`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.Hidden(serial)`.

**Appels:** `bridge.Hidden`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-fee04bd9e5187916"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**Résultat:** `bridge.MaxStamina`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](FR-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-f340681abf4115e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1068`.

**Résultat:** `bridge.IsMoving()`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](FR-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

<a id="helper-fa7cd2e63ae3843c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:487`.

`values`

**Résultat:** `values`.

**Résultat:** ``.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-fdd5f51c4afe19ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Résultat:** `value`.

**Résultat:** `getter(GetObject(value))`.

**Appels:** `getter`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-f64d4e0e7c936176"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-f87b1785b761fc95"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Résultat:** `value`.

**Résultat:** `getter(GetObject(value))`.

**Appels:** `getter`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-f7c6a60c5d22cc91"></a>
## `InjectionScript.Runtime.NumberConversions.TryStr2Int`

Analyse ou résout l’argument selon les règles indiquées dans le code.

**Paramètres:** `str`, `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:59`.

`public static bool TryStr2Int(string str, out int value)`

**Résultat:** `bool`.

**Résultat:** `false`; `true`; `int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out value)`.

**Appels:** `string.IsNullOrWhiteSpace`, `str.Trim`, `str.Substring(offset, 2).Equals`, `str.Substring`, `uint.TryParse`, `int.TryParse`.

**Conditions:** `string.IsNullOrWhiteSpace(str)`; `str.Length > offset + 2 && str.Substring(offset, 2).Equals("0x", StringComparison.OrdinalIgnoreCase)`; `!uint.TryParse(str.Substring(offset + 2), NumberStyles.AllowHexSpecifier,
                        CultureInfo.InvariantCulture, out uint hex) || (negative && hex > 0x80000000u)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static bool TryStr2Int(string str, out int value)
        {
            value = 0;
            if (string.IsNullOrWhiteSpace(str))
                return false;
            str = str.Trim();
            int offset = str[0] == '+' || str[0] == '-' ? 1 : 0;
            bool negative = str[0] == '-';
            if (str.Length > offset + 2 && str.Substring(offset, 2).Equals("0x", StringComparison.OrdinalIgnoreCase))
            {
                if (!uint.TryParse(str.Substring(offset + 2), NumberStyles.AllowHexSpecifier,
                        CultureInfo.InvariantCulture, out uint hex) || (negative && hex > 0x80000000u))
                    return false;
                value = negative ? unchecked(-(int)hex) : unchecked((int)hex);
                return true;
            }

            return int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out value);
        }
```

<a id="helper-f2dd10406166df99"></a>
## `InjectionScript.Runtime.PortablePathSearch.Find::Estimate`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:35`.

`int Estimate(int x, int y)`

**Résultat:** `int`.

**Résultat:** `diagonal ? Math.Max(dx, dy) : dx + dy`.

**Appels:** `Math.Max`, `Math.Abs`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
int Estimate(int x, int y)

            {

                int dx = Math.Max(0, Math.Abs(finishX - x) - accuracy);

                int dy = Math.Max(0, Math.Abs(finishY - y) - accuracy);

                return diagonal ? Math.Max(dx, dy) : dx + dy;

            }
```

<a id="helper-f8123cfa5aff988d"></a>
## `InjectionScript.Runtime.ScriptPathObstacles.Create`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `state`, `bridge`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/ScriptPathObstacles.cs:11`.

`public static Func<int, int, bool> Create(InjectionRuntimeState state, IApiBridge bridge)`

**Résultat:** `Func<int, int, bool>`.

**Résultat:** `null`.

**Appels:** `value.Split`, `int.TryParse`, `locations.Add`, `rules.Add`, `bridge.GetWorldItems`, `bridge.GetGraphics`, `bridge.GetColor`, `Math.Max`.

**Conditions:** `state == null || state.BadLocations.Count == 0 && state.BadObjects.Count == 0`; `parts.Length == 2 && int.TryParse(parts[0], out int x) && int.TryParse(parts[1], out int y)
                    && x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue`; `parts.Length == 3 && int.TryParse(parts[0], out int type) && int.TryParse(parts[1], out int hue)
                    && int.TryParse(parts[2], out int radius) && type >= -1 && type <= ushort.MaxValue
                    && hue >= -1 && hue <= ushort.MaxValue && radius >= 0 && radius <= byte.MaxValue`; `rules.Count != 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](FR-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(item)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static Func<int, int, bool> Create(InjectionRuntimeState state, IApiBridge bridge)
        {
            if (state == null || state.BadLocations.Count == 0 && state.BadObjects.Count == 0) return null;
            var locations = new HashSet<(int, int)>();
            var rules = new List<(int Type, int Hue, int Radius)>();
            var regions = new List<(int X, int Y, int Radius)>();
            foreach (string value in state.BadLocations)
            {
                string[] parts = value.Split(',');
                if (parts.Length == 2 && int.TryParse(parts[0], out int x) && int.TryParse(parts[1], out int y)
                    && x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue) locations.Add((x, y));
            }
            foreach (string value in state.BadObjects)
            {
                string[] parts = value.Split(',');
                if (parts.Length == 3 && int.TryParse(parts[0], out int type) && int.TryParse(parts[1], out int hue)
                    && int.TryParse(parts[2], out int radius) && type >= -1 && type <= ushort.MaxValue
                    && hue >= -1 && hue <= ushort.MaxValue && radius >= 0 && radius <= byte.MaxValue)
                    rules.Add((type & 0xFFFF, hue & 0xFFFF, radius));
            }
            if (rules.Count != 0)
            {
                foreach (int item in bridge.GetWorldItems())
                {
                    int type = bridge.GetGraphics(item), hue = bridge.GetColor(item), radius = -1;
                    foreach (var rule in rules)
                        if ((rule.Type == 0xFFFF || rule.Type == type) && (rule.Hue == 0xFFFF || rule.Hue == hue))
                            radius = Math.Max(radius, rule.Radius);
                    if (radius >= 0) regions.Add((bridge.GetX(item), bridge.GetY(item), radius));
                }
            }
            if (locations.Count == 0 && regions.Count == 0) return null;
            return (x, y) =>
            {
                if (locations.Contains((x, y))) return true;
                foreach (var region in regions)
                    if (Math.Abs((long)x - region.X) <= region.Radius && Math.Abs((long)y - region.Y) <= region.Radius) return true;
                return false;
            };
        }
```

<a id="helper-f48425449bdcdf0f"></a>
## `InjectionScript.Runtime.State.EquipSet.GetAtLayer`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `layer`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/EquipSet.cs:32`.

`public int GetAtLayer(int layer)`

**Résultat:** `int`.

**Résultat:** `equips.FirstOrDefault(x => x.Layer == layer)?.Id ?? 0`.

**Appels:** `equips.FirstOrDefault`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetAtLayer(int layer) => equips.FirstOrDefault(x => x.Layer == layer)?.Id ?? 0;
```

<a id="helper-f3810679ce130441"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Clear`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:58`.

`public void Clear()`

**Résultat:** `void`.

**Appels:** `lists.Clear`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Clear() { lock (sync) lists.Clear(); }
```
