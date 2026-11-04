[Українська](Runtime-Helpers-0) · [Русский](RU-Runtime-Helpers-0) · [English](EN-Runtime-Helpers-0) · [Deutsch](DE-Runtime-Helpers-0) · [Français](FR-Runtime-Helpers-0) · [Italiano](IT-Runtime-Helpers-0) · [Español](ES-Runtime-Helpers-0) · [繁體中文](ZH-TW-Runtime-Helpers-0) · [日本語](JA-Runtime-Helpers-0) · [한국어](KO-Runtime-Helpers-0)

# 보조 함수 0

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

<a id="helper-0594a655f2413d4d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:164`.

`public int Armor`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Armor => Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0);
```


<a id="helper-0c15188c1ae2b350"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string text`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2008`.

`public void BookSetText(string text)`

**결과:** `void`.

**조건:**

- `book == null`
- `!book.YokoTrySetText(text)`

**호출:**

- `Invoke`
- `GetOpenBook`
- `Error`
- `book.YokoTrySetText`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:388`.

`public void ConnectClient()`

**결과:** `void`.

**조건:**

- `_world.SessionControl is { } session`
- `NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting`
- `loginScene == null`
- `gameScene != null`

**호출:**

- `Invoke`
- `session.RequestConnect`
- `Client.Game.GetScene<LoginScene>`
- `Client.Game.GetScene<GameScene>`
- `gameScene.RequestReconnectPreservingYoko`
- `Client.Game.SetScene`
- `string.IsNullOrEmpty`
- `LoginScene.ResolveReconnectPassword`
- `loginScene.Connect`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:188`.

`public string CurrentProfilePath`

**결과:** `string`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string CurrentProfilePath => ProfileManager.ProfilePath ?? string.Empty;
```


<a id="helper-000a66f823614c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string text`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2158`.

`public void DeleteJournal(string text)`

**결과:** `void`.

**조건:**

- `Matches(JournalManager.Entries[i].Text, patterns)`

**호출:**

- `Invoke`
- `SplitPatterns`
- `Matches`
- `JournalManager.Entries.RemoveAt`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int type, int color, int containerId, int range, bool recursive`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2696`.

`public int FindType(int type, int color, int containerId, int range, bool recursive)`

**결과:** `int`.

**조건:**

- `!MatchesFindIdentity(item, type, color, ignoredTypes)

                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive)`
- `IsGroundFindContainer(containerId)`
- `!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)`

**호출:**

- `Invoke`
- `ResetFindResults`
- `State.IgnoreTypeLists.FilterFor`
- `ResolveFindRange`
- `MatchesFindIdentity`
- `MatchesFindContainer`
- `RegisterFound`
- `IsGroundFindContainer`
- `MatchesFindMobile`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:183`.

`public string GameServerAddress`

**결과:** `string`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GameServerAddress => Settings.GlobalSettings.IP ?? string.Empty;
```


<a id="helper-069b2f817f2b56ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4067`.

`private JournalEntry GetJournalEntry(int index)`

**결과:** `JournalEntry`.

**호출:**

- `Invoke`
- `GetJournalEntryUnsafe`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private JournalEntry GetJournalEntry(int index) => Invoke(() => GetJournalEntryUnsafe(index));
```


<a id="helper-0c71644120c75598"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntryUnsafe`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4068`.

`private static JournalEntry GetJournalEntryUnsafe(int index)`

**결과:** `JournalEntry`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static JournalEntry GetJournalEntryUnsafe(int index)

        {

            int actualIndex = JournalManager.Entries.Count - 1 - index;

            return actualIndex >= 0 && actualIndex < JournalManager.Entries.Count ? JournalManager.Entries[actualIndex] : null;

        }
```


<a id="helper-007451697e3063b0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string caption, bool extended`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:692`.

`public string[] GetMenuItems(string caption, bool extended)`

**결과:** `string[]`.

**호출:**

- `Invoke`
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`
- `value.YokoCaption.IndexOf`
- `Array.Empty<string>`
- `menu.GetYokoItemsEx`
- `menu.GetYokoItems`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1992`.

`private ISessionBook GetOpenBook()`

