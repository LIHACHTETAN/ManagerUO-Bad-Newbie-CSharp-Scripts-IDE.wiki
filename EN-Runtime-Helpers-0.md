[Українська](Runtime-Helpers-0) · [Русский](RU-Runtime-Helpers-0) · [English](EN-Runtime-Helpers-0) · [Deutsch](DE-Runtime-Helpers-0) · [Français](FR-Runtime-Helpers-0) · [Italiano](IT-Runtime-Helpers-0) · [Español](ES-Runtime-Helpers-0) · [繁體中文](ZH-TW-Runtime-Helpers-0) · [日本語](JA-Runtime-Helpers-0) · [한국어](KO-Runtime-Helpers-0)

# Helper functions 0

Internal implementation code; this is not a standalone script.

<a id="helper-0594a655f2413d4d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:164`.

`public int Armor`

**Result:** `int`.

**Calls:**

- `Invoke`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Armor => Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0);
```


<a id="helper-0c15188c1ae2b350"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`

Performs the displayed calls and state updates.

**Parameters:** `string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2008`.

`public void BookSetText(string text)`

**Result:** `void`.

**Conditions:**

- `book == null`
- `!book.YokoTrySetText(text)`

**Calls:**

- `Invoke`
- `GetOpenBook`
- `Error`
- `book.YokoTrySetText`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void BookSetText(string text) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetText: no open book."); return; }

            if (!book.YokoTrySetText(text))

                Error("UO.BookSetText: read-only book or text exceeds the book page/line limits.");

        });
```


<a id="helper-0b7b94537669ae8f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:388`.

`public void ConnectClient()`

**Result:** `void`.

**Conditions:**

- `_world.SessionControl is { } session`
- `NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting`
- `loginScene == null`
- `gameScene != null`

**Calls:**

- `Invoke`
- `session.RequestConnect`
- `Client.Game.GetScene<LoginScene>`
- `Client.Game.GetScene<GameScene>`
- `gameScene.RequestReconnectPreservingYoko`
- `Client.Game.SetScene`
- `string.IsNullOrEmpty`
- `LoginScene.ResolveReconnectPassword`
- `loginScene.Connect`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ConnectClient() => Invoke(() =>

        {

            if (_world.SessionControl is { } session)

            {

                session.RequestConnect();

                return;

            }

            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)

                return;



            LoginScene loginScene = Client.Game.GetScene<LoginScene>();



            if (loginScene == null)

            {

                GameScene gameScene = Client.Game.GetScene<GameScene>();

                if (gameScene != null)

                {

                    // This API normally runs from YokoScripts.Update inside

                    // GameScene.Update. Replacing the scene reentrantly would

                    // clear the world underneath the remainder of that frame.

                    gameScene.RequestReconnectPreservingYoko();

                    return;

                }



                loginScene = new LoginScene(_world);

                Client.Game.SetScene(loginScene);

            }



            string account = !string.IsNullOrEmpty(LoginScene.Account)

                ? LoginScene.Account

                : Settings.GlobalSettings.Username;

            string password = LoginScene.ResolveReconnectPassword(account);



            // UO.Connect means reconnect the current character, including the

            // remembered shard/character selection, even when global automatic

            // reconnect is disabled.

            loginScene.Reconnect = true;

            loginScene.Connect(

                account,

                password

            );

        });
```


<a id="helper-03791d9cd245078e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:188`.

`public string CurrentProfilePath`

**Result:** `string`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string CurrentProfilePath => ProfileManager.ProfilePath ?? string.Empty;
```


<a id="helper-000a66f823614c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

Performs the displayed calls and state updates.

**Parameters:** `string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2158`.

`public void DeleteJournal(string text)`

**Result:** `void`.

**Conditions:**

- `Matches(JournalManager.Entries[i].Text, patterns)`

**Calls:**

- `Invoke`
- `SplitPatterns`
- `Matches`
- `JournalManager.Entries.RemoveAt`
- `Math.Min`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(string text) => Invoke(() =>

        {

            string[] patterns = SplitPatterns(text);

            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)

            {

                if (Matches(JournalManager.Entries[i].Text, patterns))

                {

                    JournalManager.Entries.RemoveAt(i);

                }

            }

            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);

            _journalMatchCount = 0;

            _lastJournalMatch = null;

        });
```


<a id="helper-045e1b40d9b8d484"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`

Performs the displayed calls and state updates.

**Parameters:** `int type, int color, int containerId, int range, bool recursive`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2696`.

`public int FindType(int type, int color, int containerId, int range, bool recursive)`

**Result:** `int`.

**Conditions:**

- `!MatchesFindIdentity(item, type, color, ignoredTypes)

                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive)`
- `IsGroundFindContainer(containerId)`
- `!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)`

**Calls:**

- `Invoke`
- `ResetFindResults`
- `State.IgnoreTypeLists.FilterFor`
- `ResolveFindRange`
- `MatchesFindIdentity`
- `MatchesFindContainer`
- `RegisterFound`
- `IsGroundFindContainer`
- `MatchesFindMobile`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindType(int type, int color, int containerId, int range, bool recursive)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                int effectiveRange = ResolveFindRange(range);



                foreach (Item item in _world.Items.Values)

                {

                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)

                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))

                    {

                        continue;

                    }



                    RegisterFound(item);

                }



                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather

                // than World.Items. The UO API treats a mobile as a ground/world object,

                // so include it whenever FindType searches the ground.

                if (IsGroundFindContainer(containerId))

                {

                    foreach (Mobile mobile in _world.Mobiles.Values)

                    {

                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))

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


<a id="helper-0b4808ae21b970c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:183`.

`public string GameServerAddress`

**Result:** `string`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GameServerAddress => Settings.GlobalSettings.IP ?? string.Empty;
```


<a id="helper-069b2f817f2b56ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4067`.

`private JournalEntry GetJournalEntry(int index)`

**Result:** `JournalEntry`.

**Calls:**

- `Invoke`
- `GetJournalEntryUnsafe`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private JournalEntry GetJournalEntry(int index) => Invoke(() => GetJournalEntryUnsafe(index));
```


<a id="helper-0c71644120c75598"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntryUnsafe`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4068`.

`private static JournalEntry GetJournalEntryUnsafe(int index)`

**Result:** `JournalEntry`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static JournalEntry GetJournalEntryUnsafe(int index)

        {

            int actualIndex = JournalManager.Entries.Count - 1 - index;

            return actualIndex >= 0 && actualIndex < JournalManager.Entries.Count ? JournalManager.Entries[actualIndex] : null;

        }
```


<a id="helper-007451697e3063b0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`

