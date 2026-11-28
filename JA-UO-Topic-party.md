[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# パーティー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

グループの招待状、メンバー、終了、メッセージ。これらの取引は、一般的な言論や商業取引とは異なります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| InParty | [UO.InParty](JA-UO-Topic-party#uo-inparty) |
| Invite | [UO.InviteToParty](JA-UO-Topic-party#uo-invitetoparty) |
| Accept | [UO.PartyAcceptInvite](JA-UO-Topic-party#uo-partyacceptinvite) |
| Decline | [UO.PartyDeclineInvite](JA-UO-Topic-party#uo-partydeclineinvite) |
| Leave | [UO.PartyLeave](JA-UO-Topic-party#uo-partyleave) |
| Remove Member | [UO.RemoveFromParty](JA-UO-Topic-party#uo-removefromparty) |
| Members List | [UO.PartyMembersList](JA-UO-Topic-party#uo-partymemberslist) |
| PartySay | [UO.PartySay](JA-UO-Topic-party#uo-partysay) |
|プライベートパーティーメッセージ | [UO.PartyPrivateMessageTo](JA-UO-Topic-party#uo-partyprivatemessageto) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### パーティー

[UO.InParty](JA-UO-Topic-party#uo-inparty) · [UO.InviteToParty](JA-UO-Topic-party#uo-invitetoparty) · [UO.PartyAcceptInvite](JA-UO-Topic-party#uo-partyacceptinvite) · [UO.PartyDeclineInvite](JA-UO-Topic-party#uo-partydeclineinvite) · [UO.PartyLeave](JA-UO-Topic-party#uo-partyleave) · [UO.RemoveFromParty](JA-UO-Topic-party#uo-removefromparty) · [UO.PartyMembersList](JA-UO-Topic-party#uo-partymemberslist) · [UO.PartyCanLootMe](JA-UO-Topic-party#uo-partycanlootme) · [UO.PartySay](JA-UO-Topic-party#uo-partysay) · [UO.PartyPrivateMessageTo](JA-UO-Topic-party#uo-partyprivatemessageto)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.PartyMembersList

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-party#uo-partymemberslist)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-party#uo-partysay)

```csharp
UO.PartySay("Ready");
```

## コマンドの完全なリファレンス

---

<a name="uo-inparty"></a>
## UO.InParty

[Українська](UO-Topic-party#uo-inparty) · [Русский](RU-UO-Topic-party#uo-inparty) · [English](EN-UO-Topic-party#uo-inparty) · [Deutsch](DE-UO-Topic-party#uo-inparty) · [Français](FR-UO-Topic-party#uo-inparty) · [Italiano](IT-UO-Topic-party#uo-inparty) · [Español](ES-UO-Topic-party#uo-inparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-inparty) · [日本語](JA-UO-Topic-party#uo-inparty) · [한국어](KO-UO-Topic-party#uo-inparty)

<a name="uo-inparty-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.InParty();
```

クライアントのパーティー ステータスに基づいて、現在のグループの存在を確認します。

<a name="uo-inparty-引数"></a>
### 引数

パラメータはありません。

<a name="uo-inparty-戻り値"></a>
### 戻り値

int 1 — ゼロではないserial リーダーが党内で知られています。 int 0 - リーダーはいません。これは参加者数やリスト内の自分のキャラクターのインデックスではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-inparty-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- このクライアントは、空ではないリスト行の数だけでなく、Party.Leader もチェックします。招待が受け入れられると、サーバーの更新後にステータスが変わります。

<a name="uo-inparty-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-inparty-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="uo-inparty-1グループの存在に基づいたフォーク-スクリプト---直接スクリプト"></a>
#### 1。グループの存在に基づいたフォーク スクリプト - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。現在のキャラクターのグループがチェックされます。
- チームはグループを作成せず、招待を受け入れません。

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-inparty-2状態を一度保存---スクリプト関数"></a>
#### 2。状態を一度保存​​ - スクリプト関数

**引数と実行の流れ：**

- inParty は数値 bool であり、参加者の数ではありません。
- 変数を再利用しても、変更されたグループは再読み込みされません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="uo-inparty-3更新を待つのは数回のチェックのみ---スクリプト-クラス"></a>
#### 3。更新を待つのは数回のチェックのみ - スクリプト クラス

**引数と実行の流れ：**

- 10 の一時停止時間は 200 ミリ秒以内です。サイクルは、コマンドの実行を加えた約 2 秒に制限されます。
- 待機しても、招待状は送信されず、グループへのメンバーシップも保証されません。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-inparty-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-inparty-uoinparty--uoinparty"></a>
#### `UO.InParty()` — `UO.InParty()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-39f3a6828881564b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](JA-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-invitetoparty"></a>
## UO.InviteToParty

[Українська](UO-Topic-party#uo-invitetoparty) · [Русский](RU-UO-Topic-party#uo-invitetoparty) · [English](EN-UO-Topic-party#uo-invitetoparty) · [Deutsch](DE-UO-Topic-party#uo-invitetoparty) · [Français](FR-UO-Topic-party#uo-invitetoparty) · [Italiano](IT-UO-Topic-party#uo-invitetoparty) · [Español](ES-UO-Topic-party#uo-invitetoparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-invitetoparty) · [日本語](JA-UO-Topic-party#uo-invitetoparty) · [한국어](KO-UO-Topic-party#uo-invitetoparty)

<a name="uo-invitetoparty-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.InviteToParty(object? objID);
```

キャラクターをグループに参加させるための招待をリクエストします。

<a name="uo-invitetoparty-引数"></a>
### 引数

- `objID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

<a name="uo-invitetoparty-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-invitetoparty-動作"></a>
### 動作

- PartyInvite は _manager.QueueTarget を介して serial を呼び出し、その後 RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-invitetoparty-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-invitetoparty-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="uo-invitetoparty-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターをグループに参加させるための招待をリクエストします。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-invitetoparty-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyInvite は _manager.QueueTarget を介して serial を呼び出し、その後 RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-invitetoparty-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-invitetoparty-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-invitetoparty-uoinvitetopartyobjid--uoinvitetopartyany"></a>
#### `UO.InviteToParty(objID)` — `UO.InviteToParty(Any)`

**引数:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5f7c0c873d001ef9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](JA-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partyacceptinvite"></a>
## UO.PartyAcceptInvite

[Українська](UO-Topic-party#uo-partyacceptinvite) · [Русский](RU-UO-Topic-party#uo-partyacceptinvite) · [English](EN-UO-Topic-party#uo-partyacceptinvite) · [Deutsch](DE-UO-Topic-party#uo-partyacceptinvite) · [Français](FR-UO-Topic-party#uo-partyacceptinvite) · [Italiano](IT-UO-Topic-party#uo-partyacceptinvite) · [Español](ES-UO-Topic-party#uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyacceptinvite) · [日本語](JA-UO-Topic-party#uo-partyacceptinvite) · [한국어](KO-UO-Topic-party#uo-partyacceptinvite)

<a name="uo-partyacceptinvite-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyAcceptInvite();
```

保存されたグループへの招待を受け入れます。

<a name="uo-partyacceptinvite-引数"></a>
### 引数

パラメータはありません。

<a name="uo-partyacceptinvite-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-partyacceptinvite-動作"></a>
### 動作

- PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="uo-partyacceptinvite-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partyacceptinvite-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="uo-partyacceptinvite-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたグループへの招待を受け入れます。

```csharp
UO.PartyAcceptInvite();
```

<a name="uo-partyacceptinvite-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="uo-partyacceptinvite-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partyacceptinvite-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](JA-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partycanlootme"></a>
## UO.PartyCanLootMe

[Українська](UO-Topic-party#uo-partycanlootme) · [Русский](RU-UO-Topic-party#uo-partycanlootme) · [English](EN-UO-Topic-party#uo-partycanlootme) · [Deutsch](DE-UO-Topic-party#uo-partycanlootme) · [Français](FR-UO-Topic-party#uo-partycanlootme) · [Italiano](IT-UO-Topic-party#uo-partycanlootme) · [Español](ES-UO-Topic-party#uo-partycanlootme) · [繁體中文](ZH-TW-UO-Topic-party#uo-partycanlootme) · [日本語](JA-UO-Topic-party#uo-partycanlootme) · [한국어](KO-UO-Topic-party#uo-partycanlootme)

<a name="uo-partycanlootme-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyCanLootMe(object? value);
```

パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

<a name="uo-partycanlootme-引数"></a>
### 引数

- `value` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

<a name="uo-partycanlootme-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-partycanlootme-動作"></a>
### 動作

- PartyCanLoot はローカルで Party.CanLoot を設定し、RequestPartyLootState (有効) を呼び出します。ゼロ以外の値はオンになり、0はオフになります。サーバーは引き続きルールをチェックします。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-partycanlootme-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partycanlootme-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="uo-partycanlootme-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

```csharp
UO.PartyCanLootMe(1);
```

<a name="uo-partycanlootme-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyCanLoot はローカルで Party.CanLoot を設定し、RequestPartyLootState (有効) を呼び出します。ゼロ以外の値はオンになり、0はオフになります。サーバーは引き続きルールをチェックします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="uo-partycanlootme-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partycanlootme-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**引数:** `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](JA-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partydeclineinvite"></a>
## UO.PartyDeclineInvite

[Українська](UO-Topic-party#uo-partydeclineinvite) · [Русский](RU-UO-Topic-party#uo-partydeclineinvite) · [English](EN-UO-Topic-party#uo-partydeclineinvite) · [Deutsch](DE-UO-Topic-party#uo-partydeclineinvite) · [Français](FR-UO-Topic-party#uo-partydeclineinvite) · [Italiano](IT-UO-Topic-party#uo-partydeclineinvite) · [Español](ES-UO-Topic-party#uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Topic-party#uo-partydeclineinvite) · [日本語](JA-UO-Topic-party#uo-partydeclineinvite) · [한국어](KO-UO-Topic-party#uo-partydeclineinvite)

<a name="uo-partydeclineinvite-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyDeclineInvite();
```

保存されたグループへの招待を拒否します。

<a name="uo-partydeclineinvite-引数"></a>
### 引数

パラメータはありません。

<a name="uo-partydeclineinvite-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-partydeclineinvite-動作"></a>
### 動作

- PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="uo-partydeclineinvite-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partydeclineinvite-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="uo-partydeclineinvite-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたグループへの招待を拒否します。

```csharp
UO.PartyDeclineInvite();
```

<a name="uo-partydeclineinvite-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="uo-partydeclineinvite-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partydeclineinvite-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](JA-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partyleave"></a>
## UO.PartyLeave

[Українська](UO-Topic-party#uo-partyleave) · [Русский](RU-UO-Topic-party#uo-partyleave) · [English](EN-UO-Topic-party#uo-partyleave) · [Deutsch](DE-UO-Topic-party#uo-partyleave) · [Français](FR-UO-Topic-party#uo-partyleave) · [Italiano](IT-UO-Topic-party#uo-partyleave) · [Español](ES-UO-Topic-party#uo-partyleave) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyleave) · [日本語](JA-UO-Topic-party#uo-partyleave) · [한국어](KO-UO-Topic-party#uo-partyleave)

<a name="uo-partyleave-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyLeave();
```

現在のキャラクターにグループからの脱退を要求します。

<a name="uo-partyleave-引数"></a>
### 引数

パラメータはありません。

<a name="uo-partyleave-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-partyleave-動作"></a>
### 動作

- PartyLeave プレイヤーがいる場合、GameActions.RequestPartyQuit(_world.Player); を呼び出します。 Player がないと何も送信されません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="uo-partyleave-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partyleave-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="uo-partyleave-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のキャラクターにグループからの脱退を要求します。

```csharp
UO.PartyLeave();
```

<a name="uo-partyleave-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyLeave プレイヤーがいる場合、GameActions.RequestPartyQuit(_world.Player); を呼び出します。 Player がないと何も送信されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partyleave-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partyleave-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](JA-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partymemberslist"></a>
## UO.PartyMembersList

[Українська](UO-Topic-party#uo-partymemberslist) · [Русский](RU-UO-Topic-party#uo-partymemberslist) · [English](EN-UO-Topic-party#uo-partymemberslist) · [Deutsch](DE-UO-Topic-party#uo-partymemberslist) · [Français](FR-UO-Topic-party#uo-partymemberslist) · [Italiano](IT-UO-Topic-party#uo-partymemberslist) · [Español](ES-UO-Topic-party#uo-partymemberslist) · [繁體中文](ZH-TW-UO-Topic-party#uo-partymemberslist) · [日本語](JA-UO-Topic-party#uo-partymemberslist) · [한국어](KO-UO-Topic-party#uo-partymemberslist)

<a name="uo-partymemberslist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.PartyMembersList();
```

Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。

<a name="uo-partymemberslist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-partymemberslist-戻り値"></a>
### 戻り値

地元の Party.Members からの int serial メンバーを配列します。空のエントリ/Serial=0は除外されます。配列は空である可能性があります。

<a name="uo-partymemberslist-動作"></a>
### 動作

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-partymemberslist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partymemberslist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-partymemberslist-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="uo-partymemberslist-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partymemberslist-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partymemberslist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](JA-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[Українська](UO-Topic-party#uo-partyprivatemessageto) · [Русский](RU-UO-Topic-party#uo-partyprivatemessageto) · [English](EN-UO-Topic-party#uo-partyprivatemessageto) · [Deutsch](DE-UO-Topic-party#uo-partyprivatemessageto) · [Français](FR-UO-Topic-party#uo-partyprivatemessageto) · [Italiano](IT-UO-Topic-party#uo-partyprivatemessageto) · [Español](ES-UO-Topic-party#uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyprivatemessageto) · [日本語](JA-UO-Topic-party#uo-partyprivatemessageto) · [한국어](KO-UO-Topic-party#uo-partyprivatemessageto)

<a name="uo-partyprivatemessageto-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyPrivateMessageTo(object? objID, object? msg);
```

グループメンバーにプライベートメッセージを送信します。

<a name="uo-partyprivatemessageto-引数"></a>
### 引数

- `objID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `msg` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-partyprivatemessageto-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-partyprivatemessageto-動作"></a>
### 動作

- PartySay は Text(1) と Arg(0) を取得します。 GameActions.SayParty(テキスト、serial) は、送信されたserial にメッセージをアドレス指定します。順序は、最初に ObjID、次に Msg です。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-partyprivatemessageto-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partyprivatemessageto-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="uo-partyprivatemessageto-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グループメンバーにプライベートメッセージを送信します。

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="uo-partyprivatemessageto-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartySay は Text(1) と Arg(0) を取得します。 GameActions.SayParty(テキスト、serial) は、送信されたserial にメッセージをアドレス指定します。順序は、最初に ObjID、次に Msg です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partyprivatemessageto-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partyprivatemessageto-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partyprivatemessageto-uopartyprivatemessagetoobjid-msg--uopartyprivatemessagetoanyany"></a>
#### `UO.PartyPrivateMessageTo(objID, msg)` — `UO.PartyPrivateMessageTo(Any,Any)`

**引数:** `objID` (Any), `msg` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8773db800170fd7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](JA-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partysay"></a>
## UO.PartySay

[Українська](UO-Topic-party#uo-partysay) · [Русский](RU-UO-Topic-party#uo-partysay) · [English](EN-UO-Topic-party#uo-partysay) · [Deutsch](DE-UO-Topic-party#uo-partysay) · [Français](FR-UO-Topic-party#uo-partysay) · [Italiano](IT-UO-Topic-party#uo-partysay) · [Español](ES-UO-Topic-party#uo-partysay) · [繁體中文](ZH-TW-UO-Topic-party#uo-partysay) · [日本語](JA-UO-Topic-party#uo-partysay) · [한국어](KO-UO-Topic-party#uo-partysay)

<a name="uo-partysay-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartySay(object? msg);
```

グループ全体にメッセージを送信します。

<a name="uo-partysay-引数"></a>
### 引数

- `msg` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-partysay-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-partysay-動作"></a>
### 動作

- GameActions.SayParty(テキスト、0) を呼び出します。 Null serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-partysay-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-partysay-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="uo-partysay-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グループ全体にメッセージを送信します。

```csharp
UO.PartySay("Ready");
```

<a name="uo-partysay-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- GameActions.SayParty(テキスト、0) を呼び出します。 Null serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Ready";
    if (Truth(UO.IsOnline()))
    {
        UO.PartySay(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partysay-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        SendText("Ready");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.PartySay(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partysay-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-partysay-uopartysaymsg--uopartysayany"></a>
#### `UO.PartySay(msg)` — `UO.PartySay(Any)`

**引数:** `msg` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-1e4971317e7327c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](JA-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefromparty"></a>
## UO.RemoveFromParty

[Українська](UO-Topic-party#uo-removefromparty) · [Русский](RU-UO-Topic-party#uo-removefromparty) · [English](EN-UO-Topic-party#uo-removefromparty) · [Deutsch](DE-UO-Topic-party#uo-removefromparty) · [Français](FR-UO-Topic-party#uo-removefromparty) · [Italiano](IT-UO-Topic-party#uo-removefromparty) · [Español](ES-UO-Topic-party#uo-removefromparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-removefromparty) · [日本語](JA-UO-Topic-party#uo-removefromparty) · [한국어](KO-UO-Topic-party#uo-removefromparty)

<a name="uo-removefromparty-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RemoveFromParty(object? objID);
```

serial までにグループメンバーの削除をリクエストします。

<a name="uo-removefromparty-引数"></a>
### 引数

- `objID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

<a name="uo-removefromparty-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-removefromparty-動作"></a>
### 動作

- PartyRemove が RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-removefromparty-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-removefromparty-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.RemoveFromParty");
UO.RemoveFromParty(UO.GetSerial("lasttarget"));
```

<a name="uo-removefromparty-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- serial までにグループメンバーの削除をリクエストします。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RemoveFromParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefromparty-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyRemove が RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RemoveFromParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefromparty-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RemoveFromParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefromparty-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-removefromparty-uoremovefrompartyobjid--uoremovefrompartyany"></a>
#### `UO.RemoveFromParty(objID)` — `UO.RemoveFromParty(Any)`

**引数:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5135f5c72290f1f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](JA-Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