**결과:** `ISessionBook`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private ISessionBook GetOpenBook() => _world.Books.Last;
```


<a id="helper-0d54b184a9e6f7a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:334`.

`public int GetQuantity(int id)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Items.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```


<a id="helper-08e7ede148fd8f33"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:236`.

`public int GetStrength(int id)`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetStrength(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0);
```


<a id="helper-0a6d6b7119f461ab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int tradeNumber`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:262`.

`public int GetTradeOpponent(int tradeNumber)`

**결과:** `int`.

**호출:**

- `Invoke`
- `FindNumberedTrade`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetTradeOpponent(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return (int)(gump?.LocalSerial ?? 0);

        });
```


<a id="helper-0bb775bdf7647217"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:230`.

`public int GetX(int id)`

**결과:** `int`.

**호출:**

- `WithEntity`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => WithEntity(id, e => e.X);
```


<a id="helper-0ff8fdf48bbec27a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string method, string url, string body`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1738`.

`public string[] HttpRequest(string method, string url, string body)`

**결과:** `string[]`.

**조건:**

- `request.Method == HttpMethod.Post`
- `!string.IsNullOrWhiteSpace(charset)`

**호출:**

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

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:157`.

`public int Intelligence`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Intelligence => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0);
```


<a id="helper-0593190361cf805b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3055`.

`public int IsGumpCanBeClosed(int index)`

**결과:** `int`.

**호출:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```


<a id="helper-00a76c3e63d68c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:332`.

`public int IsNpc(int id)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Mobiles.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => Invoke(() =>

            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```


<a id="helper-087a9041e28ceb07"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4128`.

`private bool MatchesFindMobile(Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes)`

**결과:** `bool`.

**호출:**

- `IsSelfMobile`
- `MatchesFindIdentity`
- `MatchesFindMobileRange`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `Mobile mobile, int range`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4148`.

`private bool MatchesFindMobileRange(Mobile mobile, int range)`

**결과:** `bool`.

**호출:**

- `Math.Abs`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobileRange(Mobile mobile, int range)

        {

            return mobile.Distance <= range

                && (_world.Player == null || Math.Abs(mobile.Z - _world.Player.Z) <= State.FindVertical);

        }
```


<a id="helper-076caedfd3dc2711"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:690`.

`public int MenuPresent()`

**결과:** `int`.

**호출:**

- `WaitingMenu`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MenuPresent() => WaitingMenu();
```


<a id="helper-09f03662cd669bce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:589`.

`public int Poisoned(int id)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```


<a id="helper-0d14971c426ae35a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4168`.

`private void RegisterFoundSerial(int serial)`

**결과:** `void`.

**조건:**

- `_findItem == 0`

**호출:**

- `_foundItems.Add`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3992`.

`public void ResetProfile()`

**결과:** `void`.

**조건:**

- `!ProfileManager.ResetCurrentProfileToDefault()`

**호출:**

- `Invoke`
- `ProfileManager.ResetCurrentProfileToDefault`
- `Error`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ResetProfile() => Invoke(() =>

        {

            if (!ProfileManager.ResetCurrentProfileToDefault())

                Error("UO.ResetProfile: no active profile to reset.");

        });
```


<a id="helper-0582d841b89f6032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:187`.

`public string RuntimeProductVersion`

**결과:** `string`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductVersion => YokoScriptEditorGump.PRODUCT_VERSION;
```


<a id="helper-02c417b4faec279a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `rules`, `buy`, `type`, `color`, `quantity`, `maxPrice`, `name`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3595`.

`private static void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,

            int quantity, int maxPrice, string name)`

**결과:** `void`.

**호출:** `rules.FirstOrDefault`, `rules.Remove`, `rules.Contains`, `rules.Add`, `string.IsNullOrWhiteSpace`, `name.Trim`, `Math.Min`, `Math.Max`.

**조건:** `rules == null || type < 0 || type > ushort.MaxValue`; `quantity <= 0`; `existing != null`; `!rules.Contains(existing)`.