Performs the displayed calls and state updates.

**Parameters:** `string caption, bool extended`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:692`.

`public string[] GetMenuItems(string caption, bool extended)`

**Result:** `string[]`.

**Calls:**

- `Invoke`
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`
- `value.YokoCaption.IndexOf`
- `Array.Empty<string>`
- `menu.GetYokoItemsEx`
- `menu.GetYokoItems`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>

        {

            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed

                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);

            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();

        });
```


<a id="helper-04a957769c196b55"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1992`.

`private ISessionBook GetOpenBook()`

**Result:** `ISessionBook`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private ISessionBook GetOpenBook() => _world.Books.Last;
```


<a id="helper-0d54b184a9e6f7a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:334`.

`public int GetQuantity(int id)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `_world.Items.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```


<a id="helper-08e7ede148fd8f33"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:236`.

`public int GetStrength(int id)`

**Result:** `int`.

**Calls:**

- `Invoke`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetStrength(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0);
```


<a id="helper-0a6d6b7119f461ab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`

Performs the displayed calls and state updates.

**Parameters:** `int tradeNumber`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:262`.

`public int GetTradeOpponent(int tradeNumber)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `FindNumberedTrade`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetTradeOpponent(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return (int)(gump?.LocalSerial ?? 0);

        });
```


<a id="helper-0bb775bdf7647217"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:230`.

`public int GetX(int id)`

**Result:** `int`.

**Calls:**

- `WithEntity`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => WithEntity(id, e => e.X);
```


<a id="helper-0ff8fdf48bbec27a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`

Performs the displayed calls and state updates.

**Parameters:** `string method, string url, string body`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1738`.

`public string[] HttpRequest(string method, string url, string body)`

**Result:** `string[]`.

**Conditions:**

- `request.Method == HttpMethod.Post`
- `!string.IsNullOrWhiteSpace(charset)`

**Calls:**

- `CancellationTokenSource.CreateLinkedTokenSource`
- `lifetime.CancelAfter`
- `string.Equals`
- `_httpClient.Send`
- `response.Content.ReadAsByteArrayAsync(lifetime.Token)

                    .GetAwaiter().GetResult`
- `response.Content.ReadAsByteArrayAsync(lifetime.Token)

                    .GetAwaiter`
- `response.Content.ReadAsByteArrayAsync`
- `string.IsNullOrWhiteSpace`
- `charset.Trim().Trim`
- `charset.Trim`
- `Encoding.GetEncoding`
- `encoding.GetString`
- `string.Join`
- `response.Headers.Concat(response.Content.Headers)

                    .Select`
- `response.Headers.Concat`
- `((int)response.StatusCode).ToString`
- `Convert.ToBase64String`
- `Error`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] HttpRequest(string method, string url, string body)

        {

            try

            {

                // ResponseHeadersRead ends HttpClient's own timeout at the headers.

                // Keep one deadline over both the request and the response body.

                using var lifetime = CancellationTokenSource.CreateLinkedTokenSource(_cancellationToken);

                lifetime.CancelAfter(_httpClient.Timeout);

                using var request = new HttpRequestMessage(

                    string.Equals(method, "POST", StringComparison.OrdinalIgnoreCase) ? HttpMethod.Post : HttpMethod.Get,

                    url);

                if (request.Method == HttpMethod.Post)

                    request.Content = new StringContent(body ?? string.Empty);

                using HttpResponseMessage response = _httpClient.Send(request,

                    HttpCompletionOption.ResponseHeadersRead, lifetime.Token);



                byte[] responseBytes = response.Content.ReadAsByteArrayAsync(lifetime.Token)

                    .GetAwaiter().GetResult();

                Encoding encoding = Encoding.UTF8;

                string charset = response.Content.Headers.ContentType?.CharSet;

                if (!string.IsNullOrWhiteSpace(charset))

                {

                    charset = charset.Trim().Trim('\"');

                    try { encoding = Encoding.GetEncoding(charset); }

                    catch (ArgumentException) { encoding = Encoding.UTF8; }

                }

                string responseBody = encoding.GetString(responseBytes);

                string headers = string.Join("\r\n", response.Headers.Concat(response.Content.Headers)

                    .Select(pair => pair.Key + ": " + string.Join(", ", pair.Value)));

                return new[]

                {

                    responseBody,

                    headers,

                    ((int)response.StatusCode).ToString(CultureInfo.InvariantCulture),

                    Convert.ToBase64String(responseBytes)

                };

            }

            catch (OperationCanceledException) when (_cancellationToken.IsCancellationRequested)

            {

                throw;

            }

            catch (Exception ex)

            {

                Error("UO.HTTP: " + ex.Message);

                return new[] { string.Empty, string.Empty, "0", string.Empty };

            }

        }
```


<a id="helper-0a24187e0c144474"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:157`.

`public int Intelligence`

**Result:** `int`.

**Calls:**

- `Invoke`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Intelligence => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0);
```


<a id="helper-0593190361cf805b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3055`.

`public int IsGumpCanBeClosed(int index)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```


<a id="helper-00a76c3e63d68c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:332`.

