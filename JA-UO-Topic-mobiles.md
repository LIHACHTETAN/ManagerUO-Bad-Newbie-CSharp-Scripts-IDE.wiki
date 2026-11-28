[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# キャラクターと生物

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

クライアントがすでに知っているキャラクター、NPC、モンスター、ペット。シリアルは特定のクリーチャー、body/type そのグラフィックを定義します。これらは異なる意味です。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Players | [UO.GetMobiles](JA-UO-Topic-mobiles#uo-getmobiles) · [UO.FindMobile](JA-UO-Topic-search-Part-2#uo-findmobile) |
| NPC | [UO.IsNpc](JA-UO-Topic-mobiles#uo-isnpc) · [UO.FindMobile](JA-UO-Topic-search-Part-2#uo-findmobile) |
| Monsters | [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype) · [UO.FindMobile](JA-UO-Topic-search-Part-2#uo-findmobile) |
| Pets | [UO.GetPetsCurrent](JA-UO-Topic-mobiles#uo-getpetscurrent) · [UO.GetPetsMax](JA-UO-Topic-mobiles#uo-getpetsmax) |
| Followers | [UO.GetFollowers](JA-UO-Topic-mobiles#uo-getfollowers) · [UO.GetFollowersMax](JA-UO-Topic-mobiles#uo-getfollowersmax) |
| Name / Serial / Body | [UO.GetName](JA-UO-Topic-items#uo-getname) · [UO.GetSerial](JA-UO-Topic-items#uo-getserial) · [UO.GetType](JA-UO-Topic-items#uo-gettype) |
|座標 | [UO.GetX](JA-UO-Topic-world-geometry#uo-getx) · [UO.GetY](JA-UO-Topic-world-geometry#uo-gety) ​​· [UO.GetZ](JA-UO-Topic-world-geometry-Part-2#uo-getz) |
| Distance | [UO.GetDistance](JA-UO-Topic-world-geometry#uo-getdistance) |
| Notoriety | [UO.Notoriety](JA-UO-Topic-mobiles#uo-notoriety) |
| Status | [UO.GetStatus](JA-UO-Topic-character-Part-3#uo-getstatus) · [UO.Alive](JA-UO-Topic-character#uo-alive) · [UO.Dead](JA-UO-Topic-character#uo-dead) · [UO.Hidden](JA-UO-Topic-character-Part-3#uo-hidden) · [UO.Poisoned](JA-UO-Topic-character-Part-4#uo-poisoned) · [UO.Paralyzed](JA-UO-Topic-character-Part-4#uo-paralyzed) |
| Rename | [UO.Rename](JA-UO-Topic-mobiles#uo-rename) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### プレイヤー / NPC / モンスター

[UO.GetMobile](JA-UO-Topic-mobiles#uo-getmobile) · [UO.GetMobiles](JA-UO-Topic-mobiles#uo-getmobiles) · [UO.IsNpc](JA-UO-Topic-mobiles#uo-isnpc)

### ペット / Followers

[UO.Followers](JA-UO-Topic-mobiles#uo-followers) · [UO.GetFollowers](JA-UO-Topic-mobiles#uo-getfollowers) · [UO.FollowersMax](JA-UO-Topic-mobiles#uo-followersmax) · [UO.GetFollowersMax](JA-UO-Topic-mobiles#uo-getfollowersmax) · [UO.PetsCurrent](JA-UO-Topic-mobiles#uo-petscurrent) · [UO.GetPetsCurrent](JA-UO-Topic-mobiles#uo-getpetscurrent) · [UO.PetsMax](JA-UO-Topic-mobiles#uo-petsmax) · [UO.GetPetsMax](JA-UO-Topic-mobiles#uo-getpetsmax)

### Notoriety

[UO.Notoriety](JA-UO-Topic-mobiles#uo-notoriety) · [UO.GetNotoriety](JA-UO-Topic-mobiles#uo-getnotoriety)

### Rename

[UO.CanChangeName](JA-UO-Topic-mobiles#uo-canchangename) · [UO.MobileCanBeRenamed](JA-UO-Topic-mobiles#uo-mobilecanberenamed) · [UO.Rename](JA-UO-Topic-mobiles#uo-rename) · [UO.RenameMobile](JA-UO-Topic-mobiles#uo-renamemobile)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetMobiles

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-mobiles#uo-getmobiles)

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetNotoriety

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-mobiles#uo-getnotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

## コマンドの完全なリファレンス

---

<a name="uo-canchangename"></a>
## UO.CanChangeName

[Українська](UO-Topic-mobiles#uo-canchangename) · [Русский](RU-UO-Topic-mobiles#uo-canchangename) · [English](EN-UO-Topic-mobiles#uo-canchangename) · [Deutsch](DE-UO-Topic-mobiles#uo-canchangename) · [Français](FR-UO-Topic-mobiles#uo-canchangename) · [Italiano](IT-UO-Topic-mobiles#uo-canchangename) · [Español](ES-UO-Topic-mobiles#uo-canchangename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-canchangename) · [日本語](JA-UO-Topic-mobiles#uo-canchangename) · [한국어](KO-UO-Topic-mobiles#uo-canchangename)

<a name="uo-canchangename-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CanChangeName(object? id);
```

クライアントが mobile の名前を変更できるという既知の兆候を確認します。

<a name="uo-canchangename-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

<a name="uo-canchangename-戻り値"></a>
### 戻り値

int 1 - ロードされた mobile には属性 IsRenamable があります。 int 0 - 属性が欠落しています。オブジェクトは mobile ではないか、不明または削除されています。これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-canchangename-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

<a name="uo-canchangename-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-canchangename-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="uo-canchangename-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- self 引数はその文字を明示的に選択します。状態 - 1/0 のみ。
- これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canchangename-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- IsNpc は被写体と未知のオブジェクトを除外します。 target は、変化する lasttarget へのライブ参照ではなく、単一の serial を保存します。
- 結果はフィールド IsRenamable を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canchangename-3一時停止前後の状態の比較---スクリプト-クラス"></a>
#### 3。一時停止前後の状態の比較 - スクリプト クラス

**引数と実行の流れ：**

- UO.Wait(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2 つの画像を比較します。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-canchangename-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](JA-Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](JA-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-followers"></a>
## UO.Followers

[Українська](UO-Topic-mobiles#uo-followers) · [Русский](RU-UO-Topic-mobiles#uo-followers) · [English](EN-UO-Topic-mobiles#uo-followers) · [Deutsch](DE-UO-Topic-mobiles#uo-followers) · [Français](FR-UO-Topic-mobiles#uo-followers) · [Italiano](IT-UO-Topic-mobiles#uo-followers) · [Español](ES-UO-Topic-mobiles#uo-followers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followers) · [日本語](JA-UO-Topic-mobiles#uo-followers) · [한국어](KO-UO-Topic-mobiles#uo-followers)

<a name="uo-followers-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Followers();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータス カウンター、つまり占有されているペット コントロール スロットを読み取ります。

<a name="uo-followers-引数"></a>
### 引数

パラメータはありません。

<a name="uo-followers-戻り値"></a>
### 戻り値

int - 占有されているペット コントロール スロット、クライアント モデルの 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-followers-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Followers がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsCurrent/Followers は、ステータス type >= 3 から占有されている制御スロットを報告します。 1 匹のペットが複数のスロットを占有することができます。召喚および飼い慣らされた生き物のルールはサーバーによって設定されます。これは、表示されている mobile の数でも、ID ペットのリストでも、近くにある動物の数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-followers-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-followers-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Followers();
UO.Print("Followers: " + Convert.ToString(result));
```

<a name="uo-followers-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followers-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followers-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Followers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-followers-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-followers-uofollowers--uofollowers"></a>
#### `UO.Followers()` — `UO.Followers()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`](Runtime-Helpers-F.md#helper-f2cd726d2294c454).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](JA-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-followersmax"></a>
## UO.FollowersMax

[Українська](UO-Topic-mobiles#uo-followersmax) · [Русский](RU-UO-Topic-mobiles#uo-followersmax) · [English](EN-UO-Topic-mobiles#uo-followersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-followersmax) · [Français](FR-UO-Topic-mobiles#uo-followersmax) · [Italiano](IT-UO-Topic-mobiles#uo-followersmax) · [Español](ES-UO-Topic-mobiles#uo-followersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followersmax) · [日本語](JA-UO-Topic-mobiles#uo-followersmax) · [한국어](KO-UO-Topic-mobiles#uo-followersmax)

<a name="uo-followersmax-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FollowersMax();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータスカウンター、つまりペット制御スロットの最大値を読み取ります。

<a name="uo-followersmax-引数"></a>
### 引数

パラメータはありません。

<a name="uo-followersmax-戻り値"></a>
### 戻り値

int - 最大ペット制御スロット、クライアント モデルでは 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-followersmax-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FollowersMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsMax/FollowersMax は、空きスロットではなく、ステータス type >= 3 からサーバーによって許可される合計スロット制限を報告します。制限を超えるスロットが占有されている可能性があります。空き容量を最大電流とみなして、負の結果を 0 に置き換えます。チームは何も解放せず、何も飼いならさず、何も要求しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-followersmax-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-followersmax-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="uo-followersmax-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followersmax-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followersmax-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.FollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-followersmax-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-followersmax-uofollowersmax--uofollowersmax"></a>
#### `UO.FollowersMax()` — `UO.FollowersMax()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`](Runtime-Helpers-0.md#helper-0105e30390d979e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](JA-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfollowers"></a>
## UO.GetFollowers

[Українська](UO-Topic-mobiles#uo-getfollowers) · [Русский](RU-UO-Topic-mobiles#uo-getfollowers) · [English](EN-UO-Topic-mobiles#uo-getfollowers) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowers) · [Français](FR-UO-Topic-mobiles#uo-getfollowers) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowers) · [Español](ES-UO-Topic-mobiles#uo-getfollowers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowers) · [日本語](JA-UO-Topic-mobiles#uo-getfollowers) · [한국어](KO-UO-Topic-mobiles#uo-getfollowers)

<a name="uo-getfollowers-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFollowers();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータス カウンター、つまり占有されているペット コントロール スロットを読み取ります。

<a name="uo-getfollowers-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getfollowers-戻り値"></a>
### 戻り値

int - 占有されているペット コントロール スロット、クライアント モデルの 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-getfollowers-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Followers がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsCurrent/Followers は、ステータス type >= 3 から占有されている制御スロットを報告します。 1 匹のペットが複数のスロットを占有することができます。召喚および飼い慣らされた生き物のルールはサーバーによって設定されます。これは、表示されている mobile の数でも、ID ペットのリストでも、近くにある動物の数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-getfollowers-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getfollowers-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFollowers();
UO.Print("GetFollowers: " + Convert.ToString(result));
```

<a name="uo-getfollowers-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.GetFollowers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowers-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetFollowers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowers-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetFollowers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfollowers-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getfollowers-uogetfollowers--uogetfollowers"></a>
#### `UO.GetFollowers()` — `UO.GetFollowers()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`](Runtime-Helpers-8.md#helper-80b49df5e3c4b298).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](JA-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfollowersmax"></a>
## UO.GetFollowersMax

[Українська](UO-Topic-mobiles#uo-getfollowersmax) · [Русский](RU-UO-Topic-mobiles#uo-getfollowersmax) · [English](EN-UO-Topic-mobiles#uo-getfollowersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowersmax) · [Français](FR-UO-Topic-mobiles#uo-getfollowersmax) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowersmax) · [Español](ES-UO-Topic-mobiles#uo-getfollowersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowersmax) · [日本語](JA-UO-Topic-mobiles#uo-getfollowersmax) · [한국어](KO-UO-Topic-mobiles#uo-getfollowersmax)

<a name="uo-getfollowersmax-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFollowersMax();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータスカウンター、つまりペット制御スロットの最大値を読み取ります。

<a name="uo-getfollowersmax-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getfollowersmax-戻り値"></a>
### 戻り値

int - 最大ペット制御スロット、クライアント モデルでは 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-getfollowersmax-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FollowersMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsMax/FollowersMax は、空きスロットではなく、ステータス type >= 3 からサーバーによって許可される合計スロット制限を報告します。制限を超えるスロットが占有されている可能性があります。空き容量を最大電流とみなして、負の結果を 0 に置き換えます。チームは何も解放せず、何も飼いならさず、何も要求しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-getfollowersmax-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getfollowersmax-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFollowersMax();
UO.Print("GetFollowersMax: " + Convert.ToString(result));
```

<a name="uo-getfollowersmax-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowersmax-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowersmax-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfollowersmax-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getfollowersmax-uogetfollowersmax--uogetfollowersmax"></a>
#### `UO.GetFollowersMax()` — `UO.GetFollowersMax()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`](Runtime-Helpers-6.md#helper-65f249dc3519389d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](JA-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmobile"></a>
## UO.GetMobile

[Українська](UO-Topic-mobiles#uo-getmobile) · [Русский](RU-UO-Topic-mobiles#uo-getmobile) · [English](EN-UO-Topic-mobiles#uo-getmobile) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobile) · [Français](FR-UO-Topic-mobiles#uo-getmobile) · [Italiano](IT-UO-Topic-mobiles#uo-getmobile) · [Español](ES-UO-Topic-mobiles#uo-getmobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobile) · [日本語](JA-UO-Topic-mobiles#uo-getmobile) · [한국어](KO-UO-Topic-mobiles#uo-getmobile)

<a name="uo-getmobile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetMobile(object? id);
```

物件の記録を1件ずつコンパクトにまとめたID。

<a name="uo-getmobile-引数"></a>
### 引数

- `id` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。

<a name="uo-getmobile-戻り値"></a>
### 戻り値

9 フィールドの配列: [0] int serial、[1] string 名前、[2] int X、[3] int Y、[4] int Z、[5] int HP、[6] int MaxHP、[7] int 悪名、[8] int 方向0..7。未知の ID の場合、配列には 9 フィールドもあります。渡された ID が保存され、名前は空で、使用できない数値プロパティは 0 です。これは TMobile の完全な Pascal レコードではありません。

<a name="uo-getmobile-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- フィールドが 9 つあるからといって、そのキャラクターの存在が確認されるわけではありません。 Exists を使用してください。コマンド自体は、ID が Mobile に属しているかどうかをチェックしません。アイテムの名前/座標およびゼロ文字プロパティが返される場合があります。
- 他のキャラクターのHP/MaxHPはサーバーから送信されたスケールに依存します。 Z - 機器の層ではなく、高さです。

<a name="uo-getmobile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getmobile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetMobile("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobile-1キャラクターの名前と健康状態を読み取る---直接スクリプト"></a>
#### 1。キャラクターの名前と健康状態を読み取る - 直接スクリプト

**引数と実行の流れ：**

- ID=self。 [1] は名前、[5]/[6] は現在および最大の HP であり、Mana ではありません。
- 配列には 9 つの固定フィールドがあります。ワールドに入る前に、空の名前と0/0が可能です。

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

<a name="uo-getmobile-2選択した文字の座標を読み取る---スクリプト関数"></a>
#### 2。選択した文字の座標を読み取る - スクリプト関数

**引数と実行の流れ：**

- lasttarget は文字を指す必要があります。 [2]/[3]/[4] - 世界の X/Y/Z。
- まず、オブジェクトの存在がチェックされます。ターゲットがバッグ内のアイテムの場合、座標はそのガンプを参照します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobile-3選択したモバイル---スクリプト-クラスのステータスを確認します"></a>
#### 3。選択したモバイル - スクリプト クラスのステータスを確認します。

**引数と実行の流れ：**

- [7] - 悪名を意味します。 [8] - 0..7 の方向。 type のフィールドはありません。
- このコマンドは既知のデータを読み取りますが、キャラクターに指示を出したり、戦闘モードを切り替えたりするものではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmobile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getmobile-uogetmobileid--uogetmobileany"></a>
#### `UO.GetMobile(id)` — `UO.GetMobile(Any)`

**引数:** `id` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-af1b3c5f8d25a804).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](JA-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](JA-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](JA-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmobile":

                {

                    int id = Arg(0);

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),

                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),

                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmobiles"></a>
## UO.GetMobiles

[Українська](UO-Topic-mobiles#uo-getmobiles) · [Русский](RU-UO-Topic-mobiles#uo-getmobiles) · [English](EN-UO-Topic-mobiles#uo-getmobiles) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobiles) · [Français](FR-UO-Topic-mobiles#uo-getmobiles) · [Italiano](IT-UO-Topic-mobiles#uo-getmobiles) · [Español](ES-UO-Topic-mobiles#uo-getmobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobiles) · [日本語](JA-UO-Topic-mobiles#uo-getmobiles) · [한국어](KO-UO-Topic-mobiles#uo-getmobiles)

<a name="uo-getmobiles-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? distance);
dynamic UO.GetMobiles(object? distance, object? notoriety);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly, object? visibleOnly);
```

一致するロードされた文字/NPC の配列 ID を取得します。これは、スクリプトが複数のターゲットをチェックする必要がある場合、独自のターゲットを選択する場合、環境を計算する場合、またはアクションの前に独自の条件を追加する必要がある場合に必要です。

<a name="uo-getmobiles-引数"></a>
### 引数

- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。
- `body` - 特定のキャラクターのID や着用している鎧のtype ではなく、キャラクターの身体/NPC のグラフィック。数値、16 進文字列、文字列 "0x0190|0x0191"、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。標準グラフィックボディタイプの表。負の数 (デフォルトでは -1)、0xFFFF、「任意」、空の文字列または空の配列単独 - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `nearest` - true/1 は配列を近いものから遠いものに並べ替え、等しい場合は serial で並べ替えます。 false/0 は、デフォルトでクライアントの順序を保持します。これは追加の半径や 1 つのオブジェクトの選択ではありません。
- `includeSelf` - true/1 では、他のすべてのフィルターと Ignore が許可している場合に self を有効にすることができます。 false/0 はデフォルトで self を除外します。含めても、結果に self が存在することは保証されません。
- `aliveOnly` - true/1 は、IsDead != 0 のモバイルを除外します。 false/0 は、デフォルトではこの条件を追加しません。 HP をゼロと比較せず、死体アイテムを検索せず、ターゲットが召喚後に生き続けることを保証しません。
- `visibleOnly` - true/1 には、ClassicUO の現在の状態に従って IsVisible=1 が必要です。 false/0 は、デフォルトでは条件を追加しません。これはロードされたオブジェクトのクライアントに対する可視性であり、壁/視線のチェックではありません。幾何学的チェックのために、座標を含む別の UO.CheckLOS があります。サーバーは依然としてアクションを拒否する可能性があります。

<a name="uo-getmobiles-戻り値"></a>
### 戻り値

アレイ<int> - serial モバイル。空の配列は、一致するものが存在しないことを意味します。ターゲット[0]の前にArrayLengthをチェックしてください。 body/type、合計HP、1/0ではありません。引数のない形式は、FindDistance/FindVertical/Ignore に引き続き適用され、self は除外されます。

<a name="uo-getmobiles-動作"></a>
### 動作

- ローカル検索: ダウンロード済みのモバイルのみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナやアイテムはモバイルではありません。
- 条件は同時に適用されます (AND)。 body/悪評内の有効な代替案は、OR を通じて結合されます。 FindItem、FindCount、GetFoundItems の検索は変わりません。
- body/notoriety では、有効な番号を持つマスクはこれらを使用します: "any|5" は依然として 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。制限がない場合は、-1 を個別に渡します。このルールを classMask に適用しないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 を渡すことは、フラグ、false および 0 と同様に同等です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。明確な true/false を使用します。
- 0..8 位置引数がサポートされています。 classMask と色はこのコマンドには存在しません。ここでは引数 AttackNearest の順序を引き継がないでください。
- 配列 - スナップショット ID。ターゲットは後で消える可能性があります。検索とアクションの間に待機があった場合は、Exists を再確認してください。単独で攻撃するものはありません。

<a name="uo-getmobiles-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getmobiles-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetMobiles(5, 2, -1, 8, true, false, true, true);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobiles-1最も近い同盟国を選択し以下を有効にします---直接スクリプト"></a>
#### 1。最も近い同盟国を選択し、以下を有効にします - 直接スクリプト

**引数と実行の流れ：**

- nearestFirst=true は同盟国[0]を最も近い同盟国にします。 Follow によりバックグラウンド ウォーキングが可能になります。 UO.Follow(0) が停止します。味方の名前/クラスはこのコマンドによって決定されません。

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-2危険なターゲットをカウントしその数に基づいてアクションを選択する---スクリプト機能"></a>
#### 2。危険なターゲットをカウントし、その数に基づいてアクションを選択する - スクリプト機能

**引数と実行の流れ：**

- ここでは最も近い = false が適切です。カウンターは重要です。 ArrayLength は、スタック内のアイテムの数ではなく、モバイルの数です。 Alarm はログに通知を出力します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true);
    var count = ArrayLength(enemies);
    if (Truth(count == 1))
    {
        UO.Attack(enemies[0]);
    }
    else if (Truth(count > 1))
    {
        UO.Alarm();
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-3同じセル上のリストとそれ自体を含む高さ---スクリプトクラス"></a>
#### 3。同じセル上のリストとそれ自体を含む高さ - スクリプトクラス

**引数と実行の流れ：**

- 距離=0 - 同一のX/Y、maxZ=0 - 同一のZ。 body は 2 つの graphic に制限されます。 includeSelf=true では self が許可されますが、body および aliveOnly と一致する必要があります。この例では、同じ正方形上の他の文字を報告します。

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
        var sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false);
        var i = 0;
        var others = 0;
        while (Truth(i < ArrayLength(sameCell)))
        {
            if (Truth(sameCell[i] != UO.GetSerial("self")))
            {
                others += 1;
            }

            i += 1;
        }

        if (Truth(others > 0))
        {
            UO.Alarm();
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmobiles-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getmobiles-uogetmobiles--uogetmobiles"></a>
#### `UO.GetMobiles()` — `UO.GetMobiles()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance--uogetmobilesany"></a>
#### `UO.GetMobiles(distance)` — `UO.GetMobiles(Any)`

**引数:** `distance` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety--uogetmobilesanyany"></a>
#### `UO.GetMobiles(distance, notoriety)` — `UO.GetMobiles(Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body--uogetmobilesanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body)` — `UO.GetMobiles(Any,Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any), `body` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz--uogetmobilesanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ)` — `UO.GetMobiles(Any,Any,Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest--uogetmobilesanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest)` — `UO.GetMobiles(Any,Any,Any,Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself--uogetmobilesanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly--uogetmobilesanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly-visibleonly--uogetmobilesanyanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly, visibleOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getnotoriety"></a>
## UO.GetNotoriety

[Українська](UO-Topic-mobiles#uo-getnotoriety) · [Русский](RU-UO-Topic-mobiles#uo-getnotoriety) · [English](EN-UO-Topic-mobiles#uo-getnotoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-getnotoriety) · [Français](FR-UO-Topic-mobiles#uo-getnotoriety) · [Italiano](IT-UO-Topic-mobiles#uo-getnotoriety) · [Español](ES-UO-Topic-mobiles#uo-getnotoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getnotoriety) · [日本語](JA-UO-Topic-mobiles#uo-getnotoriety) · [한국어](KO-UO-Topic-mobiles#uo-getnotoriety)

<a name="uo-getnotoriety-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? id);
```

クライアントモデルからキャラクターの評判を読み取ります。

<a name="uo-getnotoriety-引数"></a>
### 引数

- `id` — 指定された単一パラメータ形式の場合のみのオプションのオブジェクト: serial 数値/16 進文字列、「self」、「lasttarget」、または名前 AddObject。これはgraphic/typeではありません。議論がなければ、自分の文字が読み取られます。別のオブジェクトを読み取る前に、UO.Exists を確認してください。不明な名前ではスコープが開きません。

<a name="uo-getnotoriety-戻り値"></a>
### 戻り値

int — 0=不明、1=無実、2=味方、3=灰色、4=犯罪者、5=敵、6=殺人者、 7=無敵。これはステータスコードであり、hue、カルマ、名声ではありません。不明な mobile は 0 を与えます。

<a name="uo-getnotoriety-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getnotoriety-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getnotoriety-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(result));
```

<a name="uo-getnotoriety-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。キャラクターの評判は値に保存されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

<a name="uo-getnotoriety-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。キャラクターの評判は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnotoriety-3選択したオブジェクトのプロパティの読み取り---スクリプト-クラス"></a>
#### 3。選択したオブジェクトのプロパティの読み取り - スクリプト クラス

**引数と実行の流れ：**

- 単一の引数はオブジェクト lasttarget を選択します。その serial はクライアントに知られている必要があります。グラフィック/type はここには転送されません。
- 別のオブジェクトのデータは、Exists が肯定的であっても不明な場合があります。バッグ内のアイテムの座標はワールドポイントではなくコンテナの位置を取得します。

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getnotoriety-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getnotoriety-uogetnotoriety--uogetnotoriety"></a>
#### `UO.GetNotoriety()` — `UO.GetNotoriety()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`](Runtime-Helpers-4.md#helper-417c2f66cdb83cef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietyany"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e3a4bb53caaf97e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietyinteger"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](JA-Runtime-Helpers-2#helper-233922806957f2b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietystring"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](JA-Runtime-Helpers-3#helper-3d1ad995edb94a90).
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](JA-Runtime-Helpers-2#helper-233922806957f2b4): `GetNotoriety(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpetscurrent"></a>
## UO.GetPetsCurrent

[Українська](UO-Topic-mobiles#uo-getpetscurrent) · [Русский](RU-UO-Topic-mobiles#uo-getpetscurrent) · [English](EN-UO-Topic-mobiles#uo-getpetscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetscurrent) · [Français](FR-UO-Topic-mobiles#uo-getpetscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-getpetscurrent) · [Español](ES-UO-Topic-mobiles#uo-getpetscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetscurrent) · [日本語](JA-UO-Topic-mobiles#uo-getpetscurrent) · [한국어](KO-UO-Topic-mobiles#uo-getpetscurrent)

<a name="uo-getpetscurrent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetPetsCurrent();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータス カウンター、つまり占有されているペット コントロール スロットを読み取ります。

<a name="uo-getpetscurrent-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getpetscurrent-戻り値"></a>
### 戻り値

int - 占有されているペット コントロール スロット、クライアント モデルの 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-getpetscurrent-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Followers がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsCurrent/Followers は、ステータス type >= 3 から占有されている制御スロットを報告します。 1 匹のペットが複数のスロットを占有することができます。召喚および飼い慣らされた生き物のルールはサーバーによって設定されます。これは、表示されている mobile の数でも、ID ペットのリストでも、近くにある動物の数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-getpetscurrent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getpetscurrent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetPetsCurrent();
UO.Print("GetPetsCurrent: " + Convert.ToString(result));
```

<a name="uo-getpetscurrent-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.GetPetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetscurrent-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetscurrent-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetPetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpetscurrent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getpetscurrent-uogetpetscurrent--uogetpetscurrent"></a>
#### `UO.GetPetsCurrent()` — `UO.GetPetsCurrent()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`](Runtime-Helpers-D.md#helper-de42215e00170610).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](JA-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpetsmax"></a>
## UO.GetPetsMax

[Українська](UO-Topic-mobiles#uo-getpetsmax) · [Русский](RU-UO-Topic-mobiles#uo-getpetsmax) · [English](EN-UO-Topic-mobiles#uo-getpetsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetsmax) · [Français](FR-UO-Topic-mobiles#uo-getpetsmax) · [Italiano](IT-UO-Topic-mobiles#uo-getpetsmax) · [Español](ES-UO-Topic-mobiles#uo-getpetsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetsmax) · [日本語](JA-UO-Topic-mobiles#uo-getpetsmax) · [한국어](KO-UO-Topic-mobiles#uo-getpetsmax)

<a name="uo-getpetsmax-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetPetsMax();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータスカウンター、つまりペット制御スロットの最大値を読み取ります。

<a name="uo-getpetsmax-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getpetsmax-戻り値"></a>
### 戻り値

int - 最大ペット制御スロット、クライアント モデルでは 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-getpetsmax-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FollowersMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsMax/FollowersMax は、空きスロットではなく、ステータス type >= 3 からサーバーによって許可される合計スロット制限を報告します。制限を超えるスロットが占有されている可能性があります。空き容量を最大電流とみなして、負の結果を 0 に置き換えます。チームは何も解放せず、何も飼いならさず、何も要求しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-getpetsmax-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getpetsmax-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetPetsMax();
UO.Print("GetPetsMax: " + Convert.ToString(result));
```

<a name="uo-getpetsmax-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.Followers();
var maximum = UO.GetPetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetsmax-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetPetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetsmax-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetPetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpetsmax-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getpetsmax-uogetpetsmax--uogetpetsmax"></a>
#### `UO.GetPetsMax()` — `UO.GetPetsMax()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`](Runtime-Helpers-2.md#helper-285bed8c2820be8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](JA-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isnpc-explicit"></a>
## UO.IsNPC

[Українська](UO-Topic-mobiles#uo-isnpc-explicit) · [Русский](RU-UO-Topic-mobiles#uo-isnpc-explicit) · [English](EN-UO-Topic-mobiles#uo-isnpc-explicit) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc-explicit) · [Français](FR-UO-Topic-mobiles#uo-isnpc-explicit) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc-explicit) · [Español](ES-UO-Topic-mobiles#uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc-explicit) · [日本語](JA-UO-Topic-mobiles#uo-isnpc-explicit) · [한국어](KO-UO-Topic-mobiles#uo-isnpc-explicit)

<a name="uo-isnpc-explicit-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsNPC(object? objID);
```

ロードされた mobile を明示的に渡された serial と照合します。

<a name="uo-isnpc-explicit-引数"></a>
### 引数

- `objID` - 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。 IsNpc のみ、引数のないフォームも登録されています。self が使用されます。

<a name="uo-isnpc-explicit-戻り値"></a>
### 戻り値

int 1 - ロードされていますが、削除されていません mobile。 int 0 - 不明なオブジェクト serial またはリモートオブジェクト。 IsNPC という名前は「ノンプレイヤーキャラクターのみ」という意味ではなく、自分のキャラクターや他のプレイヤーも1 となります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-isnpc-explicit-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- ゲーム マネージャーは、IsNpc と IsNPC を同じ名前のバリアントとして扱います。 C# ソース コードでは、公開形式の正確なスペルを使用してください。この結果では、プレイヤーと NPC を確実に区別することはできません。この区別のルールはサーバーによって異なります。

C# では、名前の文字の大文字と小文字が区別されます。 UO.IsNPC には引数が必要です。引数なしの形式 UO.IsNpc() では、self が選択されます。どちらの名前も、NPC 専用ではなく、プレイヤーを含む mobile をチェックします。

<a name="uo-isnpc-explicit-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isnpc-explicit-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="uo-isnpc-explicit-1自分のキャラクターのserialを確認---直接スクリプト"></a>
#### 1。自分のキャラクターのserialを確認 - 直接スクリプト

**引数と実行の流れ：**

- この C# 形式には引数が必要です。自分のキャラクターも 1 を与えます。これは mobile のテストであり、NPC に限定されるものではありません。

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="uo-isnpc-explicit-2座標を読み取る前にロードされたターゲットを選択---スクリプト関数"></a>
#### 2。座標を読み取る前にロードされたターゲットを選択 - スクリプト関数

**引数と実行の流れ：**

- シリアルはlasttargetから取得されます。座標は、クライアントに既知の mobile が存在する場合にのみ読み取られます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="uo-isnpc-explicit-3キャラクターとバックパックの比較---シナリオクラス"></a>
#### 3。キャラクターとバックパックの比較 - シナリオクラス

**引数と実行の流れ：**

- ワールドに入るキャラクターはmobileで、バックパックがアイテムです。結果はローカル読み取りの瞬間を指します。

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isnpc-explicit-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**引数:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](JA-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isnpc"></a>
## UO.IsNpc

[Українська](UO-Topic-mobiles#uo-isnpc) · [Русский](RU-UO-Topic-mobiles#uo-isnpc) · [English](EN-UO-Topic-mobiles#uo-isnpc) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc) · [Français](FR-UO-Topic-mobiles#uo-isnpc) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc) · [Español](ES-UO-Topic-mobiles#uo-isnpc) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc) · [日本語](JA-UO-Topic-mobiles#uo-isnpc) · [한국어](KO-UO-Topic-mobiles#uo-isnpc)

<a name="uo-isnpc-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
```

<a name="uo-isnpc-引数"></a>
### 引数

- `id` - 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。 IsNpc のみ、引数のないフォームも登録されています。self が使用されます。

<a name="uo-isnpc-戻り値"></a>
### 戻り値

int 1 - ロードされていますが、削除されていません mobile。 int 0 - 不明なオブジェクト serial またはリモートオブジェクト。 IsNPC という名前は「ノンプレイヤーキャラクターのみ」という意味ではなく、自分のキャラクターや他のプレイヤーも1 となります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-isnpc-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- ゲーム マネージャーは、IsNpc と IsNPC を同じ名前のバリアントとして扱います。 C# ソース コードでは、公開形式の正確なスペルを使用してください。この結果では、プレイヤーと NPC を確実に区別することはできません。この区別のルールはサーバーによって異なります。

<a name="uo-isnpc-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isnpc-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="uo-isnpc-1自分のキャラクターをテストする---直接スクリプト"></a>
#### 1。自分のキャラクターをテストする - 直接スクリプト

**引数と実行の流れ：**

- 引数のない形式では、self が選択されます。結果 1/0 は serial ではなく、NPC とプレイヤーを区別しません。

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="uo-isnpc-2-mobileオブジェクトと未知のターゲットの区別はスクリプトの機能です"></a>
#### 2。 mobile、オブジェクトと未知のターゲットの区別はスクリプトの機能です

**引数と実行の流れ：**

- lasttarget を事前選択します。まず、オブジェクトのロードがチェックされます。 mobile という分類は彼の敵意を定義するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="uo-isnpc-3-mobile---スクリプト-クラスからのみクライアントに知られているヒットの読み取り"></a>
#### 3。 mobile - スクリプト クラスからのみクライアントに知られているヒットの読み取り

**引数と実行の流れ：**

- 他の人のヒットはサーバーによって正規化できます。このチェックでは完全なステータスは要求されません。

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isnpc-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](JA-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](JA-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**引数:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](JA-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](JA-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**引数:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](JA-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](JA-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-mobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Українська](UO-Topic-mobiles#uo-mobilecanberenamed) · [Русский](RU-UO-Topic-mobiles#uo-mobilecanberenamed) · [English](EN-UO-Topic-mobiles#uo-mobilecanberenamed) · [Deutsch](DE-UO-Topic-mobiles#uo-mobilecanberenamed) · [Français](FR-UO-Topic-mobiles#uo-mobilecanberenamed) · [Italiano](IT-UO-Topic-mobiles#uo-mobilecanberenamed) · [Español](ES-UO-Topic-mobiles#uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-mobilecanberenamed) · [日本語](JA-UO-Topic-mobiles#uo-mobilecanberenamed) · [한국어](KO-UO-Topic-mobiles#uo-mobilecanberenamed)

<a name="uo-mobilecanberenamed-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

クライアントが mobile の名前を変更できるという既知の兆候を確認します。

<a name="uo-mobilecanberenamed-引数"></a>
### 引数

- `mobID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

<a name="uo-mobilecanberenamed-戻り値"></a>
### 戻り値

int 1 - ロードされた mobile には属性 IsRenamable があります。 int 0 - 属性が欠落しています。オブジェクトは mobile ではないか、不明または削除されています。これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-mobilecanberenamed-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

<a name="uo-mobilecanberenamed-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-mobilecanberenamed-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="uo-mobilecanberenamed-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- self 引数はその文字を明示的に選択します。状態 - 1/0 のみ。
- これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mobilecanberenamed-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- IsNpc は被写体と未知のオブジェクトを除外します。 target は、変化する lasttarget へのライブ参照ではなく、単一の serial を保存します。
- 結果はフィールド IsRenamable を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mobilecanberenamed-3一時停止前後の状態の比較---スクリプト-クラス"></a>
#### 3。一時停止前後の状態の比較 - スクリプト クラス

**引数と実行の流れ：**

- UO.Wait(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2 つの画像を比較します。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-mobilecanberenamed-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**引数:** `mobID` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](JA-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-notoriety"></a>
## UO.Notoriety

[Українська](UO-Topic-mobiles#uo-notoriety) · [Русский](RU-UO-Topic-mobiles#uo-notoriety) · [English](EN-UO-Topic-mobiles#uo-notoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-notoriety) · [Français](FR-UO-Topic-mobiles#uo-notoriety) · [Italiano](IT-UO-Topic-mobiles#uo-notoriety) · [Español](ES-UO-Topic-mobiles#uo-notoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-notoriety) · [日本語](JA-UO-Topic-mobiles#uo-notoriety) · [한국어](KO-UO-Topic-mobiles#uo-notoriety)

<a name="uo-notoriety-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Notoriety();
```

クライアントモデルからキャラクターの評判を読み取ります。

<a name="uo-notoriety-引数"></a>
### 引数

パラメータはありません。

<a name="uo-notoriety-戻り値"></a>
### 戻り値

int — 0=不明、1=無実、2=味方、3=灰色、4=犯罪者、5=敵、6=殺人者、 7=無敵。これはステータスコードであり、hue、カルマ、名声ではありません。不明な mobile は 0 を与えます。

<a name="uo-notoriety-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-notoriety-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-notoriety-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="uo-notoriety-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。キャラクターの評判は値に保存されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="uo-notoriety-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。キャラクターの評判は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-notoriety-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 比較される変化はキャラクターの評判です。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-notoriety-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](Runtime-Helpers-3.md#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-petscurrent"></a>
## UO.PetsCurrent

[Українська](UO-Topic-mobiles#uo-petscurrent) · [Русский](RU-UO-Topic-mobiles#uo-petscurrent) · [English](EN-UO-Topic-mobiles#uo-petscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-petscurrent) · [Français](FR-UO-Topic-mobiles#uo-petscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-petscurrent) · [Español](ES-UO-Topic-mobiles#uo-petscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petscurrent) · [日本語](JA-UO-Topic-mobiles#uo-petscurrent) · [한국어](KO-UO-Topic-mobiles#uo-petscurrent)

<a name="uo-petscurrent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PetsCurrent();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータス カウンター、つまり占有されているペット コントロール スロットを読み取ります。

<a name="uo-petscurrent-引数"></a>
### 引数

パラメータはありません。

<a name="uo-petscurrent-戻り値"></a>
### 戻り値

int - 占有されているペット コントロール スロット、クライアント モデルの 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-petscurrent-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Followers がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsCurrent/Followers は、ステータス type >= 3 から占有されている制御スロットを報告します。 1 匹のペットが複数のスロットを占有することができます。召喚および飼い慣らされた生き物のルールはサーバーによって設定されます。これは、表示されている mobile の数でも、ID ペットのリストでも、近くにある動物の数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-petscurrent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-petscurrent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="uo-petscurrent-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.PetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petscurrent-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petscurrent-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-petscurrent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-petscurrent-uopetscurrent--uopetscurrent"></a>
#### `UO.PetsCurrent()` — `UO.PetsCurrent()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-eca220c08b7a2a78).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](JA-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-petsmax"></a>
## UO.PetsMax

[Українська](UO-Topic-mobiles#uo-petsmax) · [Русский](RU-UO-Topic-mobiles#uo-petsmax) · [English](EN-UO-Topic-mobiles#uo-petsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-petsmax) · [Français](FR-UO-Topic-mobiles#uo-petsmax) · [Italiano](IT-UO-Topic-mobiles#uo-petsmax) · [Español](ES-UO-Topic-mobiles#uo-petsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petsmax) · [日本語](JA-UO-Topic-mobiles#uo-petsmax) · [한국어](KO-UO-Topic-mobiles#uo-petsmax)

<a name="uo-petsmax-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PetsMax();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータスカウンター、つまりペット制御スロットの最大値を読み取ります。

<a name="uo-petsmax-引数"></a>
### 引数

パラメータはありません。

<a name="uo-petsmax-戻り値"></a>
### 戻り値

int - 最大ペット制御スロット、クライアント モデルでは 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-petsmax-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FollowersMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsMax/FollowersMax は、空きスロットではなく、ステータス type >= 3 からサーバーによって許可される合計スロット制限を報告します。制限を超えるスロットが占有されている可能性があります。空き容量を最大電流とみなして、負の結果を 0 に置き換えます。チームは何も解放せず、何も飼いならさず、何も要求しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-petsmax-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-petsmax-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="uo-petsmax-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petsmax-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petsmax-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-petsmax-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-petsmax-uopetsmax--uopetsmax"></a>
#### `UO.PetsMax()` — `UO.PetsMax()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f40b6fb3331204e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](JA-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rename"></a>
## UO.Rename

[Українська](UO-Topic-mobiles#uo-rename) · [Русский](RU-UO-Topic-mobiles#uo-rename) · [English](EN-UO-Topic-mobiles#uo-rename) · [Deutsch](DE-UO-Topic-mobiles#uo-rename) · [Français](FR-UO-Topic-mobiles#uo-rename) · [Italiano](IT-UO-Topic-mobiles#uo-rename) · [Español](ES-UO-Topic-mobiles#uo-rename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-rename) · [日本語](JA-UO-Topic-mobiles#uo-rename) · [한국어](KO-UO-Topic-mobiles#uo-rename)

<a name="uo-rename-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Rename(object? mobile, object? newName);
```

キャラクター/ペットの名前の変更をリクエストします。

<a name="uo-rename-引数"></a>
### 引数

- `mobile` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `newName` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-rename-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-rename-動作"></a>
### 動作

- serial、新しい名前の順です。ブリッジRenameMobile は、GameActions.Rename(serial、名前) を呼び出します。 API は、CanChangeName をチェックしたり、ローカルの Name 自体を変更したりしません。
- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed をチェックしてください。リクエストは名前が受け入れられることを保証するものではありません。

<a name="uo-rename-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-rename-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-rename-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクター/ペットの名前の変更をリクエストします。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- serial、新しい名前の順です。ブリッジRenameMobile は、GameActions.Rename(serial、名前) を呼び出します。 API は、CanChangeName をチェックしたり、ローカルの Name 自体を変更したりしません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed をチェックしてください。リクエストは名前が受け入れられることを保証するものではありません。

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rename-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-rename-uorenamemobile-newname--uorenameanyany"></a>
#### `UO.Rename(mobile, newName)` — `UO.Rename(Any,Any)`

**引数:** `mobile` (Any), `newName` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#helper-1387a61308ce822c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](JA-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](JA-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-renamemobile"></a>
## UO.RenameMobile

[Українська](UO-Topic-mobiles#uo-renamemobile) · [Русский](RU-UO-Topic-mobiles#uo-renamemobile) · [English](EN-UO-Topic-mobiles#uo-renamemobile) · [Deutsch](DE-UO-Topic-mobiles#uo-renamemobile) · [Français](FR-UO-Topic-mobiles#uo-renamemobile) · [Italiano](IT-UO-Topic-mobiles#uo-renamemobile) · [Español](ES-UO-Topic-mobiles#uo-renamemobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-renamemobile) · [日本語](JA-UO-Topic-mobiles#uo-renamemobile) · [한국어](KO-UO-Topic-mobiles#uo-renamemobile)

<a name="uo-renamemobile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RenameMobile(object? mobID, object? newName);
```

キャラクター/ペットの名前の変更をリクエストします。

<a name="uo-renamemobile-引数"></a>
### 引数

- `mobID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `newName` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-renamemobile-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-renamemobile-動作"></a>
### 動作

- serial、新しい名前の順です。ブリッジRenameMobile は、GameActions.Rename(serial、名前) を呼び出します。 API は、CanChangeName をチェックしたり、ローカルの Name 自体を変更したりしません。
- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed をチェックしてください。リクエストは名前が受け入れられることを保証するものではありません。

<a name="uo-renamemobile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-renamemobile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-renamemobile-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクター/ペットの名前の変更をリクエストします。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- serial、新しい名前の順です。ブリッジRenameMobile は、GameActions.Rename(serial、名前) を呼び出します。 API は、CanChangeName をチェックしたり、ローカルの Name 自体を変更したりしません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed をチェックしてください。リクエストは名前が受け入れられることを保証するものではありません。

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-renamemobile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-renamemobile-uorenamemobilemobid-newname--uorenamemobileanyany"></a>
#### `UO.RenameMobile(mobID, newName)` — `UO.RenameMobile(Any,Any)`

**引数:** `mobID` (Any), `newName` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-06692ce79f3865ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](JA-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