**호출:**
- [`ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`](KO-Runtime-Helpers-2#classicuoconfigurationbacknewbierulelistsbelongsto): `BackNewbieRuleLists.BelongsTo(rule, BackNewbieRuleLists.DefaultId)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](KO-Runtime-Helpers-9#classicuoconfigurationprofilemanagersavecurrentprofile): `ProfileManager.SaveCurrentProfile()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int stat, int state`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2343`.

`public void SetStatLockState(int stat, int state)`

**결과:** `void`.

**조건:**

- `_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2`
- `stat == 0`
- `stat == 1`

**호출:**

- `Invoke`
- `GameActions.ChangeStatLock`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int direction, bool running`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3471`.

`public int StepQueued(int direction, bool running)`

**결과:** `int`.

**호출:**

- `QueueStep`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int StepQueued(int direction, bool running)

        {

            int result = QueueStep(direction, running, false).Result;

            return result == STEP_QUEUE_OVERFLOW ? STEP_QUEUE_GENERAL_ERROR : result;

        }
```


<a id="helper-0f2495420db3eec3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:325`.

`public void StopScript(int index)`

**결과:** `void`.

**호출:**

- `_manager.StopScript`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void StopScript(int index) => _manager.StopScript(index);
```


<a id="helper-097b3d17d421b097"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:641`.

`public int TradeCount()`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Trades.Snapshot`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => Invoke(() => _world.Trades.Snapshot().Length);
```


<a id="helper-0272bb374f8ce9dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int type, int x, int y, int z`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:853`.

`public void WaitTargetTile(int type, int x, int y, int z)`

**결과:** `void`.

**호출:**

- `_manager.QueueTargetTile`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```


<a id="helper-082bc053fa3c8409"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2290`.

`public int WarMode()`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```


<a id="helper-0e0bf4a306794619"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int x, int y`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4322`.

`private static void WarpMouse(int x, int y)`

**결과:** `void`.

**호출:**

- `RequireGameInput`
- `SDL3.SDL.SDL_WarpMouseInWindow`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id, Func<Entity, int> selector`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4351`.

`private int WithEntity(int id, Func<Entity, int> selector)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Get`
- `selector`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int WithEntity(int id, Func<Entity, int> selector) => Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0);
```


<a id="helper-0ce17ebbc2147ae8"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string caption, string item, bool persistent`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:949`.

`internal void AddMenuHook(string caption, string item, bool persistent)`

**결과:** `void`.

**호출:**

- `_menuHooks.Add`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5299`.

`public int ApiNameExists(string name)`

**결과:** `int`.

**호출:**

- `NormalizeApiName`
- `metadata.NativeSubrutines.Any`
- `definition.Name.Equals`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string spellName`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5961`.

`private bool CastCore(string spellName)`

**결과:** `bool`.

**조건:**

- `!spellId.HasValue`
- `bridge.Cast(spellId.Value) == 0`

**호출:**

- `ConvertSpellName`
- `SystemMessage`
- `bridge.Cast`
- `Timer`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:87`.

`private int ClearClassMask(string name)`

**결과:** `int`.

**조건:**

- `name != null`

**호출:**

- `classRules.Remove`
- `classRules.Clear`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue[] values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4885`.

`private InjectionValue CompactFindTypeExtended(InjectionValue[] values)`

**결과:** `InjectionValue`.

**조건:**

- `values == null || values.Length < 7 || values.Length > 14`
- `mobileOnly && itemOnly`
- `!itemOnly && container <= 1`
- `!mobileOnly && notorieties.Count == 0`

**호출:**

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

전체 코드는 소스 파일에 있으며 아래는 정확한 발췌입니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue[] values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5475`.

`private int CompactInJournal(InjectionValue[] values)`

**결과:** `int`.

**조건:**

- `values == null || values.Length < 3 || values.Length > 7`

**호출:**

- `values[0].ToString`
- `NumberConversions.ToInt`
- `CurrentJournalTime`
- `JournalTimestampToAge`
- `ToBoolean`
- `bridge.InJournalFiltered`
- `SelectJournalSearchResult`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3876`.

`public int Dead()`

**결과:** `int`.

**호출:**

- `bridge.Dead`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```


<a id="helper-0022a330bcac4c5c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5361`.

`public int Drag(InjectionValue id)`

**결과:** `int`.

**호출:**

- `Drag`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```


<a id="helper-09b9a361f969b594"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`

아래 식의 값을 반환합니다.

**매개변수:** `index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1221`.

`int StealthContainer(int index)`

**결과:** `int`.

**결과:** `ConvertClientSearchContainer(arguments[index])`.

**호출:** `ConvertClientSearchContainer`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoconvertclientsearchcontainer): `ConvertClientSearchContainer(arguments[index])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
int StealthContainer(int index)

            {

                return ConvertClientSearchContainer(arguments[index]);

            }
```