`public int IsNpc(int id)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `_world.Mobiles.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => Invoke(() =>

            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```


<a id="helper-087a9041e28ceb07"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

Performs the displayed calls and state updates.

**Parameters:** `Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4128`.

`private bool MatchesFindMobile(Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes)`

**Result:** `bool`.

**Calls:**

- `IsSelfMobile`
- `MatchesFindIdentity`
- `MatchesFindMobileRange`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobile(Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes)

        {

            return !IsSelfMobile(mobile)

                && MatchesFindIdentity(mobile, type, color, ignoredTypes)

                && MatchesFindMobileRange(mobile, range);

        }
```


<a id="helper-03f0f9154f071a35"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobileRange`

Performs the displayed calls and state updates.

**Parameters:** `Mobile mobile, int range`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4148`.

`private bool MatchesFindMobileRange(Mobile mobile, int range)`

**Result:** `bool`.

**Calls:**

- `Math.Abs`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobileRange(Mobile mobile, int range)

        {

            return mobile.Distance <= range

                && (_world.Player == null || Math.Abs(mobile.Z - _world.Player.Z) <= State.FindVertical);

        }
```


<a id="helper-076caedfd3dc2711"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:690`.

`public int MenuPresent()`

**Result:** `int`.

**Calls:**

- `WaitingMenu`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MenuPresent() => WaitingMenu();
```


<a id="helper-09f03662cd669bce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:589`.

`public int Poisoned(int id)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```


<a id="helper-0d14971c426ae35a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`

Performs the displayed calls and state updates.

**Parameters:** `int serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4168`.

`private void RegisterFoundSerial(int serial)`

**Result:** `void`.

**Conditions:**

- `_findItem == 0`

**Calls:**

- `_foundItems.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void RegisterFoundSerial(int serial)

        {

            _foundItems.Add(serial);

            if (_findItem == 0)

            {

                _findItem = serial;

            }

        }
```


<a id="helper-0b4cbedf06f0c46b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3992`.

`public void ResetProfile()`

**Result:** `void`.

**Conditions:**

- `!ProfileManager.ResetCurrentProfileToDefault()`

**Calls:**

- `Invoke`
- `ProfileManager.ResetCurrentProfileToDefault`
- `Error`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ResetProfile() => Invoke(() =>

        {

            if (!ProfileManager.ResetCurrentProfileToDefault())

                Error("UO.ResetProfile: no active profile to reset.");

        });
```


<a id="helper-0582d841b89f6032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:187`.

`public string RuntimeProductVersion`

**Result:** `string`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductVersion => YokoScriptEditorGump.PRODUCT_VERSION;
```


<a id="helper-02c417b4faec279a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`

Performs the displayed calls and state updates.

**Parameters:** `rules`, `buy`, `type`, `color`, `quantity`, `maxPrice`, `name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3595`.

`private static void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,

            int quantity, int maxPrice, string name)`

**Result:** `void`.

**Calls:** `rules.FirstOrDefault`, `rules.Remove`, `rules.Contains`, `rules.Add`, `string.IsNullOrWhiteSpace`, `name.Trim`, `Math.Min`, `Math.Max`.

**Conditions:** `rules == null || type < 0 || type > ushort.MaxValue`; `quantity <= 0`; `existing != null`; `!rules.Contains(existing)`.

**Calls:**
- [`ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`](EN-Runtime-Helpers-2#classicuoconfigurationbacknewbierulelistsbelongsto): `BackNewbieRuleLists.BelongsTo(rule, BackNewbieRuleLists.DefaultId)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](EN-Runtime-Helpers-9#classicuoconfigurationprofilemanagersavecurrentprofile): `ProfileManager.SaveCurrentProfile()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,

            int quantity, int maxPrice, string name)

        {

            if (rules == null || type < 0 || type > ushort.MaxValue)

                return;

            bool anyHue = color < 0 || color == ushort.MaxValue;

            BackNewbieItemRule existing = rules.FirstOrDefault(rule => BackNewbieRuleLists.BelongsTo(rule, BackNewbieRuleLists.DefaultId)

                && rule.Graphic == (ushort)type

                && rule.AnyHue == anyHue && (anyHue || rule.Hue == (ushort)color));

            if (quantity <= 0)

            {

                if (existing != null) rules.Remove(existing);

            }

            else

            {

                existing ??= new BackNewbieItemRule();

                if (!rules.Contains(existing)) rules.Add(existing);

                existing.Name = string.IsNullOrWhiteSpace(name) ? $"Graphic 0x{type:X4}" : name.Trim();

                existing.Graphic = (ushort)type;

                existing.Hue = anyHue ? (ushort)0 : (ushort)color;

                existing.AnyHue = anyHue;

                existing.Amount = (ushort)Math.Min(ushort.MaxValue, quantity);

                existing.MaxPrice = (uint)Math.Max(0, maxPrice);

                existing.MatchName = name?.Trim() ?? string.Empty;

                existing.Enabled = true;

            }

            Profile profile = ProfileManager.CurrentProfile;

            if (profile != null)

            {

                if (buy) profile.BackNewbieAutoBuyEnabled = rules.Count > 0;

                else profile.BackNewbieAutoSellEnabled = rules.Count > 0;

                UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(

                    buy ? BackNewbieAutomationType.AutoBuy : BackNewbieAutomationType.AutoSell, rules.Count > 0);

                ProfileManager.SaveCurrentProfile();

            }

        }
```

<a id="helper-0ef80484f0dfc9e0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`

Performs the displayed calls and state updates.

**Parameters:** `int stat, int state`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2343`.

`public void SetStatLockState(int stat, int state)`

**Result:** `void`.

**Conditions:**

- `_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2`
- `stat == 0`
- `stat == 1`

**Calls:**

- `Invoke`
- `GameActions.ChangeStatLock`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetStatLockState(int stat, int state) => Invoke(() =>

        {

            if (_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2) return;

            Lock value = (Lock)state;

            GameActions.ChangeStatLock((byte)stat, value);

            if (stat == 0) _world.Player.StrLock = value;

            else if (stat == 1) _world.Player.DexLock = value;

            else _world.Player.IntLock = value;

        });
```


<a id="helper-0dc4740f8b32d2ac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepQueued`

Performs the displayed calls and state updates.

**Parameters:** `int direction, bool running`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3471`.

`public int StepQueued(int direction, bool running)`

**Result:** `int`.

**Calls:**

- `QueueStep`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int StepQueued(int direction, bool running)

        {

            int result = QueueStep(direction, running, false).Result;

            return result == STEP_QUEUE_OVERFLOW ? STEP_QUEUE_GENERAL_ERROR : result;

        }
```


<a id="helper-0f2495420db3eec3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:325`.

`public void StopScript(int index)`

**Result:** `void`.

**Calls:**

- `_manager.StopScript`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void StopScript(int index) => _manager.StopScript(index);
```


<a id="helper-097b3d17d421b097"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:641`.

`public int TradeCount()`

**Result:** `int`.

**Calls:**

- `Invoke`
- `_world.Trades.Snapshot`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => Invoke(() => _world.Trades.Snapshot().Length);
```


<a id="helper-0272bb374f8ce9dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`

Performs the displayed calls and state updates.

**Parameters:** `int type, int x, int y, int z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:853`.

`public void WaitTargetTile(int type, int x, int y, int z)`

**Result:** `void`.

**Calls:**

- `_manager.QueueTargetTile`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```


<a id="helper-082bc053fa3c8409"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2290`.

`public int WarMode()`

**Result:** `int`.

**Calls:**

- `Invoke`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```


<a id="helper-0e0bf4a306794619"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4322`.

`private static void WarpMouse(int x, int y)`

**Result:** `void`.

**Calls:**

- `RequireGameInput`
- `SDL3.SDL.SDL_WarpMouseInWindow`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void WarpMouse(int x, int y)

        {

            GameController game = RequireGameInput();

            Mouse.Position = new Point(x, y);

            SDL3.SDL.SDL_WarpMouseInWindow(game.Window.Handle, x, y);

        }
```


<a id="helper-06e8b3836a504850"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`

Performs the displayed calls and state updates.

**Parameters:** `int id, Func<Entity, int> selector`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4351`.

`private int WithEntity(int id, Func<Entity, int> selector)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `_world.Get`
- `selector`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int WithEntity(int id, Func<Entity, int> selector) => Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0);
```


<a id="helper-0ce17ebbc2147ae8"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`

