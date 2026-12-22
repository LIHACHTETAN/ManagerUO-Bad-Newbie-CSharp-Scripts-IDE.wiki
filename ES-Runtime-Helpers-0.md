[Українська](Runtime-Helpers-0) · [Русский](RU-Runtime-Helpers-0) · [English](EN-Runtime-Helpers-0) · [Deutsch](DE-Runtime-Helpers-0) · [Français](FR-Runtime-Helpers-0) · [Italiano](IT-Runtime-Helpers-0) · [Español](ES-Runtime-Helpers-0) · [繁體中文](ZH-TW-Runtime-Helpers-0) · [日本語](JA-Runtime-Helpers-0) · [한국어](KO-Runtime-Helpers-0)

# Funciones auxiliares 0

Código interno de implementación; no es un script independiente.

<a id="helper-0594a655f2413d4d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:190`.

`public int Armor`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Armor => Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0);
```


<a id="helper-0c15188c1ae2b350"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2179`.

`public void BookSetText(string text)`

**Resultado:** `void`.

**Condiciones:**

- `book == null`
- `!book.BadNewbieTrySetText(text)`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](ES-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTrySetText`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void BookSetText(string text) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetText: no open book."); return; }

            if (!book.BadNewbieTrySetText(text))

                Error("UO.BookSetText: read-only book or text exceeds the book page/line limits.");

        });
```


<a id="helper-0b7b94537669ae8f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:420`.

`public void ConnectClient()`

**Resultado:** `void`.

**Condiciones:**

- `_world.SessionControl is { } session`
- `NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting`
- `loginScene == null`
- `gameScene != null`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `session.RequestConnect`
- `Client.Game.GetScene<LoginScene>`
- `Client.Game.GetScene<GameScene>`
- `gameScene.RequestReconnectPreservingBadNewbie`
- `Client.Game.SetScene`
- `string.IsNullOrEmpty`
- [`LoginScene.ResolveReconnectPassword`](ES-Runtime-Helpers-3#helper-3d478c40d0adc9f0)
- `loginScene.Connect`

Código interno de implementación; no es un script independiente.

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

                    // This API normally runs from BadNewbieScripts.Update inside

                    // GameScene.Update. Replacing the scene reentrantly would

                    // clear the world underneath the remainder of that frame.

                    gameScene.RequestReconnectPreservingBadNewbie();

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:214`.

`public string CurrentProfilePath`

**Resultado:** `string`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string CurrentProfilePath => ProfileManager.ProfilePath ?? string.Empty;
```


<a id="helper-000a66f823614c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2322`.

`public void DeleteJournal(string text)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SplitPatterns`](ES-Runtime-Helpers-7#helper-754697a929f033e8)
- [`Matches`](ES-Runtime-Helpers-9#helper-9052005eeac1af12)
- `Math.Min`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            _world.Journal.RemoveEntries(entry => Matches(entry.Text, patterns));
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```


<a id="helper-045e1b40d9b8d484"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int color, int containerId, int range, bool recursive`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2849`.

`public int FindType(int type, int color, int containerId, int range, bool recursive)`

**Resultado:** `int`.

**Condiciones:**

- `!MatchesFindIdentity(item, type, color, ignoredTypes)

                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive)`
- `IsGroundFindContainer(containerId)`
- `!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](ES-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- [`ResolveFindRange`](ES-Runtime-Helpers-A#helper-aa4f8d1550616c58)
- [`MatchesFindIdentity`](ES-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](ES-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindContainer`](ES-Runtime-Helpers-F#helper-f7bc54d369cf0f6d)
- [`RegisterFound`](ES-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](ES-Runtime-Helpers-B#helper-b4cf216551555e4d))
- [`IsGroundFindContainer`](ES-Runtime-Helpers-5#helper-5a85861b5f11b03a)
- [`MatchesFindMobile`](ES-Runtime-Helpers-0#helper-087a9041e28ceb07) ([2](ES-Runtime-Helpers-8#helper-8ebb5cf079577d68))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                if (containerId > 1 && !recursive)
                {
                    uint container = (uint)containerId;
                    // Items can arrive before their container is linked. Keep world order.
                    foreach (Item item in _world.Items.Values)
                    {
                        if (item != null && item.Container == container && MatchesFindIdentity(item, type, color, ignoredTypes))
                            RegisterFound(item);
                    }
                    return _findItem;
                }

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:209`.

`public string GameServerAddress`

**Resultado:** `string`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GameServerAddress => Settings.GlobalSettings.IP ?? string.Empty;
```


<a id="helper-069b2f817f2b56ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4353`.

`private JournalEntry GetJournalEntry(int index)`

**Resultado:** `JournalEntry`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetJournalEntryUnsafe`](ES-Runtime-Helpers-0#helper-0c71644120c75598)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private JournalEntry GetJournalEntry(int index) => Invoke(() => GetJournalEntryUnsafe(index));
```


<a id="helper-0c71644120c75598"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntryUnsafe`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4354`.

`private static JournalEntry GetJournalEntryUnsafe(int index)`

**Resultado:** `JournalEntry`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static JournalEntry GetJournalEntryUnsafe(int index)

        {

            int actualIndex = JournalManager.Entries.Count - 1 - index;

            return actualIndex >= 0 && actualIndex < JournalManager.Entries.Count ? JournalManager.Entries[actualIndex] : null;

        }
```


<a id="helper-007451697e3063b0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string caption, bool extended`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:719`.

`public string[] GetMenuItems(string caption, bool extended)`

**Resultado:** `string[]`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`
- `value.BadNewbieCaption.IndexOf`
- `Array.Empty<string>`
- `menu.GetBadNewbieItemsEx`
- `menu.GetBadNewbieItems`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>

        {

            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed

                && value.BadNewbieCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);

            return menu == null ? Array.Empty<string>() : extended ? menu.GetBadNewbieItemsEx() : menu.GetBadNewbieItems();

        });
```


<a id="helper-04a957769c196b55"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2163`.

`private ISessionBook GetOpenBook()`

**Resultado:** `ISessionBook`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private ISessionBook GetOpenBook() => _world.Books.Last;
```


<a id="helper-0d54b184a9e6f7a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:366`.

`public int GetQuantity(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```


<a id="helper-08e7ede148fd8f33"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:268`.

`public int GetStrength(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetStrength(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0);
```


<a id="helper-0a6d6b7119f461ab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int tradeNumber`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:294`.

`public int GetTradeOpponent(int tradeNumber)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](ES-Runtime-Helpers-5#helper-5bafb347c49475d6)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetTradeOpponent(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return (int)(gump?.LocalSerial ?? 0);

        });
```


<a id="helper-0bb775bdf7647217"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:262`.

`public int GetX(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`WithEntity`](ES-Runtime-Helpers-0#helper-06e8b3836a504850)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => WithEntity(id, e => e.X);
```


<a id="helper-0ff8fdf48bbec27a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string method, string url, string body`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1910`.

`public string[] HttpRequest(string method, string url, string body)`

**Resultado:** `string[]`.

**Condiciones:**

- `request.Method == HttpMethod.Post`
- `!string.IsNullOrWhiteSpace(charset)`

**Llamadas:**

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

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:183`.

`public int Intelligence`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Intelligence => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0);
```


<a id="helper-0593190361cf805b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3239`.

`public int IsGumpCanBeClosed(int index)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```


<a id="helper-00a76c3e63d68c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:364`.

`public int IsNpc(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Mobiles.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => Invoke(() =>

            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```


<a id="helper-087a9041e28ceb07"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4414`.

`private bool MatchesFindMobile(Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes)`

**Resultado:** `bool`.

**Llamadas:**

- [`IsSelfMobile`](ES-Runtime-Helpers-F#helper-f9c40f5c90b53d69)
- [`MatchesFindIdentity`](ES-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](ES-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindMobileRange`](ES-Runtime-Helpers-0#helper-03f0f9154f071a35)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Mobile mobile, int range`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4434`.

`private bool MatchesFindMobileRange(Mobile mobile, int range)`

**Resultado:** `bool`.

**Llamadas:**

- `Math.Abs`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobileRange(Mobile mobile, int range)

        {

            return mobile.Distance <= range

                && (_world.Player == null || Math.Abs(mobile.Z - _world.Player.Z) <= State.FindVertical);

        }
```


<a id="helper-076caedfd3dc2711"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:717`.

`public int MenuPresent()`

**Resultado:** `int`.

**Llamadas:**

- [`WaitingMenu`](ES-Runtime-Helpers-A#helper-aaf35b54c1fdea1d)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MenuPresent() => WaitingMenu();
```


<a id="helper-09f03662cd669bce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:617`.

`public int Poisoned(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```


<a id="helper-0d14971c426ae35a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int serial`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4454`.

`private void RegisterFoundSerial(int serial)`

**Resultado:** `void`.

**Condiciones:**

- `_findItem == 0`

**Llamadas:**

- `_foundItems.Add`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4273`.

`public void ResetProfile()`

**Resultado:** `void`.

**Condiciones:**

- `!ProfileManager.ResetCurrentProfileToDefault()`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ProfileManager.ResetCurrentProfileToDefault`](ES-Runtime-Helpers-1#helper-1cb203460cdf50e4)
- [`Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ResetProfile() => Invoke(() =>

        {

            if (!ProfileManager.ResetCurrentProfileToDefault())

                Error("UO.ResetProfile: no active profile to reset.");

        });
```


<a id="helper-0582d841b89f6032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:213`.

`public string RuntimeProductVersion`

**Resultado:** `string`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductVersion => BadNewbieScriptEditorGump.PRODUCT_VERSION;
```


<a id="helper-02c417b4faec279a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `rules`, `buy`, `type`, `color`, `quantity`, `maxPrice`, `name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4188`.

`private static void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,

            int quantity, int maxPrice, string name)`

**Resultado:** `void`.

**Llamadas:** `rules.FirstOrDefault`, `rules.Remove`, `rules.Contains`, `rules.Add`, `string.IsNullOrWhiteSpace`, `name.Trim`, `Math.Min`, `Math.Max`.

**Condiciones:** `rules == null || type < 0 || type > ushort.MaxValue`; `quantity <= 0`; `existing != null`; `!rules.Contains(existing)`.

**Llamadas:**
- [`ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`](ES-Runtime-Helpers-2#helper-2418e6bc305a9571): `BackNewbieRuleLists.BelongsTo(rule, BackNewbieRuleLists.DefaultId)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](ES-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,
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
            Profile profile = GameplaySettings;
            if (profile != null)
            {
                if (buy) profile.BackNewbieAutoBuyEnabled = rules.Count > 0;
                else profile.BackNewbieAutoSellEnabled = rules.Count > 0;

                PersistGameplaySettings();
            }
        }
```

<a id="helper-0ef80484f0dfc9e0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int stat, int state`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2495`.

`public void SetStatLockState(int stat, int state)`

**Resultado:** `void`.

**Condiciones:**

- `_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2`
- `stat == 0`
- `stat == 1`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.ChangeStatLock`](ES-Runtime-Helpers-9#helper-95a9b73b4aaac267)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int direction, bool running`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3694`.

`public int StepQueued(int direction, bool running)`

**Resultado:** `int`.

**Llamadas:**

- [`QueueStep`](ES-Runtime-Helpers-E#helper-e59b2390859af562)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int StepQueued(int direction, bool running)

        {

            int result = QueueStep(direction, running, false).Result;

            return result == STEP_QUEUE_OVERFLOW ? STEP_QUEUE_GENERAL_ERROR : result;

        }
```


<a id="helper-0f2495420db3eec3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:357`.

`public void StopScript(int index)`

**Resultado:** `void`.

**Llamadas:**

- `_manager.StopScript`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void StopScript(int index) => _manager.StopScript(index);
```


<a id="helper-097b3d17d421b097"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:667`.

`public int TradeCount()`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Trades.Snapshot`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => Invoke(() => _world.Trades.Snapshot().Length);
```


<a id="helper-0272bb374f8ce9dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int x, int y, int z`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:887`.

`public void WaitTargetTile(int type, int x, int y, int z)`

**Resultado:** `void`.

**Llamadas:**

- `_manager.QueueTargetTile`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```


<a id="helper-082bc053fa3c8409"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2442`.

`public int WarMode()`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```


<a id="helper-0e0bf4a306794619"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4608`.

`private static void WarpMouse(int x, int y)`

**Resultado:** `void`.

**Llamadas:**

- [`RequireGameInput`](ES-Runtime-Helpers-5#helper-5a0d392521ac4227)
- `SDL3.SDL.SDL_WarpMouseInWindow`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id, Func<Entity, int> selector`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4675`.

`private int WithEntity(int id, Func<Entity, int> selector)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- `selector`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int WithEntity(int id, Func<Entity, int> selector) => Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0);
```


<a id="helper-0ce17ebbc2147ae8"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.AddMenuHook`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string caption, string item, bool persistent`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:1147`.

`internal void AddMenuHook(string caption, string item, bool persistent)`

**Resultado:** `void`.

**Llamadas:**

- `_menuHooks.Add`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void AddMenuHook(string caption, string item, bool persistent, MenuHookOwner owner = default)
        {
            lock (_menuHooksLock)
            {
                // Cancellation can win while registration waits in the game-thread queue.
                if (!owner.IsActive)
                    return;
                _menuHooks.Add(new BadNewbieMenuHook
                {
                    Caption = caption ?? string.Empty,
                    Item = item ?? string.Empty,
                    Persistent = persistent,
                    Owner = owner
                });
            }
        }
```


<a id="helper-0b04464a550f85ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiNameExists`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5433`.

`public int ApiNameExists(string name)`

**Resultado:** `int`.

**Llamadas:**

- [`NormalizeApiName`](ES-Runtime-Helpers-6#helper-64f147eab42c6214)
- `metadata.NativeSubrutines.Any`
- `definition.Name.Equals`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string spellName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6095`.

`private bool CastCore(string spellName)`

**Resultado:** `bool`.

**Condiciones:**

- `!spellId.HasValue`
- `bridge.Cast(spellId.Value) == 0`

**Llamadas:**

- [`ConvertSpellName`](ES-Runtime-Helpers-7#helper-7443d91d56d78e93)
- [`SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.Cast`](ES-Runtime-Helpers-3#helper-3ca1db594292222e)
- [`Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:87`.

`private int ClearClassMask(string name)`

**Resultado:** `int`.

**Condiciones:**

- `name != null`

**Llamadas:**

- `classRules.Remove`
- `classRules.Clear`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue[] values`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4982`.

`private InjectionValue CompactFindTypeExtended(InjectionValue[] values)`

**Resultado:** `InjectionValue`.

**Condiciones:**

- `values == null || values.Length < 7 || values.Length > 14`
- `mobileOnly && itemOnly`
- `!itemOnly && container <= 1`
- `!mobileOnly && notorieties.Count == 0`

**Llamadas:**

- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertContainer`](ES-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](ES-Runtime-Helpers-E#helper-e8f71ea40db7e56e))
- [`ResolveCompactDistance`](ES-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`ResolveCompactMaxZ`](ES-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`ParseIntMask`](ES-Runtime-Helpers-9#helper-9eabe297db8b5e65)
- [`bridge.GetIgnoreList`](ES-Runtime-Helpers-F#helper-f63415c959555d7e)
- `state.IgnoreTypeLists.FilterFor`
- [`bridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- `candidates.AddRange`
- [`FilterMobiles`](ES-Runtime-Helpers-0#helper-072b21f0062ab0b3)
- [`bridge.GetContent`](ES-Runtime-Helpers-2#helper-27a18aa011b7f9f7)
- [`bridge.GetWorldItems`](ES-Runtime-Helpers-2#helper-23d42981a758d0ff)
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

El archivo de origen contiene el código completo; siguen extractos exactos.

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue[] values`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5609`.

`private int CompactInJournal(InjectionValue[] values)`

**Resultado:** `int`.

**Condiciones:**

- `values == null || values.Length < 3 || values.Length > 7`

**Llamadas:**

- `values[0].ToString`
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`CurrentJournalTime`](ES-Runtime-Helpers-8#helper-8d396f97bf6e0f77)
- [`JournalTimestampToAge`](ES-Runtime-Helpers-E#helper-ef32ac7f2a10870a)
- [`ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`bridge.InJournalFiltered`](ES-Runtime-Helpers-B#helper-bd3eee5b2b7c4963)
- [`SelectJournalSearchResult`](ES-Runtime-Helpers-3#helper-38b2c70842d3db41)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3974`.

`public int Dead()`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.Dead`](ES-Runtime-Helpers-C#helper-c9210c4308db32c5)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```


<a id="helper-0022a330bcac4c5c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5495`.

`public int Drag(InjectionValue id)`

**Resultado:** `int`.

**Llamadas:**

- [`Drag`](ES-Runtime-Helpers-0#helper-0022a330bcac4c5c) ([2](ES-Runtime-Helpers-1#helper-17fa6cdb215a19e2) · [3](ES-Runtime-Helpers-5#helper-550a8aec63d29d04) · [4](ES-Runtime-Helpers-F#helper-f319dd5066d7e4f9))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```


<a id="helper-09b9a361f969b594"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1300`.

`int StealthContainer(int index)`

**Resultado:** `int`.

**Resultado:** `ConvertClientSearchContainer(arguments[index])`.

**Llamadas:** `ConvertClientSearchContainer`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`](ES-Runtime-Helpers-1#helper-17cb9f44b932707e): `ConvertClientSearchContainer(arguments[index])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
int StealthContainer(int index)

            {

                return ConvertClientSearchContainer(arguments[index]);

            }
```

<a id="helper-09563d39850bb9de"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2120`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](ES-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-00bbd67be8deef42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2118`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](ES-Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-062ccd5908b91ff8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2116`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](ES-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<a id="helper-03a6165886209873"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1723`.

**Resultado:** `new InjectionValue(bridge.ClientTargetResponsePresent())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](ES-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<a id="helper-0fe7128190519bb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1629`.

**Resultado:** `new InjectionValue(bridge.ConfirmTrade(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](ES-Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<a id="helper-06397325882cc544"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1376`.

**Resultado:** `new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate())`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](ES-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<a id="helper-065d99dba11b5a67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1522`.

**Resultado:** `new InjectionValue(flag)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](ES-Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<a id="helper-01a1be0f4a8d445a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2085`.

**Resultado:** `new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ES-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1454`.

**Resultado:** `new InjectionValue(bridge.FindItem)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](ES-Runtime-Helpers-7#helper-7a3c45512ac91231): [`bridge.FindItem`](ES-Runtime-Helpers-7#helper-7a3c45512ac91231).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "finditem": return new InjectionValue(bridge.FindItem);
```

<a id="helper-05c7e88d15fedf6b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1588`.

**Resultado:** `new InjectionValue(bridge.GetAltName(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](ES-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<a id="helper-02a5ab52bd6b37e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2102`.

**Resultado:** `StringArray(bridge.GetBuffBarInfo())`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](ES-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<a id="helper-06d02ec5b669d141"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1937`.

`new []`

**Resultado:** `[]`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](ES-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<a id="helper-036932991082b973"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1537`.

**Resultado:** `new InjectionValue(0)`; `new InjectionValue(step.Length > 1 ? step[1] : Arg(5))`.

**Condiciones:** `bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](ES-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2).

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1924`.

**Llamadas:**

- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2).

Código interno de implementación; no es un script independiente.

[`BuildPortablePath`](ES-Runtime-Helpers-B#helper-be0df3cfc7b5aefb)

```csharp INTERNALIMPLEMENTATION
case "getpatharray":
                {
                    var (x, y, z) = ReadMovementPosition(bridge as IApiMovementOwnershipBridge);
                    return BuildPortablePath(x, y, z, Arg(0), Arg(1), z, bridge.WorldNumber, Arg(3), 255,
                        Arg(2) != 0, false, avoidMobiles: bridge.Stamina < state.MoveThroughNpc,
                        allowDoors: state.MoveOpenDoor != 0);
                }
```

<a id="helper-033adff8e390a04d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1444`.

**Resultado:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](ES-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<a id="helper-054b00a5265161b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1453`.

**Resultado:** `ReadGoldValue()`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](ES-Runtime-Helpers-A#helper-a0aed13176f44d44): `ReadGoldValue()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<a id="helper-0852acc1d32907ac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1680`.

**Resultado:** `new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](ES-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<a id="helper-002b01986a2e192e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1590`.

**Resultado:** `new InjectionValue(bridge.IsMovable(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](ES-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<a id="helper-0ccdc1949a57d12c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1592`.

**Resultado:** `new InjectionValue(bridge.IsTrade())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](ES-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<a id="helper-02bd12984c988caf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1609`.

**Resultado:** `new InjectionValue(bridge.GetLastContainer())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](ES-Runtime-Helpers-8#helper-812b8fce4650610a): `bridge.GetLastContainer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<a id="helper-0255997a1657c575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2134`.

**Resultado:** `new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<a id="helper-0f0f8a149464c280"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1667`.

**Resultado:** `new InjectionValue(bridge.MenuHookPresent())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](ES-Runtime-Helpers-5#helper-5cac47b67425f76b): `bridge.MenuHookPresent()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<a id="helper-02edaf3c1614fe51"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1613`.

**Resultado:** `new InjectionValue(ReadPredictedCoordinate(2))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<a id="helper-06692ce79f3865ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1631`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](ES-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-08fc82ffa4885afa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1719`.

**Resultado:** `new InjectionValue(IsTargeting())`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](ES-Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<a id="helper-019826e0e763b75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1407`.

**Resultado:** `new InjectionValue(state.MoveExitOnDisconnect)`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a id="helper-02921e12b30a84e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1409`.

**Resultado:** `new InjectionValue(state.MoveOpenDoor)`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a id="helper-0e870fcf2f8238aa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1412`.

**Resultado:** `new InjectionValue(state.MoveTurnCost)`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a id="helper-0a3dd67c724297a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3046`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](ES-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a id="helper-0b81f3e8d845601e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3020`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](ES-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<a id="helper-05c2dd646293f10e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3071`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "infocolor":
                    if (arguments.Length == 0 && bridge.RequestInteractiveColorInfoTarget() != 0)
                        break;
                    SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}");
                    break;
```

<a id="helper-06f9a7d81282d353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3130`.

**Condiciones:** `createdSerial == 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2, 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(4, bridge.GetX(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(5, bridge.GetY(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](ES-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3175`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<a id="helper-0e597eef8a2f6657"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3178`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](ES-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a id="helper-00ae4218cfb47a48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3227`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](ES-Runtime-Helpers-A#helper-a0531e710e3c33a8): [`bridge.RuntimeProductName`](ES-Runtime-Helpers-A#helper-a0531e710e3c33a8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](ES-Runtime-Helpers-0#helper-0582d841b89f6032): [`bridge.RuntimeProductVersion`](ES-Runtime-Helpers-0#helper-0582d841b89f6032).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<a id="helper-072b21f0062ab0b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.FilterMobiles`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `distance`, `notoriety`, `body`, `maxZ`, `color`, `includeSelf`, `includeIgnored`, `aliveOnly`, `visibleOnly`, `nameMask`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5234`.

`private IEnumerable<int> FilterMobiles(int distance, InjectionValue notoriety, InjectionValue body,

            int maxZ, int color, bool includeSelf, bool includeIgnored = false, bool aliveOnly = false,

            bool visibleOnly = false, InjectionValue nameMask = default(InjectionValue))`

**Resultado:** `IEnumerable<int>`.

**Llamadas:** [`bridge.GetIgnoreList`](ES-Runtime-Helpers-F#helper-f63415c959555d7e), `state.IgnoreTypeLists.FilterFor`, [`ParseIntMask`](ES-Runtime-Helpers-9#helper-9eabe297db8b5e65), [`ParseTypeMask`](ES-Runtime-Helpers-F#helper-fa5b876104294249), [`bridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2), [`bridge.GetFindDistance`](ES-Runtime-Helpers-1#helper-1ba1e391c6a41b97), `Math.Max`, [`bridge.GetFindVertical`](ES-Runtime-Helpers-4#helper-47e84a41a8f0c276).

**Condiciones:** `(!includeSelf && id == self) || ignored.Contains(id) || MatchesIgnoredType(id, ignoredTypes)`; `effectiveDistance >= 0 && bridge.GetDistance(id) > effectiveDistance`; `effectiveMaxZ >= 0 && Math.Abs(bridge.GetZ(id) - selfZ) > effectiveMaxZ`; `notorieties.Count > 0 && !notorieties.Contains(bridge.GetNotoriety(id))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](ES-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](ES-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](ES-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notoriety)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](ES-Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(body)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](ES-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](ES-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](ES-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](ES-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ES-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](ES-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](ES-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`](ES-Runtime-Helpers-C#helper-c82fb3eb29d3bb12): `bridge.IsVisible(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`](ES-Runtime-Helpers-2#helper-26e1d6fa19b455f0): `MatchesTextMask(bridge.GetName(id), nameMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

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
                if (nameMask.Kind is not (InjectionValueKind.Unit or InjectionValueKind.Any)
                    && !MatchesTextMask(bridge.GetName(id), nameMask))
                    continue;
                yield return id;
            }
        }
```

<a id="helper-0bcf4904598b7439"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4799`.

`public string FindType(InjectionValue type)`

**Resultado:** `string`.

**Llamadas:**

- [`FindType`](ES-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](ES-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](ES-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](ES-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](ES-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](ES-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](ES-Runtime-Helpers-8#helper-8060738c230a8785) · [8](ES-Runtime-Helpers-8#helper-8df9db3f1df05390))
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```


<a id="helper-0185522eca3ac0ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListClear`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3507`.

`public void GListClear()`

**Resultado:** `void`.

**Llamadas:**

- `globalList.Clear`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```


<a id="helper-07e0ea2a2ee1cbee"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListGet`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue nameValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3501`.

`public InjectionValue GListGet(InjectionValue nameValue)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- `nameValue.ToString`
- `globalList.FindIndex`
- `pair.Key.Equals`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string abilityName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6145`.

`public int GetAbilityID(string abilityName)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.ResolveAbility`](ES-Runtime-Helpers-3#helper-3d375a1f8be97ca8)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```


<a id="helper-04f42cc1669b6a15"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDirection`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int currentX, int currentY, int targetX, int targetY`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3696`.

`private int GetDirection(int currentX, int currentY, int targetX, int targetY)`

**Resultado:** `int`.

**Condiciones:**

- `targetX < currentX && targetY == currentY`
- `targetX > currentX && targetY == currentY`
- `targetX == currentX && targetY > currentY`
- `targetX == currentX && targetY < currentY`

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3789`.

`public int GetDistance(int x, int y)`

**Resultado:** `int`.

**Llamadas:**

- [`GetDistance`](ES-Runtime-Helpers-0#helper-04a2b27154ce40ba) ([2](ES-Runtime-Helpers-2#helper-2a64e54479f50ccb) · [3](ES-Runtime-Helpers-4#helper-46bac35298d35e8b) · [4](ES-Runtime-Helpers-8#helper-8ed60f2ac11541bb) · [5](ES-Runtime-Helpers-A#helper-a277787ed3cf56a0))
- [`bridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```


<a id="helper-06acf6150c9a526d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalText`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5658`.

`public string GetJournalText(int index)`

**Resultado:** `string`.

**Llamadas:**

- [`SelectJournalEntry`](ES-Runtime-Helpers-F#helper-f235666fb4823fd4)
- [`ReadJournalSnapshot`](ES-Runtime-Helpers-F#helper-f57873b3e2886c31)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```


<a id="helper-0218717cf47a5805"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3952`.

`public int GetQuantity(string id)`

**Resultado:** `int`.

**Llamadas:**

- [`GetQuantity`](ES-Runtime-Helpers-0#helper-0218717cf47a5805) ([2](ES-Runtime-Helpers-D#helper-db36dc7962fed657))
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```


<a id="helper-07f22fdbc32123e6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetSerial`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3957`.

`public string GetSerial()`

**Resultado:** `string`.

**Llamadas:**

- [`NumberConversions.ToHex`](ES-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```


<a id="helper-0c0c22656f1f763f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6427`.

`public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- [`ToArray`](ES-Runtime-Helpers-C#helper-c195d1df47f93812)
- [`bridge.GetStaticTiles`](ES-Runtime-Helpers-D#helper-dd71c8c75041b3cd)
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-0ffacfc2b4f045e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string[] lines`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2671`.

`private InjectionValue GumpLinesResult(string[] lines)`

**Resultado:** `InjectionValue`.

**Condiciones:**

- `lines == null`
- `state.SilentMode == 0 && lines.Length > 0`

**Llamadas:**

- `Array.Empty<string>`
- [`bridge.TextPrint`](ES-Runtime-Helpers-7#helper-7ea4efb7a9a3052c)
- [`bridge.TextOpen`](ES-Runtime-Helpers-1#helper-1a586c0558acf8ce)
- [`StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5595`.

`public int InJournal(string pattern)`

**Resultado:** `int`.

**Llamadas:**

- [`InJournalCore`](ES-Runtime-Helpers-B#helper-be348883783d5ef9)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```


<a id="helper-0c02891ca0c0f4fa"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern, int startTime`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5630`.

`public int InJournalBetweenTimes(string pattern, int startTime)`

**Resultado:** `int`.

**Llamadas:**

- [`InJournalBetweenTimesCore`](ES-Runtime-Helpers-B#helper-baa8378f0b60387c)
- [`CurrentJournalTime`](ES-Runtime-Helpers-8#helper-8d396f97bf6e0f77)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```


<a id="helper-0c35a47d75a68f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5665`.

`public int JournalTimer(int index)`

**Resultado:** `int`.

**Llamadas:**

- [`JournalEntryTime`](ES-Runtime-Helpers-6#helper-6f9bab2b0df7c587) ([2](ES-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```


<a id="helper-0153fb60b97570b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Msg`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string message`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5574`.

`public void Msg(string message)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.ServerPrint`](ES-Runtime-Helpers-A#helper-a346bde8beea23df)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```


<a id="helper-0c56c2e0e2c64b21"></a>
## `InjectionScript.Runtime.InjectionApiUO.PlayWav`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string file`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5542`.

`public int PlayWav(string file)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.PlayWav`](ES-Runtime-Helpers-C#helper-c05195e3122cc807)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```


<a id="helper-0feaad28418eed56"></a>
## `InjectionScript.Runtime.InjectionApiUO.Poisoned`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3986`.

`public int Poisoned(InjectionValue id)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.Poisoned`](ES-Runtime-Helpers-0#helper-09f03662cd669bce)
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```


<a id="helper-02c64c37bac8c5c8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int component`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1187`.

`private int ReadPredictedCoordinate(int component)`

**Resultado:** `int`.

**Condiciones:**

- `bridge is IPredictedMovementBridge predicted`

**Llamadas:**

- [`bridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`bridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- [`bridge.GetDir`](ES-Runtime-Helpers-B#helper-b88c5366091aa999)
- `nameof`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3452`.

`public void SelectGump(InjectionValue id)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.SelectGump`](ES-Runtime-Helpers-7#helper-75060c8b443810f6)
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```


<a id="helper-0a794b39fdce483e"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3446`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.SendGumpSelect`](ES-Runtime-Helpers-1#helper-1e8f154c5b817182) ([2](ES-Runtime-Helpers-7#helper-7f6262f238ee69ed) · [3](ES-Runtime-Helpers-8#helper-8489c61cbb8d66e4) · [4](ES-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```


<a id="helper-0001c359ff180853"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetShowZ`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue stateValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6589`.

`public void SetShowZ(InjectionValue stateValue)`

**Resultado:** `void`.

**Llamadas:**

- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```


<a id="helper-0b33b8a261f4e332"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `targetKey`, `target`, `targetType`, `type`, `x`, `y`, `z`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4493`.

`public void Target(

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )`

**Resultado:** `void`.

**Llamadas:** [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), `selector.Equals`, [`TryGetObject`](ES-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae)), [`bridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7), [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1)).

**Condiciones:** `targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase)`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(z)`.

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6165`.

`public void TerminateAll()`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.Terminate`](ES-Runtime-Helpers-9#helper-95d64ec97c642bfc)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```


<a id="helper-009cc8c5e186a5b0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClear`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5571`.

`public void TextClear()`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.TextClear`](ES-Runtime-Helpers-4#helper-488d2e1c9f8a315a)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```


<a id="helper-0f7ee75cbf4705e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSpell`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3597`.

`public int TicksSpell()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksSpell() => ticksSpell;
```


<a id="helper-08d0c1fed024f5dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2595`.

`private void UpdateConnectionState()`

**Resultado:** `void`.

**Condiciones:**

- `bridge is IApiConnectionTimesBridge connectionTimes`
- `state.LastConnectionState == online`
- `online != 0`

**Llamadas:**

- `connectionTimes.GetConnectionTimes`
- [`bridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4150`.

`public void UpdateObject(InjectionValue id)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.UpdateObject`](ES-Runtime-Helpers-9#helper-92590b11e4e0afa5)
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```


<a id="helper-07761552562c6d2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4386`.

`public void WaitTargetObject(int id)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835) ([2](ES-Runtime-Helpers-F#helper-f8090edc466b00b8))
- [`Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id)

        {

            bridge.WaitTargetObject(id);

            ticksTarget = Timer();

        }
```


<a id="helper-0ea55e88db2a87cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4428`.

`public void WaitTargetType(InjectionValue type)`

**Resultado:** `void`.

**Llamadas:**

- [`WaitTargetType`](ES-Runtime-Helpers-0#helper-0ea55e88db2a87cd) ([2](ES-Runtime-Helpers-4#helper-4cb2d937f897bccb) · [3](ES-Runtime-Helpers-B#helper-b15f43fecd5b6920))
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```


<a id="helper-0b888612bd2babbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int milliseconds`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6334`.

`private void WaitWithEvents(int milliseconds)`

**Resultado:** `void`.

**Condiciones:**

- `remaining == 0`

**Llamadas:**

- `Math.Max`
- `injectionApi.Wait`
- [`DispatchLegacyEvents`](ES-Runtime-Helpers-C#helper-cb2465bf4d86e068)
- `Math.Min`

Código interno de implementación; no es un script independiente.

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

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:309`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(CompactFindList(values))`.

**Llamadas:** [`CompactFindList`](ES-Runtime-Helpers-5#helper-55ef4e16209080a1).

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](ES-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a id="helper-0105e30390d979e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1128`.

**Resultado:** `bridge.FollowersMax`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](ES-Runtime-Helpers-1#helper-1c8085a541f4961e): [`bridge.FollowersMax`](ES-Runtime-Helpers-1#helper-1c8085a541f4961e).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-09d7118f6bce9dfb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1125`.

**Resultado:** `bridge.EnergyResistance`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](ES-Runtime-Helpers-E#helper-e183783d59183dc5): [`bridge.EnergyResistance`](ES-Runtime-Helpers-E#helper-e183783d59183dc5).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-0d404dcbaea10516"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1106`.

**Resultado:** `bridge.MaxMana`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](ES-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): [`bridge.MaxMana`](ES-Runtime-Helpers-7#helper-761d2d1a6c5d63f8).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

<a id="helper-022aa6993b293706"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1129`.

**Resultado:** `bridge.Race`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](ES-Runtime-Helpers-7#helper-7b5a3501085f9747): [`bridge.Race`](ES-Runtime-Helpers-7#helper-7b5a3501085f9747).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

<a id="helper-0410b28080c2b41c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Resultado:** `bridge.Strength`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-0655e39bb02ac95f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1108`.

**Resultado:** `bridge.MaxStamina`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](ES-Runtime-Helpers-A#helper-a792123dee121e06): [`bridge.MaxStamina`](ES-Runtime-Helpers-A#helper-a792123dee121e06).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-045fc96bd5074114"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-00d4e9f87cda2172"></a>
## `InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string command`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:405`.

`private static bool IsRemainderTextCommand(string command)`

**Resultado:** `bool`.

**Llamadas:**

- `command.Equals`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static bool IsRemainderTextCommand(string command) =>
            command.Equals("Msg", StringComparison.OrdinalIgnoreCase)
            || command.Equals("Say", StringComparison.OrdinalIgnoreCase)
            || command.Equals("Print", StringComparison.OrdinalIgnoreCase)
            || command.Equals("ConsolePrint", StringComparison.OrdinalIgnoreCase)
            || command.Equals("TextPrint", StringComparison.OrdinalIgnoreCase)
            || command.Equals("FillInfoWindow", StringComparison.OrdinalIgnoreCase)
            || command.Equals("FillNewWindow", StringComparison.OrdinalIgnoreCase);
```


<a id="helper-0b3f76ceeb560c2f"></a>
## `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue[] argumentValues`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineDefinition.cs:314`.

`public InjectionValue Call(InjectionValue[] argumentValues)`

**Resultado:** `InjectionValue`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue Call(InjectionValue[] argumentValues)
            => RuntimeObservationBuffer.InvokeNested(this, argumentValues);
```


<a id="helper-01fdb791c0805bea"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Remove`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, int? type = null, int? hue = null`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:44`.

`public void Remove(string name, int? type = null, int? hue = null)`

**Resultado:** `void`.

**Condiciones:**

- `type.HasValue`
- `hue.HasValue`
- `!type.HasValue`
- `lists.TryGetValue(name, out var filter)`

**Llamadas:**

- [`RequireName`](ES-Runtime-Helpers-6#helper-67350b39123cd76a)
- [`Normalize`](ES-Runtime-Helpers-5#helper-50fb9b692ded48f1)
- `lists.Remove`
- `lists.TryGetValue`
- `filter.Rules.Where`

Código interno de implementación; no es un script independiente.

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