<a id="helper-09563d39850bb9de"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2031`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddchatuserignore): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-00bbd67be8deef42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2029`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeaddjournalignore): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-062ccd5908b91ff8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2027`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuodeletejournal): `DeleteJournal()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<a id="helper-03a6165886209873"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1645`.

**결과:** `new InjectionValue(bridge.ClientTargetResponsePresent())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeclienttargetresponsepresent): `bridge.ClientTargetResponsePresent()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<a id="helper-0fe7128190519bb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1551`.

**결과:** `new InjectionValue(bridge.ConfirmTrade(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeconfirmtrade): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<a id="helper-06397325882cc544"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1300`.

**결과:** `new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate())`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](KO-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoupdateconnectionstate): `UpdateConnectionState()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<a id="helper-065d99dba11b5a67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1446`.

**결과:** `new InjectionValue(flag)).ToArray())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeconverttileflags): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<a id="helper-01a1be0f4a8d445a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1998`.

**결과:** `new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1378`.

**결과:** `new InjectionValue(bridge.FindItem)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgefinditem): `bridge.FindItem`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "finditem": return new InjectionValue(bridge.FindItem);
```

<a id="helper-05c7e88d15fedf6b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1510`.

**결과:** `new InjectionValue(bridge.GetAltName(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetaltname): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<a id="helper-02a5ab52bd6b37e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2015`.

**결과:** `StringArray(bridge.GetBuffBarInfo())`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetbuffbarinfo): `bridge.GetBuffBarInfo()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<a id="helper-06d02ec5b669d141"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1852`.

`new []`

**결과:** `[]`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<a id="helper-036932991082b973"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1461`.

**결과:** `new InjectionValue(0)`; `new InjectionValue(step.Length > 1 ? step[1] : Arg(5))`.

**조건:** `bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1843`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuobuildportablepath): `BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<a id="helper-033adff8e390a04d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1368`.

**결과:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetstrength): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgestrength): `bridge.Strength`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<a id="helper-054b00a5265161b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1377`.

**결과:** `ReadGoldValue()`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoreadgoldvalue): `ReadGoldValue()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<a id="helper-0852acc1d32907ac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1602`.

**결과:** `new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeisgumpcanbeclosed): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<a id="helper-002b01986a2e192e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1512`.

**결과:** `new InjectionValue(bridge.IsMovable(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeismovable): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<a id="helper-0ccdc1949a57d12c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1514`.

**결과:** `new InjectionValue(bridge.IsTrade())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](KO-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeistrade): `bridge.IsTrade()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<a id="helper-02bd12984c988caf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1531`.

**결과:** `new InjectionValue(bridge.GetLastContainer())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetlastcontainer): `bridge.GetLastContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<a id="helper-0255997a1657c575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2045`.

**결과:** `new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<a id="helper-0f0f8a149464c280"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1589`.

**결과:** `new InjectionValue(bridge.MenuHookPresent())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgemenuhookpresent): `bridge.MenuHookPresent()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<a id="helper-02edaf3c1614fe51"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1535`.

**결과:** `new InjectionValue(ReadPredictedCoordinate(2))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](KO-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<a id="helper-06692ce79f3865ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1553`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgerenamemobile): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-08fc82ffa4885afa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1641`.

**결과:** `new InjectionValue(IsTargeting())`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoistargeting): `IsTargeting()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<a id="helper-019826e0e763b75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1331`.