Performs the displayed calls and state updates.

**Parameters:** `string caption, string item, bool persistent`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:949`.

`internal void AddMenuHook(string caption, string item, bool persistent)`

**Result:** `void`.

**Calls:**

- `_menuHooks.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void AddMenuHook(string caption, string item, bool persistent)

        {

            lock (_menuHooksLock)

            {

                _menuHooks.Add(new YokoMenuHook

                {

                    Caption = caption ?? string.Empty,

                    Item = item ?? string.Empty,

                    Persistent = persistent

                });

            }

        }
```


<a id="helper-0b04464a550f85ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiNameExists`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5299`.

`public int ApiNameExists(string name)`

**Result:** `int`.

**Calls:**

- `NormalizeApiName`
- `metadata.NativeSubrutines.Any`
- `definition.Name.Equals`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```


<a id="helper-03658929093ca8af"></a>
## `InjectionScript.Runtime.InjectionApiUO.CastCore`

Performs the displayed calls and state updates.

**Parameters:** `string spellName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5961`.

`private bool CastCore(string spellName)`

**Result:** `bool`.

**Conditions:**

- `!spellId.HasValue`
- `bridge.Cast(spellId.Value) == 0`

**Calls:**

- `ConvertSpellName`
- `SystemMessage`
- `bridge.Cast`
- `Timer`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private bool CastCore(string spellName)

        {

            var spellId = ConvertSpellName(spellName);

            if (!spellId.HasValue)

            {

                SystemMessage("Unknown spell name");

                return false;

            }

            if (bridge.Cast(spellId.Value) == 0)

                return false;

            ticksSpell = Timer();



            return true;

        }
```


<a id="helper-05e4c63b67c51d20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClearClassMask`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:87`.

`private int ClearClassMask(string name)`

**Result:** `int`.

**Conditions:**

- `name != null`

**Calls:**

- `classRules.Remove`
- `classRules.Clear`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ClearClassMask(string name)
        {
            lock (classRulesSync)
            {
                if (name != null) return classRules.Remove(name) ? 1 : 0;
                int count = classRules.Count;
                classRules.Clear();
                return count;
            }
        }
```


<a id="helper-0b7f8cba9a736891"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue[] values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4885`.

`private InjectionValue CompactFindTypeExtended(InjectionValue[] values)`

**Result:** `InjectionValue`.

**Conditions:**

- `values == null || values.Length < 7 || values.Length > 14`
- `mobileOnly && itemOnly`
- `!itemOnly && container <= 1`
- `!mobileOnly && notorieties.Count == 0`

**Calls:**

- `ResolveType`
- `NumberConversions.ToInt`
- `ConvertContainer`
- `ResolveCompactDistance`
- `ToBoolean`
- `ResolveCompactMaxZ`
- `ParseIntMask`
- `bridge.GetIgnoreList`
- `state.IgnoreTypeLists.FilterFor`
- `bridge.GetZ`
- `candidates.AddRange`
- `FilterMobiles`
- `bridge.GetContent`
- `bridge.GetWorldItems`
- `items

                    .Where(id => includeIgnored || (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                    .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                    .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                    .Where(id => distance < 0 || bridge.GetDistance(container > 1 ? container : id) <= distance)

                    .Where(id => maxZ < 0 || Math.Abs(bridge.GetZ(container > 1 ? container : id) - selfZ) <= maxZ)

                    .Where(id => !visibleOnly || bridge.IsVisible(id) != 0)

                    .Where`
- `items

                    .Where(id => includeIgnored || (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                    .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                    .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                    .Where(id => distance < 0 || bridge.GetDistance(container > 1 ? container : id) <= distance)

                    .Where(id => maxZ < 0 || Math.Abs(bridge.GetZ(container > 1 ? container : id) - selfZ) <= maxZ)

                    .Where`
- `items

                    .Where(id => includeIgnored || (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                    .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                    .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                    .Where(id => distance < 0 || bridge.GetDistance(container > 1 ? container : id) <= distance)

                    .Where`
- `items

                    .Where(id => includeIgnored || (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                    .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                    .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                    .Where`
- `items

                    .Where(id => includeIgnored || (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                    .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                    .Where`
- `items

                    .Where(id => includeIgnored || (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                    .Where`
- `items

                    .Where`
- `ignored.Contains`
- `MatchesIgnoredType`
- `bridge.GetGraphics`
- `bridge.GetColor`
- `bridge.GetDistance`
- `Math.Abs`
- `bridge.IsVisible`
- `MatchesTextMask`
- `bridge.GetName`
- `candidates.Distinct`
- `result.OrderBy(id => bridge.GetDistance(container > 1 ? container : id)).ThenBy`
- `result.OrderBy`
- `result.FirstOrDefault`
- `NumberConversions.ToHex`

The source file contains the complete code; exact excerpts follow.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactFindTypeExtended(InjectionValue[] values)
        {
            if (values == null || values.Length < 7 || values.Length > 14)
                throw new NativeSubrutineException("UO.FindType extended route expects 7..14 arguments.");

            int type = ResolveType(values[0]);
            int color = NumberConversions.ToInt(values[1]);
            int container = ConvertContainer(values[2]);
// …
            if (mobileOnly && itemOnly)
                return new InjectionValue(string.Empty);
// …
            if (!itemOnly && container <= 1)
// …
            if (!mobileOnly && notorieties.Count == 0)
// …
            }

            IEnumerable<int> result = candidates.Distinct();
            if (nearest)
                result = result.OrderBy(id => bridge.GetDistance(container > 1 ? container : id)).ThenBy(id => id);
            int serial = result.FirstOrDefault();
            return serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial));
        }
```


<a id="helper-0d76122aea36d629"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactInJournal`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue[] values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5475`.

`private int CompactInJournal(InjectionValue[] values)`

**Result:** `int`.

**Conditions:**

- `values == null || values.Length < 3 || values.Length > 7`

**Calls:**

- `values[0].ToString`
- `NumberConversions.ToInt`
- `CurrentJournalTime`
- `JournalTimestampToAge`
- `ToBoolean`
- `bridge.InJournalFiltered`
- `SelectJournalSearchResult`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int CompactInJournal(InjectionValue[] values)

        {

            if (values == null || values.Length < 3 || values.Length > 7)

                throw new NativeSubrutineException("UO.InJournal compact form expects pattern, serial, color[, startTime[, endTime[, newestOnly[, caseSensitive]]]].");



            string pattern = values[0].ToString() ?? string.Empty;

            int serial = NumberConversions.ToInt(values[1]);

            int color = NumberConversions.ToInt(values[2]);

            int now = CurrentJournalTime();

            int startTime = values.Length > 3 ? NumberConversions.ToInt(values[3]) : 0;

            int endTime = values.Length > 4 ? NumberConversions.ToInt(values[4]) : 0;

            bool hasTimeRange = startTime > 0 || endTime > 0;

            int startAge = hasTimeRange ? JournalTimestampToAge(startTime, now) : 0;

            int endAge = endTime > 0 ? JournalTimestampToAge(endTime, now) : 0;

            bool newestOnly = values.Length > 5 && ToBoolean(values[5]);

            bool caseSensitive = values.Length > 6 && ToBoolean(values[6]);



            int result = bridge.InJournalFiltered(pattern, serial, color, startAge, endAge, newestOnly, caseSensitive);

            SelectJournalSearchResult(result, pattern, !caseSensitive);

            return result;

        }
```


<a id="helper-073c12548d615b55"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dead`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3876`.

`public int Dead()`

**Result:** `int`.

**Calls:**

- `bridge.Dead`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```


<a id="helper-0022a330bcac4c5c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5361`.

`public int Drag(InjectionValue id)`

**Result:** `int`.

**Calls:**

- `Drag`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```


<a id="helper-09b9a361f969b594"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1221`.

`int StealthContainer(int index)`

**Result:** `int`.

**Result:** `ConvertClientSearchContainer(arguments[index])`.

**Calls:** `ConvertClientSearchContainer`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoconvertclientsearchcontainer): `ConvertClientSearchContainer(arguments[index])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
int StealthContainer(int index)

            {

                return ConvertClientSearchContainer(arguments[index]);

            }
```

<a id="helper-09563d39850bb9de"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2031`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddchatuserignore): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-00bbd67be8deef42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2029`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeaddjournalignore): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-062ccd5908b91ff8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2027`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuodeletejournal): `DeleteJournal()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<a id="helper-03a6165886209873"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1645`.

**Result:** `new InjectionValue(bridge.ClientTargetResponsePresent())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeclienttargetresponsepresent): `bridge.ClientTargetResponsePresent()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<a id="helper-0fe7128190519bb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1551`.

**Result:** `new InjectionValue(bridge.ConfirmTrade(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeconfirmtrade): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<a id="helper-06397325882cc544"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1300`.

**Result:** `new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate())`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoupdateconnectionstate): `UpdateConnectionState()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<a id="helper-065d99dba11b5a67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1446`.

**Result:** `new InjectionValue(flag)).ToArray())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeconverttileflags): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<a id="helper-01a1be0f4a8d445a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1998`.

**Result:** `new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a id="helper-053f9cb9ebb8f14b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1378`.

**Result:** `new InjectionValue(bridge.FindItem)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgefinditem): `bridge.FindItem`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "finditem": return new InjectionValue(bridge.FindItem);
```

<a id="helper-05c7e88d15fedf6b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1510`.

**Result:** `new InjectionValue(bridge.GetAltName(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetaltname): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<a id="helper-02a5ab52bd6b37e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2015`.

**Result:** `StringArray(bridge.GetBuffBarInfo())`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetbuffbarinfo): `bridge.GetBuffBarInfo()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<a id="helper-06d02ec5b669d141"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1852`.

`new []`

**Result:** `[]`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<a id="helper-036932991082b973"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1461`.

**Result:** `new InjectionValue(0)`; `new InjectionValue(step.Length > 1 ? step[1] : Arg(5))`.

**Conditions:** `bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getnextstepz":

                {

                    if (bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber)

                        return new InjectionValue(0);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4));

                    return new InjectionValue(step.Length > 1 ? step[1] : Arg(5));

                }
```

<a id="helper-084436625bc54921"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1843`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuobuildportablepath): `BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<a id="helper-033adff8e390a04d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1368`.

**Result:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetstrength): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgestrength): `bridge.Strength`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<a id="helper-054b00a5265161b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1377`.

**Result:** `ReadGoldValue()`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoreadgoldvalue): `ReadGoldValue()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<a id="helper-0852acc1d32907ac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1602`.

**Result:** `new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeisgumpcanbeclosed): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<a id="helper-002b01986a2e192e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1512`.

**Result:** `new InjectionValue(bridge.IsMovable(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeismovable): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<a id="helper-0ccdc1949a57d12c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1514`.

**Result:** `new InjectionValue(bridge.IsTrade())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeistrade): `bridge.IsTrade()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<a id="helper-02bd12984c988caf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1531`.

**Result:** `new InjectionValue(bridge.GetLastContainer())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetlastcontainer): `bridge.GetLastContainer()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<a id="helper-0255997a1657c575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2045`.

**Result:** `new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<a id="helper-0f0f8a149464c280"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1589`.

**Result:** `new InjectionValue(bridge.MenuHookPresent())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgemenuhookpresent): `bridge.MenuHookPresent()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<a id="helper-02edaf3c1614fe51"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1535`.

**Result:** `new InjectionValue(ReadPredictedCoordinate(2))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<a id="helper-06692ce79f3865ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1553`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgerenamemobile): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-08fc82ffa4885afa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1641`.

**Result:** `new InjectionValue(IsTargeting())`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoistargeting): `IsTargeting()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<a id="helper-019826e0e763b75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1331`.

**Result:** `new InjectionValue(state.MoveExitOnDisconnect)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a id="helper-02921e12b30a84e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1333`.

**Result:** `new InjectionValue(state.MoveOpenDoor)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a id="helper-0e870fcf2f8238aa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1336`.

**Result:** `new InjectionValue(state.MoveTurnCost)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a id="helper-0a3dd67c724297a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2898`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetautobuyrule): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(4)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a id="helper-0b81f3e8d845601e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2872`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuomoveoff): `MoveOff()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<a id="helper-05c2dd646293f10e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2923`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetcolor): `bridge.GetColor(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "infocolor": SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}"); break;
```

<a id="helper-06f9a7d81282d353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2978`.