**결과:** `new InjectionValue(state.MoveExitOnDisconnect)`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a id="helper-02921e12b30a84e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1333`.

**결과:** `new InjectionValue(state.MoveOpenDoor)`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a id="helper-0e870fcf2f8238aa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1336`.

**결과:** `new InjectionValue(state.MoveTurnCost)`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a id="helper-0a3dd67c724297a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2898`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetautobuyrule): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a id="helper-0b81f3e8d845601e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2872`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuomoveoff): `MoveOff()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<a id="helper-05c2dd646293f10e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2923`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetcolor): `bridge.GetColor(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "infocolor": SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}"); break;
```

<a id="helper-06f9a7d81282d353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2978`.

**조건:** `createdSerial == 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(2, 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(3, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(4, bridge.GetX(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(5, bridge.GetY(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](KO-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgecreatefakeitem): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3023`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuounequip): `Unequip("Hat")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<a id="helper-0e597eef8a2f6657"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3026`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a id="helper-00ae4218cfb47a48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3075`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeruntimeproductname): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeruntimeproductversion): `bridge.RuntimeProductVersion`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<a id="helper-072b21f0062ab0b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.FilterMobiles`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `distance`, `notoriety`, `body`, `maxZ`, `color`, `includeSelf`, `includeIgnored`, `aliveOnly`, `visibleOnly`, `nameMask`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4983`.

`private IEnumerable<int> FilterMobiles(int distance, InjectionValue notoriety, InjectionValue body,

            int maxZ, int color, bool includeSelf, bool includeIgnored = false, bool aliveOnly = false,

            bool visibleOnly = false, InjectionValue nameMask = default(InjectionValue))`

**결과:** `IEnumerable<int>`.

**호출:** `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `ParseIntMask`, `ParseTypeMask`, `bridge.GetZ`, `bridge.GetFindDistance`, `Math.Max`, `bridge.GetFindVertical`.

**조건:** `(!includeSelf && id == self) || ignored.Contains(id) || MatchesIgnoredType(id, ignoredTypes)`; `effectiveDistance >= 0 && bridge.GetDistance(id) > effectiveDistance`; `effectiveMaxZ >= 0 && Math.Abs(bridge.GetZ(id) - selfZ) > effectiveMaxZ`; `notorieties.Count > 0 && !notorieties.Contains(bridge.GetNotoriety(id))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetignorelist): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](KO-Runtime-Helpers-D#injectionscriptruntimestatenamedignorelistsfilterfor): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoparseintmask): `ParseIntMask(notoriety)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoparsetypemask): `ParseTypeMask(body)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetfinddistance): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmobiles): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuomatchesignoredtype): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetdistance): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetgraphics): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetcolor): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisdead): `bridge.IsDead(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisvisible): `bridge.IsVisible(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`](KO-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuomatchestextmask): `MatchesTextMask(bridge.GetName(id), nameMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue type`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4702`.

`public string FindType(InjectionValue type)`

**결과:** `string`.

**호출:**

- `FindType`
- `ResolveType`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```


<a id="helper-0185522eca3ac0ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListClear`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3412`.

`public void GListClear()`

**결과:** `void`.

**호출:**

- `globalList.Clear`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```


<a id="helper-07e0ea2a2ee1cbee"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListGet`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue nameValue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3406`.

`public InjectionValue GListGet(InjectionValue nameValue)`

**결과:** `InjectionValue`.

**호출:**

- `nameValue.ToString`
- `globalList.FindIndex`
- `pair.Key.Equals`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string abilityName`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6011`.

`public int GetAbilityID(string abilityName)`

**결과:** `int`.

**호출:**

- `bridge.ResolveAbility`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```


<a id="helper-04f42cc1669b6a15"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDirection`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int currentX, int currentY, int targetX, int targetY`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3588`.

`private int GetDirection(int currentX, int currentY, int targetX, int targetY)`

**결과:** `int`.

**조건:**

- `targetX < currentX && targetY == currentY`
- `targetX > currentX && targetY == currentY`
- `targetX == currentX && targetY > currentY`
- `targetX == currentX && targetY < currentY`

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int x, int y`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3691`.

`public int GetDistance(int x, int y)`

**결과:** `int`.

**호출:**

- `GetDistance`
- `bridge.GetX`
- `bridge.GetY`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```


<a id="helper-06acf6150c9a526d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalText`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5524`.

`public string GetJournalText(int index)`

**결과:** `string`.

**호출:**

- `SelectJournalEntry`
- `ReadJournalSnapshot`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```


<a id="helper-0218717cf47a5805"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3854`.

`public int GetQuantity(string id)`

**결과:** `int`.

**호출:**

- `GetQuantity`
- `GetObject`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```


<a id="helper-07f22fdbc32123e6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetSerial`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3859`.

`public string GetSerial()`

**결과:** `string`.

**호출:**

- `NumberConversions.ToHex`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```


<a id="helper-0c0c22656f1f763f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue x, InjectionValue y, InjectionValue map`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6293`.

`public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)`

**결과:** `InjectionValue`.

**호출:**

- `ToArray`
- `bridge.GetStaticTiles`
- `NumberConversions.ToInt`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-0ffacfc2b4f045e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string[] lines`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2574`.

`private InjectionValue GumpLinesResult(string[] lines)`

**결과:** `InjectionValue`.

**조건:**

- `lines == null`
- `state.SilentMode == 0 && lines.Length > 0`

**호출:**

- `Array.Empty<string>`
- `bridge.TextPrint`
- `bridge.TextOpen`
- `StringArray`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string pattern`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5461`.

`public int InJournal(string pattern)`

**결과:** `int`.

**호출:**

- `InJournalCore`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```