**Conditions:** `createdSerial == 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(2, 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(3, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(4, bridge.GetX(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(5, bridge.GetY(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgecreatefakeitem): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a id="helper-0bcf51482e4989b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3023`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuounequip): `Unequip("Hat")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<a id="helper-0e597eef8a2f6657"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3026`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a id="helper-00ae4218cfb47a48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3075`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeruntimeproductname): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeruntimeproductversion): `bridge.RuntimeProductVersion`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<a id="helper-072b21f0062ab0b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.FilterMobiles`

Performs the displayed calls and state updates.

**Parameters:** `distance`, `notoriety`, `body`, `maxZ`, `color`, `includeSelf`, `includeIgnored`, `aliveOnly`, `visibleOnly`, `nameMask`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4983`.

`private IEnumerable<int> FilterMobiles(int distance, InjectionValue notoriety, InjectionValue body,

            int maxZ, int color, bool includeSelf, bool includeIgnored = false, bool aliveOnly = false,

            bool visibleOnly = false, InjectionValue nameMask = default(InjectionValue))`

**Result:** `IEnumerable<int>`.

**Calls:** `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `ParseIntMask`, `ParseTypeMask`, `bridge.GetZ`, `bridge.GetFindDistance`, `Math.Max`, `bridge.GetFindVertical`.

**Conditions:** `(!includeSelf && id == self) || ignored.Contains(id) || MatchesIgnoredType(id, ignoredTypes)`; `effectiveDistance >= 0 && bridge.GetDistance(id) > effectiveDistance`; `effectiveMaxZ >= 0 && Math.Abs(bridge.GetZ(id) - selfZ) > effectiveMaxZ`; `notorieties.Count > 0 && !notorieties.Contains(bridge.GetNotoriety(id))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetignorelist): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](EN-Runtime-Helpers-D#injectionscriptruntimestatenamedignorelistsfilterfor): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoparseintmask): `ParseIntMask(notoriety)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoparsetypemask): `ParseTypeMask(body)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetfinddistance): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmobiles): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuomatchesignoredtype): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetdistance): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetgraphics): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetcolor): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisdead): `bridge.IsDead(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisvisible): `bridge.IsVisible(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuomatchestextmask): `MatchesTextMask(bridge.GetName(id), nameMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private IEnumerable<int> FilterMobiles(int distance, InjectionValue notoriety, InjectionValue body,

            int maxZ, int color, bool includeSelf, bool includeIgnored = false, bool aliveOnly = false,

            bool visibleOnly = false, InjectionValue nameMask = default(InjectionValue))

        {

            HashSet<int> ignored = includeIgnored ? new HashSet<int>() : new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = includeIgnored ? IgnoreTypeFilter.Empty : state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            HashSet<int> notorieties = ParseIntMask(notoriety);

            HashSet<int> bodies = ParseTypeMask(body);

            int self = bridge.Self;

            int selfZ = bridge.GetZ(self);

            int effectiveDistance = distance < 0 ? bridge.GetFindDistance() : Math.Max(0, distance);

            int effectiveMaxZ = maxZ < 0 ? bridge.GetFindVertical() : Math.Max(0, maxZ);



            foreach (int id in bridge.GetMobiles())

            {

                if ((!includeSelf && id == self) || ignored.Contains(id) || MatchesIgnoredType(id, ignoredTypes))

                    continue;

                if (effectiveDistance >= 0 && bridge.GetDistance(id) > effectiveDistance)

                    continue;

                if (effectiveMaxZ >= 0 && Math.Abs(bridge.GetZ(id) - selfZ) > effectiveMaxZ)

                    continue;

                if (notorieties.Count > 0 && !notorieties.Contains(bridge.GetNotoriety(id)))

                    continue;

                if (bodies.Count > 0 && !bodies.Contains(bridge.GetGraphics(id)))

                    continue;

                if (color >= 0 && color != 0xFFFF && bridge.GetColor(id) != color)

                    continue;

                if (aliveOnly && bridge.IsDead(id) != 0)

                    continue;

                if (visibleOnly && bridge.IsVisible(id) == 0)

                    continue;

                if (!MatchesTextMask(bridge.GetName(id), nameMask))

                    continue;

                yield return id;

            }

        }
```

<a id="helper-0bcf4904598b7439"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4702`.

`public string FindType(InjectionValue type)`

**Result:** `string`.

**Calls:**

- `FindType`
- `ResolveType`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```


<a id="helper-0185522eca3ac0ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListClear`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3412`.

`public void GListClear()`

**Result:** `void`.

**Calls:**

- `globalList.Clear`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```


<a id="helper-07e0ea2a2ee1cbee"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListGet`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue nameValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3406`.

`public InjectionValue GListGet(InjectionValue nameValue)`

**Result:** `InjectionValue`.

**Calls:**

- `nameValue.ToString`
- `globalList.FindIndex`
- `pair.Key.Equals`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```


<a id="helper-0e5061fdd3cabbf7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetAbilityID`

Performs the displayed calls and state updates.

**Parameters:** `string abilityName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6011`.

`public int GetAbilityID(string abilityName)`

**Result:** `int`.

**Calls:**

- `bridge.ResolveAbility`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```


<a id="helper-04f42cc1669b6a15"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDirection`

Performs the displayed calls and state updates.

**Parameters:** `int currentX, int currentY, int targetX, int targetY`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3588`.

`private int GetDirection(int currentX, int currentY, int targetX, int targetY)`

**Result:** `int`.

**Conditions:**

- `targetX < currentX && targetY == currentY`
- `targetX > currentX && targetY == currentY`
- `targetX == currentX && targetY > currentY`
- `targetX == currentX && targetY < currentY`

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int GetDirection(int currentX, int currentY, int targetX, int targetY)

        {

            if (targetX < currentX && targetY == currentY)

                return 6;

            else if (targetX > currentX && targetY == currentY)

                return 2;

            else if (targetX == currentX && targetY > currentY)

                return 4;

            else if (targetX == currentX && targetY < currentY)

                return 0;

            else if (targetX < currentX && targetY > currentY)

                return 5;

            else if (targetX > currentX && targetY < currentY)

                return 1;

            else if (targetX < currentX && targetY < currentY)

                return 7;

            else if (targetX > currentX && targetY > currentY)

                return 3;



            // The only remaining case is an already reached destination. Returning

            // north is harmless and keeps legacy callers from receiving a misleading

            // unsupported-route failure for valid coordinates.

            return 0;

        }
```


<a id="helper-04a2b27154ce40ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3691`.

`public int GetDistance(int x, int y)`

**Result:** `int`.

**Calls:**

- `GetDistance`
- `bridge.GetX`
- `bridge.GetY`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```


<a id="helper-06acf6150c9a526d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalText`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5524`.

`public string GetJournalText(int index)`

**Result:** `string`.

**Calls:**

- `SelectJournalEntry`
- `ReadJournalSnapshot`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```


<a id="helper-0218717cf47a5805"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3854`.

`public int GetQuantity(string id)`

**Result:** `int`.

**Calls:**

- `GetQuantity`
- `GetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```


<a id="helper-07f22fdbc32123e6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetSerial`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3859`.

`public string GetSerial()`

**Result:** `string`.

**Calls:**

- `NumberConversions.ToHex`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```


<a id="helper-0c0c22656f1f763f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6293`.

`public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)`

**Result:** `InjectionValue`.

**Calls:**

- `ToArray`
- `bridge.GetStaticTiles`
- `NumberConversions.ToInt`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-0ffacfc2b4f045e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`

Performs the displayed calls and state updates.

**Parameters:** `string[] lines`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2574`.

`private InjectionValue GumpLinesResult(string[] lines)`

**Result:** `InjectionValue`.

**Conditions:**

- `lines == null`
- `state.SilentMode == 0 && lines.Length > 0`

**Calls:**

- `Array.Empty<string>`
- `bridge.TextPrint`
- `bridge.TextOpen`
- `StringArray`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private InjectionValue GumpLinesResult(string[] lines)

        {

            if (lines == null)

                lines = Array.Empty<string>();



            if (state.SilentMode == 0 && lines.Length > 0)

            {

                foreach (string line in lines)

                    bridge.TextPrint(line ?? string.Empty);

                bridge.TextOpen();

            }



            return StringArray(lines);

        }
```


<a id="helper-09adaceb2be61ed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournal`

Performs the displayed calls and state updates.

**Parameters:** `string pattern`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5461`.

`public int InJournal(string pattern)`

**Result:** `int`.

**Calls:**

- `InJournalCore`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```


<a id="helper-0c02891ca0c0f4fa"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int startTime`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5496`.

`public int InJournalBetweenTimes(string pattern, int startTime)`

**Result:** `int`.

**Calls:**

- `InJournalBetweenTimesCore`
- `CurrentJournalTime`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```


<a id="helper-0c35a47d75a68f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimer`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5531`.

`public int JournalTimer(int index)`

**Result:** `int`.

**Calls:**

- `JournalEntryTime`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```


<a id="helper-0153fb60b97570b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Msg`

Performs the displayed calls and state updates.

**Parameters:** `string message`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public void Msg(string message)`

**Result:** `void`.

**Calls:**

- `bridge.ServerPrint`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```


<a id="helper-0c56c2e0e2c64b21"></a>
## `InjectionScript.Runtime.InjectionApiUO.PlayWav`

Performs the displayed calls and state updates.

**Parameters:** `string file`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5408`.

`public int PlayWav(string file)`

**Result:** `int`.

**Calls:**

- `bridge.PlayWav`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```


<a id="helper-0feaad28418eed56"></a>
## `InjectionScript.Runtime.InjectionApiUO.Poisoned`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3888`.

`public int Poisoned(InjectionValue id)`

**Result:** `int`.

**Calls:**

- `bridge.Poisoned`
- `GetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```


<a id="helper-02c64c37bac8c5c8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`

Performs the displayed calls and state updates.

**Parameters:** `int component`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1148`.

`private int ReadPredictedCoordinate(int component)`

**Result:** `int`.

**Conditions:**

- `bridge is IPredictedMovementBridge predicted`

**Calls:**

- `bridge.GetX`
- `bridge.GetY`
- `bridge.GetZ`
- `bridge.GetDir`
- `nameof`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ReadPredictedCoordinate(int component)

        {

            if (bridge is IPredictedMovementBridge predicted)

            {

                switch (component)

                {

                    case 0: return predicted.PredictedX;

                    case 1: return predicted.PredictedY;

                    case 2: return predicted.PredictedZ;

                    case 3: return predicted.PredictedDirection;

                }

            }

            else

            {

                // Compatibility with external bridges predating queued reads.

                int self = bridge.Self;

                switch (component)

                {

                    case 0: return bridge.GetX(self);

                    case 1: return bridge.GetY(self);

                    case 2: return bridge.GetZ(self);

                    case 3: return bridge.GetDir(self);

                }

            }

            throw new ArgumentOutOfRangeException(nameof(component));

        }
```


<a id="helper-00f440995d134e92"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectGump`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3357`.

`public void SelectGump(InjectionValue id)`

**Result:** `void`.

**Calls:**

- `bridge.SelectGump`
- `NumberConversions.ToInt`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```


<a id="helper-0a794b39fdce483e"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3351`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)`

**Result:** `int`.

**Calls:**

- `bridge.SendGumpSelect`
- `NumberConversions.ToInt`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```


<a id="helper-0001c359ff180853"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetShowZ`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue stateValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6455`.

`public void SetShowZ(InjectionValue stateValue)`

**Result:** `void`.

**Calls:**

- `NumberConversions.ToInt`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```


<a id="helper-0b33b8a261f4e332"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

Performs the displayed calls and state updates.

**Parameters:** `targetKey`, `target`, `targetType`, `type`, `x`, `y`, `z`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4277`.

`public void Target(

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )`

**Result:** `void`.

**Calls:** `NumberConversions.ToInt`, `selector.Equals`, `TryGetObject`, `bridge.Target`, `ResolveType`.

**Conditions:** `targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase)`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgetarget): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(targetKey)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(z)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<a id="helper-0673761e99013dfe"></a>
## `InjectionScript.Runtime.InjectionApiUO.TerminateAll`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6031`.

`public void TerminateAll()`

**Result:** `void`.

**Calls:**

- `bridge.Terminate`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```


<a id="helper-009cc8c5e186a5b0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClear`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5437`.

`public void TextClear()`

**Result:** `void`.

**Calls:**

- `bridge.TextClear`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```


<a id="helper-0f7ee75cbf4705e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSpell`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3489`.

`public int TicksSpell()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksSpell() => ticksSpell;
```


<a id="helper-08d0c1fed024f5dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2505`.

`private void UpdateConnectionState()`

**Result:** `void`.

**Conditions:**

- `bridge is IApiConnectionTimesBridge connectionTimes`
- `state.LastConnectionState == online`
- `online != 0`

**Calls:**

- `connectionTimes.GetConnectionTimes`
- `bridge.IsOnline`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void UpdateConnectionState()

        {

            if (bridge is IApiConnectionTimesBridge connectionTimes)

            {

                // Never infer a session event from a script's first observation.

                // A pause can span both disconnect and login without an offline query.

                ApiConnectionTimes times = connectionTimes.GetConnectionTimes();

                state.ConnectedTime = times.Connected;

                state.DisconnectedTime = times.Disconnected;

                return;

            }



            // Compatibility for external hosts without session-owned timestamps.

            int online = bridge.IsOnline() != 0 ? 1 : 0;

            if (state.LastConnectionState == online)

                return;

            state.LastConnectionState = online;

            if (online != 0) state.ConnectedTime = timeSource.Now;

            else state.DisconnectedTime = timeSource.Now;

        }