<a id="helper-0c02891ca0c0f4fa"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string pattern, int startTime`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5496`.

`public int InJournalBetweenTimes(string pattern, int startTime)`

**결과:** `int`.

**호출:**

- `InJournalBetweenTimesCore`
- `CurrentJournalTime`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```


<a id="helper-0c35a47d75a68f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimer`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5531`.

`public int JournalTimer(int index)`

**결과:** `int`.

**호출:**

- `JournalEntryTime`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```


<a id="helper-0153fb60b97570b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Msg`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string message`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public void Msg(string message)`

**결과:** `void`.

**호출:**

- `bridge.ServerPrint`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```


<a id="helper-0c56c2e0e2c64b21"></a>
## `InjectionScript.Runtime.InjectionApiUO.PlayWav`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string file`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5408`.

`public int PlayWav(string file)`

**결과:** `int`.

**호출:**

- `bridge.PlayWav`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```


<a id="helper-0feaad28418eed56"></a>
## `InjectionScript.Runtime.InjectionApiUO.Poisoned`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3888`.

`public int Poisoned(InjectionValue id)`

**결과:** `int`.

**호출:**

- `bridge.Poisoned`
- `GetObject`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```


<a id="helper-02c64c37bac8c5c8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int component`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1148`.

`private int ReadPredictedCoordinate(int component)`

**결과:** `int`.

**조건:**

- `bridge is IPredictedMovementBridge predicted`

**호출:**

- `bridge.GetX`
- `bridge.GetY`
- `bridge.GetZ`
- `bridge.GetDir`
- `nameof`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3357`.

`public void SelectGump(InjectionValue id)`

**결과:** `void`.

**호출:**

- `bridge.SelectGump`
- `NumberConversions.ToInt`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```


<a id="helper-0a794b39fdce483e"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3351`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)`

**결과:** `int`.

**호출:**

- `bridge.SendGumpSelect`
- `NumberConversions.ToInt`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```


<a id="helper-0001c359ff180853"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetShowZ`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue stateValue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6455`.

`public void SetShowZ(InjectionValue stateValue)`

**결과:** `void`.

**호출:**

- `NumberConversions.ToInt`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```


<a id="helper-0b33b8a261f4e332"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `targetKey`, `target`, `targetType`, `type`, `x`, `y`, `z`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4277`.

`public void Target(

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )`

**결과:** `void`.

**호출:** `NumberConversions.ToInt`, `selector.Equals`, `TryGetObject`, `bridge.Target`, `ResolveType`.

**조건:** `targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase)`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgetarget): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(targetKey)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(z)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6031`.

`public void TerminateAll()`

**결과:** `void`.

**호출:**

- `bridge.Terminate`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```


<a id="helper-009cc8c5e186a5b0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClear`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5437`.

`public void TextClear()`

**결과:** `void`.

**호출:**

- `bridge.TextClear`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```


<a id="helper-0f7ee75cbf4705e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSpell`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3489`.

`public int TicksSpell()`

**결과:** `int`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TicksSpell() => ticksSpell;
```


<a id="helper-08d0c1fed024f5dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2505`.

`private void UpdateConnectionState()`

**결과:** `void`.

**조건:**

- `bridge is IApiConnectionTimesBridge connectionTimes`
- `state.LastConnectionState == online`
- `online != 0`

**호출:**

- `connectionTimes.GetConnectionTimes`
- `bridge.IsOnline`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4052`.

`public void UpdateObject(InjectionValue id)`

**결과:** `void`.

**호출:**

- `bridge.UpdateObject`
- `GetObject`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```


<a id="helper-07761552562c6d2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4288`.

`public void WaitTargetObject(int id)`

**결과:** `void`.

**호출:**

- `bridge.WaitTargetObject`
- `Timer`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id)

        {

            bridge.WaitTargetObject(id);

            ticksTarget = Timer();

        }
```


<a id="helper-0ea55e88db2a87cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue type`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4330`.

`public void WaitTargetType(InjectionValue type)`

**결과:** `void`.

**호출:**

- `WaitTargetType`
- `ResolveType`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```


<a id="helper-0b888612bd2babbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int milliseconds`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6200`.

`private void WaitWithEvents(int milliseconds)`

**결과:** `void`.

**조건:**

- `remaining == 0`

**호출:**

- `Math.Max`
- `injectionApi.Wait`
- `DispatchLegacyEvents`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:304`.

`values`

**결과:** `values`.

**결과:** `new InjectionValue(CompactFindList(values))`.

**호출:** `CompactFindList`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindlist): `CompactFindList(values)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a id="helper-0105e30390d979e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**결과:** `bridge.FollowersMax`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgefollowersmax): `bridge.FollowersMax`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-09d7118f6bce9dfb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**결과:** `bridge.EnergyResistance`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](KO-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeenergyresistance): `bridge.EnergyResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-0d404dcbaea10516"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1027`.

**결과:** `bridge.MaxMana`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgemaxmana): `bridge.MaxMana`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

<a id="helper-022aa6993b293706"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1050`.

**결과:** `bridge.Race`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgerace): `bridge.Race`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

<a id="helper-0410b28080c2b41c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**결과:** `bridge.Strength`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgestrength): `bridge.Strength`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-0655e39bb02ac95f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**결과:** `bridge.MaxStamina`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgemaxstamina): `bridge.MaxStamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-045fc96bd5074114"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-00d4e9f87cda2172"></a>
## `InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string command`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:340`.

`private static bool IsRemainderTextCommand(string command)`

**결과:** `bool`.

**호출:**

- `command.Equals`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue[] argumentValues`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineDefinition.cs:313`.

`public InjectionValue Call(InjectionValue[] argumentValues)`

**결과:** `InjectionValue`.

**조건:**

- `argumentValues.Length != parameterKinds.Length`
- `variadicSubrutine != null`
- `returnValue is InjectionValue injVal`
- `ex.InnerException is OperationCanceledException`

**호출:**

- `Complete`
- `variadicSubrutine`
- `argumentValues[i].ConvertTo`
- `subrutine.DynamicInvoke`
- `ExceptionDispatchInfo.Capture(ex.InnerException).Throw`
- `ExceptionDispatchInfo.Capture`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, int? type = null, int? hue = null`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:44`.

`public void Remove(string name, int? type = null, int? hue = null)`

**결과:** `void`.

**조건:**

- `type.HasValue`
- `hue.HasValue`
- `!type.HasValue`
- `lists.TryGetValue(name, out var filter)`

**호출:**

- `RequireName`
- `Normalize`
- `lists.Remove`
- `lists.TryGetValue`
- `filter.Rules.Where`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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