```


<a id="helper-0d345d055a27ec35"></a>
## `InjectionScript.Runtime.InjectionApiUO.UpdateObject`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4052`.

`public void UpdateObject(InjectionValue id)`

**Result:** `void`.

**Calls:**

- `bridge.UpdateObject`
- `GetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```


<a id="helper-07761552562c6d2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4288`.

`public void WaitTargetObject(int id)`

**Result:** `void`.

**Calls:**

- `bridge.WaitTargetObject`
- `Timer`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id)

        {

            bridge.WaitTargetObject(id);

            ticksTarget = Timer();

        }
```


<a id="helper-0ea55e88db2a87cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4330`.

`public void WaitTargetType(InjectionValue type)`

**Result:** `void`.

**Calls:**

- `WaitTargetType`
- `ResolveType`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```


<a id="helper-0b888612bd2babbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`

Performs the displayed calls and state updates.

**Parameters:** `int milliseconds`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6200`.

`private void WaitWithEvents(int milliseconds)`

**Result:** `void`.

**Conditions:**

- `remaining == 0`

**Calls:**

- `Math.Max`
- `injectionApi.Wait`
- `DispatchLegacyEvents`
- `Math.Min`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void WaitWithEvents(int milliseconds)

        {

            int remaining = Math.Max(0, milliseconds);

            if (remaining == 0)

            {

                injectionApi.Wait(0);

                DispatchLegacyEvents();

                return;

            }



            while (remaining > 0)

            {

                int slice = Math.Min(remaining, 25);

                injectionApi.Wait(slice);

                remaining -= slice;

                DispatchLegacyEvents();

            }

        }
```


<a id="helper-01fb22d147b142b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindList]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:304`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactFindList(values))`.

**Calls:** `CompactFindList`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindlist): `CompactFindList(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a id="helper-0105e30390d979e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**Result:** `bridge.FollowersMax`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgefollowersmax): `bridge.FollowersMax`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-09d7118f6bce9dfb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**Result:** `bridge.EnergyResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeenergyresistance): `bridge.EnergyResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-0d404dcbaea10516"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1027`.

**Result:** `bridge.MaxMana`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgemaxmana): `bridge.MaxMana`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

<a id="helper-022aa6993b293706"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1050`.

**Result:** `bridge.Race`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgerace): `bridge.Race`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

<a id="helper-0410b28080c2b41c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Result:** `bridge.Strength`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgestrength): `bridge.Strength`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-0655e39bb02ac95f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**Result:** `bridge.MaxStamina`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgemaxstamina): `bridge.MaxStamina`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-045fc96bd5074114"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-00d4e9f87cda2172"></a>
## `InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`

Performs the displayed calls and state updates.

**Parameters:** `string command`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:340`.

`private static bool IsRemainderTextCommand(string command)`

**Result:** `bool`.

**Calls:**

- `command.Equals`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static bool IsRemainderTextCommand(string command) =>

            command.Equals("Msg", StringComparison.OrdinalIgnoreCase)

            || command.Equals("Say", StringComparison.OrdinalIgnoreCase)

            || command.Equals("Print", StringComparison.OrdinalIgnoreCase)

            || command.Equals("ConsolePrint", StringComparison.OrdinalIgnoreCase)

            || command.Equals("TextPrint", StringComparison.OrdinalIgnoreCase);
```


<a id="helper-0b3f76ceeb560c2f"></a>
## `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue[] argumentValues`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineDefinition.cs:313`.

`public InjectionValue Call(InjectionValue[] argumentValues)`

**Result:** `InjectionValue`.

**Conditions:**

- `argumentValues.Length != parameterKinds.Length`
- `variadicSubrutine != null`
- `returnValue is InjectionValue injVal`
- `ex.InnerException is OperationCanceledException`

**Calls:**

- `Complete`
- `variadicSubrutine`
- `argumentValues[i].ConvertTo`
- `subrutine.DynamicInvoke`
- `ExceptionDispatchInfo.Capture(ex.InnerException).Throw`
- `ExceptionDispatchInfo.Capture`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue Call(InjectionValue[] argumentValues)

        {

            if (argumentValues.Length != parameterKinds.Length)

                throw new NativeSubrutineException($"Mismatch of argument ({argumentValues.Length}) and parameters ({parameterKinds.Length}) count and parameters for {Name}.");



            if (variadicSubrutine != null)

                return Complete(argumentValues, variadicSubrutine(argumentValues));



            object[] args = new object[argumentValues.Length];

            for (int i = 0; i < argumentValues.Length; i++)

                args[i] = argumentValues[i].ConvertTo(parameterKinds[i]);



            try

            {

                var returnValue = subrutine.DynamicInvoke(args);

                if (returnValue is InjectionValue injVal)

                    return Complete(argumentValues, injVal);



                return Complete(argumentValues, new InjectionValue(returnValue, subrutine.Method.ReturnType));

            }

            catch (TargetInvocationException ex)

            {

                if (ex.InnerException is OperationCanceledException)

                    ExceptionDispatchInfo.Capture(ex.InnerException).Throw();

                if (ex.InnerException != null)

                    throw new NativeSubrutineException(ex.InnerException.Message, ex.InnerException);

                else

                    throw;

            }

        }
```


<a id="helper-01fdb791c0805bea"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Remove`

Performs the displayed calls and state updates.

**Parameters:** `string name, int? type = null, int? hue = null`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:44`.

`public void Remove(string name, int? type = null, int? hue = null)`

**Result:** `void`.

**Conditions:**

- `type.HasValue`
- `hue.HasValue`
- `!type.HasValue`
- `lists.TryGetValue(name, out var filter)`

**Calls:**

- `RequireName`
- `Normalize`
- `lists.Remove`
- `lists.TryGetValue`
- `filter.Rules.Where`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Remove(string name, int? type = null, int? hue = null)
        {
            name = RequireName(name);
            if (type.HasValue) type = Normalize(type.Value);
            if (hue.HasValue) hue = Normalize(hue.Value);
            lock (sync)
            {
                if (!type.HasValue) lists.Remove(name);
                else if (lists.TryGetValue(name, out var filter))
                    lists[name] = new IgnoreTypeFilter(filter.Rules.Where(rule => rule.Type != type.Value
                        || hue.HasValue && rule.Hue != hue.Value));
            }
        }
```
