# UO コマンド 2

<a name="entry-api-uo-attack"></a>

[Українська](UO-Commands-02#entry-api-uo-attack) · [Русский](RU-UO-Commands-02#entry-api-uo-attack) · [English](EN-UO-Commands-01#entry-api-uo-attack) · [Deutsch](DE-UO-Commands-01#entry-api-uo-attack) · [Français](FR-UO-Commands-01#entry-api-uo-attack) · [Italiano](IT-UO-Commands-01#entry-api-uo-attack) · [Español](ES-UO-Commands-01#entry-api-uo-attack) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attack) · [日本語](JA-UO-Commands-02#entry-api-uo-attack) · [한국어](KO-UO-Commands-01#entry-api-uo-attack)

<a name="entry-api-uo-attack-uoattack"></a>
## UO.Attack

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-attack-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Attack(object? objID);
```

攻撃リクエストを特定の serial に送信します。ターゲットがユーザーによってすでに選択されているか、別のチームによって見つかっている場合に適しています。ここでは、服装/距離による独立した検索はありません。

<a name="entry-api-uo-attack-引数"></a>
### 引数

- `objID` — シリアル mobile: int、10 進数/16 進数の文字列、または解決可能なオブジェクト名 (たとえば、lasttarget または名前 AddObject)。 graphic/type やクラス名ではありません。必須の引数。 0 は戦いを止める命令ではありません。 ID を持たないターゲットを選択するには、検索またはゲーム ターゲットを使用します。

<a name="entry-api-uo-attack-戻り値"></a>
### 戻り値

void - 値がありません。 var result=UO.Attack(...) ではなく、UO.Attack(enemy) を別の行に記述します。通話を終了しても、ヒット、損傷、サーバーの受け入れは確認されません。

<a name="entry-api-uo-attack-動作"></a>
### 動作

- チャレンジ自体は、死亡、遠隔、self、味方、空のserial、またはアイテムをノックバックしません。選択したターゲットを確認します。できればGetMobiles/FindManからmobileを濾過​​します。
- スクリプトの要求は GUI の犯罪行為確認ダイアログを開きません。LastAttack/NewTargetSystemSerial を更新して攻撃要求を送り、受理と結果はサーバーが判断します。手動の GUI 攻撃では設定された確認を維持します。
- このコマンドは WarMode を有効にせず、マウスのダブルクリック、経路の計算、繰り返し攻撃するループの開始も行いません。戦闘モードとその後の戦闘の処理はサーバーに依存します。
- オブジェクト名が不明な文字列の場合、解決エラーが発生する可能性があります。 Exists のテストはオブジェクトの存在を証明しますが、それが mobile であることは証明しません。 GetMobilesは携帯電話から与えられます。

<a name="entry-api-uo-attack-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-attack-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Attack");
UO.Attack(UO.LastTarget());
```

<a name="entry-api-uo-attack-1チェック後に最後に選択されたライブターゲットを攻撃します---直接スクリプト"></a>
#### 1。チェック後に最後に選択されたライブターゲットを攻撃します - 直接スクリプト

**引数と実行の流れ：**

- lasttarget はアイテムまたはフレンドリーなキャラクターです。許可リストではこれらのケースは除外されます。 Attack は最大 1 回呼び出されます。

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-2まず敵を見つけて高度が利用可能になったら攻撃---スクリプト機能"></a>
#### 2。まず敵を見つけて、高度が利用可能になったら攻撃 - スクリプト機能

**引数と実行の流れ：**

- FindMan は serial を返し、攻撃しません。 FindMan には aliveOnly がないため、IsDead チェックは別途追加されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-3個別のジオメトリ-チェックを使用した最も近いターゲット---シナリオ-クラス"></a>
#### 3。個別のジオメトリ チェックを使用した最も近いターゲット - シナリオ クラス

**引数と実行の流れ：**

- GetMobiles はすでに最も近い = true に順序付けされています。最初のターゲットの前に壁がある場合は、次のターゲットがチェックされます。 visibleOnly の存在自体が CheckLOS に代わるものではありません。サーバーの検証は異なる場合があります。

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attack-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-attack-uoattackobjid--uoattackany"></a>
#### `UO.Attack(objID)` — `UO.Attack(Any)`

**引数:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-2a86e37d17bcb40f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](JA-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackinteger"></a>
#### `UO.Attack(objID)` — `UO.Attack(Integer)`

**引数:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](JA-Runtime-Helpers-9#helper-92d9eb895bcff1af).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](JA-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackstring"></a>
#### `UO.Attack(objID)` — `UO.Attack(String)`

**引数:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](JA-Runtime-Helpers-D#helper-d4ce478e011542e0).
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](JA-Runtime-Helpers-9#helper-92d9eb895bcff1af): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-attacknearest"></a>

[Українська](UO-Commands-02#entry-api-uo-attacknearest) · [Русский](RU-UO-Commands-02#entry-api-uo-attacknearest) · [English](EN-UO-Commands-01#entry-api-uo-attacknearest) · [Deutsch](DE-UO-Commands-02#entry-api-uo-attacknearest) · [Français](FR-UO-Commands-02#entry-api-uo-attacknearest) · [Italiano](IT-UO-Commands-02#entry-api-uo-attacknearest) · [Español](ES-UO-Commands-02#entry-api-uo-attacknearest) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attacknearest) · [日本語](JA-UO-Commands-02#entry-api-uo-attacknearest) · [한국어](KO-UO-Commands-02#entry-api-uo-attacknearest)

<a name="entry-api-uo-attacknearest-uoattacknearest"></a>
## UO.AttackNearest

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-attacknearest-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.AttackNearest(object? notoriety);
int UO.AttackNearest(object? notoriety, object? distance);
int UO.AttackNearest(object? notoriety, object? distance, object? body);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly, object? visibleOnly);
```

適切な戦闘ターゲットを 1 つ選択し、それを攻撃ハンドラーに渡します。フィルターは受け入れられる文字を制限します。カスタム classMask は、装備とクラスの優先順位、クラス内の最も近い選択肢を設定します。

<a name="entry-api-uo-attacknearest-引数"></a>
### 引数

- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `body` - 特定のキャラクターのID や着用している鎧のtype ではなく、キャラクターの身体/NPC のグラフィック。数値、16 進文字列、文字列 "0x0190|0x0191"、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。標準グラフィックボディタイプの表。負の数 (デフォルトでは -1)、0xFFFF、「任意」、空の文字列または空の配列単独 - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `nearest` - true/1 は、デフォルトで最も近い一致する文字を選択します。等しい距離は、より小さい serial によって許可されます。 false/0 は、クライアント リストの順序で最初に一致したオブジェクトを保持し、最も遠いオブジェクトは選択しません。 classMask では、クラスの優先順位が最初に適用され、次にクラス内距離が適用されます。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `classMask` — 同じスクリプト ランタイム内の UO.SetClassMask によって事前定義されたルールの名前。たとえば、「DTMH|hunter|spare」 - 左から右の優先順位。文字列の配列も許可されます。名前は何でもよく、大文字と小文字は重要ではありません。行区切り文字: |、カンマ、または ;。リスト内の不明な名前/空の要素があると、選択全体が選択解除されます: 結果 0、攻撃なし。これは数値ビットマスクではありません。7 は 3 つのクラスを意味しません。引数 -1、「-1」、「any」、「all」、または空の文字列が欠落している場合は、クラス フィルターが個別に無効になります。メイジ/タンク/アーチャーは組み込まれていません。そのようなルールを登録しないと、一致しません。
- `aliveOnly` - true/1 は、IsDead != 0 のモバイルを除外します。 false/0 は、デフォルトではこの条件を追加しません。 HP をゼロと比較せず、死体アイテムを検索せず、ターゲットが召喚後に生き続けることを保証しません。
- `visibleOnly` - true/1 には、ClassicUO の現在の状態に従って IsVisible=1 が必要です。 false/0 は、デフォルトでは条件を追加しません。これはロードされたオブジェクトのクライアントに対する可視性であり、壁/視線のチェックではありません。幾何学的チェックのために、座標を含む別の UO.CheckLOS があります。サーバーは依然としてアクションを拒否する可能性があります。

<a name="entry-api-uo-attacknearest-戻り値"></a>
### 戻り値

int - serial が選択された mobile、または適切なターゲットがない場合、または classMask が無効な場合は 0。これは、1/0 フラグでも、body/type でもなく、距離や攻撃の確認でもありません。敵を確認 != 0;敵 == true は C# では無効です: int は bool と比較できません。 ID がゼロ以外の場合でも、ClassicUO ハンドラーは Innocent 攻撃の確認を示すことができます。サーバーがアクションを拒否する場合があります。

<a name="entry-api-uo-attacknearest-動作"></a>
### 動作

- ローカル検索: ダウンロード済みのモバイルのみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナやアイテムはモバイルではありません。
- 条件は同時に適用されます (AND)。 body/悪評内の有効な代替案は、OR を通じて結合されます。 FindItem、FindCount、GetFoundItems の検索は変わりません。
- body/notoriety では、有効な番号を持つマスクはこれらを使用します: "any|5" は依然として 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。制限がない場合は、-1 を個別に渡します。このルールを classMask に適用しないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 を渡すことは、フラグ、false および 0 と同様に同等です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。明確な true/false を使用します。
- この名前はカスタム ラベルであり、サーバーの職業ではありません。ルールには、DTMH、my_group、またはその他の単語を付けることができます。エンジンはキャラクター名によってサーバー上のスキル/クラスを決定しません。
- 必須では、1 つの type またはフラット アレイはリストの少なくとも 1 つを意味します。グループの配列は、各グループから少なくとも 1 つのものが必要であることを意味します。たとえば、[革、杖] には革と杖が必要です。これは代替案のセットであり、リストされているワードローブ全体を着用する必要があるわけではありません。
- 禁止されたアイテムを着用した場合、たとえ必須条件が満たされていたとしても、そのキャラクターはこのルールから除外されます。レザーと禁止されているチェーンはレザーのルールを満たしません。他のルールも引き続きテストされます。
- バックパック 21 を除く、レイヤー 1..24 に着用されている積載アイテムのみがカウントされます。バックパック/チェスト、マウント25、雑誌26..28、バンク29の中身は衣類とみなされません。 graphic/type を比較します。 serial、名前、およびhue はここでは使用されません。
- 適切な機器がロードされていないと、リストは一致しません。サーバーが機器をまだ送信していない場合、ローカル データに禁止項目が存在しないことは、サーバー上に禁止項目が存在しないことを証明するものではありません。クライアントは隠されたデータを推測しません。
- ルールは、その関数とインクルードを含む 1 つのランタイム スクリプトに属します。他の独立した起動には転送されず、プロファイルにも保存されません。再起動する場合は、一般的な設定手順などで再定義してください。 SetClassMask を繰り返すと、新しいデータが完全に検証された後にのみ、ルールが同じ名前で置き換えられます。
- 配列は登録時にコピーされます。元の配列を変更しても、SetClassMask を繰り返すというルールは変わりません。複数の一致ルールは、classMask の名前の順序によって解決されます。標準的なサーバー服装テーブルはありません。
- 1..9 位置引数がサポートされています。尾部は省略できます。 classMask を設定するには、最初の 6 つの引数を渡す必要があります。各位置の意味を確認するには、名前付き var を使用します。
- ターゲットを 1 つ選択し、攻撃を 1 回送信します。これは自動戦闘サイクルではありません。 classMask がないと、装備フィルターとアイテムの読み取りは実行されません。
- 最初に一般的なフィルター、次に左から右の優先順位、次に最も近いフィルターです。最も近い=false はクラスの優先順位を保持しますが、最初に一致したクラス内では、クライアントのリストの最初の mobile が選択されます。
- 名前/タイトル内の部分文字列を検索するという古い試みは、機器ルールに置き換えられました。このようなスクリプトを明示的な SetClassMask に移動します。キャラクターの名前は、彼を特定のクラスとして識別しなくなりました。

<a name="entry-api-uo-attacknearest-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-attacknearest-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.AttackNearest(5, 5);
UO.Print("AttackNearest: " + Convert.ToString(result));
```

<a name="entry-api-uo-attacknearest-1-5-つのセル内の最も近い敵-短い形式---直接スクリプト"></a>
#### 1。 5 つのセル内の最も近い敵: 短い形式 - 直接スクリプト

**引数と実行の流れ：**

- body=-1、maxZ=FindVertical()、最も近い=true、color=-1、classMaskは無効、aliveOnly=false、visibleOnly=false。死亡者を確実に除外するには、以下の完全なフォームを使用してください。

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-2指定されたボディと同じ高さのみ-クラスなしのすべてのフラグ---スクリプト関数"></a>
#### 2。指定されたボディと同じ高さのみ: クラスなしのすべてのフラグ - スクリプト関数

**引数と実行の流れ：**

- maxZ=0 は厳密な高さの比較に役立ちますが、ステップでターゲットが切断される可能性があります。 visibleOnly は壁をチェックしません。 9 つの引数はすべて署名されています。 ID を返しますが、true ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-3自分の名前自分の持ち物攻撃順序---シナリオクラス"></a>
#### 3。自分の名前、自分の持ち物、攻撃順序 - シナリオクラス

**引数と実行の流れ：**

- DTMH が最初に選択されます。適切なDTMH - ヘビー、次にハンターがない場合のみ。 10 細胞上の DTMH は、2 細胞に負荷がかかるよりも優先されます。順序を逆にするには、classMask の行を変更します。 2 つの DTMH のうち、最も近いものが選択されます。
- Gear は完全に縮小されたユーザー機能 C# であり、別個のコマンド UO ではありません。 Gear(革、譜)の 2 つの配列は、2 つの必要なグループを形成します。革に型を加えることで選択肢が広がります。革製品を2つ着用する必要はありません。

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-attacknearest-4最も近いfalse-最も遠いものではなくリストの最初---直接スクリプト"></a>
#### 4。最も近い=false: 最も遠いものではなくリストの最初 - 直接スクリプト

**引数と実行の流れ：**

- 10 は半径、4 は許容差 Z で、フラグ無効化色の後の1 とclassMask の両方です。ワールド更新間のクライアント リストの順序は保証されません。予測可能な近接性を得るには、true を使用します。

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-5ユーザーグループの並べ替え---スクリプト機能"></a>
#### 5。ユーザーグループの並べ替え - スクリプト機能

**引数と実行の流れ：**

- 変更されるのはラベルの順序のみです。新しい衣類テーブルや名前をクライアントに追加する必要はありません。重いものでのフォールバックを防ぐには、それを優先順位から削除します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attacknearest-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety--uoattacknearestany"></a>
#### `UO.AttackNearest(notoriety)` — `UO.AttackNearest(Any)`

**引数:** `notoriety` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance--uoattacknearestanyany"></a>
#### `UO.AttackNearest(notoriety, distance)` — `UO.AttackNearest(Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body--uoattacknearestanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body)` — `UO.AttackNearest(Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz--uoattacknearestanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ)` — `UO.AttackNearest(Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest--uoattacknearestanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest)` — `UO.AttackNearest(Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color--uoattacknearestanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask--uoattacknearestanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly--uoattacknearestanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly-visibleonly--uoattacknearestanyanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](JA-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](JA-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autobuy"></a>

<a name="entry-api-uo-autobuy-uo-autobuy"></a>
<a name="entry-api-uo-autobuy-uoautobuy"></a>
## UO.AutoBuy

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autobuy)

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="entry-api-uo-autobuy-c-シグネチャ"></a>
### C# シグネチャ

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autobuy-用途"></a>
### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

<a name="entry-api-uo-autobuy-パラメーター"></a>
### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。

<a name="entry-api-uo-autobuy-戻り値"></a>
### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

<a name="entry-api-uo-autobuy-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-autobuy-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autobuy-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

<a name="entry-api-uo-autobuy-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuy 0x0E21 -1 10
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)


<a name="entry-api-uo-autobuydelay"></a>

<a name="entry-api-uo-autobuydelay-uo-autobuydelay"></a>
<a name="entry-api-uo-autobuydelay-uoautobuydelay"></a>
## UO.AutoBuyDelay

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autobuydelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-signatures"></a>
<a name="entry-api-uo-autobuydelay-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-purpose"></a>
<a name="entry-api-uo-autobuydelay-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動購入の遅延.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-parameters"></a>
<a name="entry-api-uo-autobuydelay-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 自動購入の遅延. ミリ秒. 値は 0…65535 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-returns"></a>
<a name="entry-api-uo-autobuydelay-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-ownership"></a>
<a name="entry-api-uo-autobuydelay-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-behavior"></a>
<a name="entry-api-uo-autobuydelay-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-examples"></a>
<a name="entry-api-uo-autobuydelay-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-chat"></a>
<a name="entry-api-uo-autobuydelay-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-related"></a>
<a name="entry-api-uo-autobuydelay-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyenabled"></a>

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled"></a>
<a name="entry-api-uo-autobuyenabled-uoautobuyenabled"></a>
## UO.AutoBuyEnabled

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autobuyenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-signatures"></a>
<a name="entry-api-uo-autobuyenabled-c-シグネチャ"></a>
### C# シグネチャ

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-purpose"></a>
<a name="entry-api-uo-autobuyenabled-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動購入.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-parameters"></a>
<a name="entry-api-uo-autobuyenabled-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-returns"></a>
<a name="entry-api-uo-autobuyenabled-戻り値"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-ownership"></a>
<a name="entry-api-uo-autobuyenabled-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-behavior"></a>
<a name="entry-api-uo-autobuyenabled-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-examples"></a>
<a name="entry-api-uo-autobuyenabled-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-chat"></a>
<a name="entry-api-uo-autobuyenabled-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-related"></a>
<a name="entry-api-uo-autobuyenabled-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyex"></a>

<a name="entry-api-uo-autobuyex-uo-autobuyex"></a>
<a name="entry-api-uo-autobuyex-uoautobuyex"></a>
## UO.AutoBuyEx

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autobuyex)

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="entry-api-uo-autobuyex-c-シグネチャ"></a>
### C# シグネチャ

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

<a name="entry-api-uo-autobuyex-用途"></a>
### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

<a name="entry-api-uo-autobuyex-パラメーター"></a>
### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。
- `maxPrice` / `price` — 販売リストの最大単価。0 は無制限。戦利品取得では使いません。
- `name` — 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。

<a name="entry-api-uo-autobuyex-戻り値"></a>
### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

<a name="entry-api-uo-autobuyex-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-autobuyex-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autobuyex-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

<a name="entry-api-uo-autobuyex-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)


<a name="entry-api-uo-autobuylists"></a>

<a name="entry-api-uo-autobuylists-uo-autobuylists"></a>
<a name="entry-api-uo-autobuylists-uoautobuylists"></a>
## UO.AutoBuyLists

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autobuylists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="entry-api-uo-autobuylists-uo-autobuylists-signatures"></a>
<a name="entry-api-uo-autobuylists-c-シグネチャ"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-purpose"></a>
<a name="entry-api-uo-autobuylists-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 購入ルールのリスト.

<a name="entry-api-uo-autobuylists-uo-autobuylists-parameters"></a>
<a name="entry-api-uo-autobuylists-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autobuylists-uo-autobuylists-returns"></a>
<a name="entry-api-uo-autobuylists-戻り値"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autobuylists-uo-autobuylists-ownership"></a>
<a name="entry-api-uo-autobuylists-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autobuylists-uo-autobuylists-behavior"></a>
<a name="entry-api-uo-autobuylists-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="entry-api-uo-autobuylists-uo-autobuylists-fields"></a>
<a name="entry-api-uo-autobuylists-要素のフィールド"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="entry-api-uo-autobuylists-uo-autobuylists-examples"></a>
<a name="entry-api-uo-autobuylists-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-chat"></a>
<a name="entry-api-uo-autobuylists-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-related"></a>
<a name="entry-api-uo-autobuylists-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autobuyrules"></a>

<a name="entry-api-uo-autobuyrules-uo-autobuyrules"></a>
<a name="entry-api-uo-autobuyrules-uoautobuyrules"></a>
## UO.AutoBuyRules

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autobuyrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-signatures"></a>
<a name="entry-api-uo-autobuyrules-c-シグネチャ"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-purpose"></a>
<a name="entry-api-uo-autobuyrules-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 購入ルール.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-parameters"></a>
<a name="entry-api-uo-autobuyrules-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-returns"></a>
<a name="entry-api-uo-autobuyrules-戻り値"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-ownership"></a>
<a name="entry-api-uo-autobuyrules-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-behavior"></a>
<a name="entry-api-uo-autobuyrules-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-fields"></a>
<a name="entry-api-uo-autobuyrules-要素のフィールド"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Graphic` / `graphic` | `ushort` | 正確なアイテム graphic/type、0…65535。serial ではありません。 |
| `Hue` / `hue` | `ushort` | AnyHue=false の場合の正確な色、0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true はすべての色を許可します。 |
| `Amount` / `amount` | `ushort` | 0 は利用できるスタック全体、他の値は数量制限です。販売リストでは1つの提示内で同じルールに一致する行を合計します。 |
| `MaxPrice` / `max_price` | `uint` | 販売リストの最大単価。0 は無制限。戦利品取得では使いません。 |
| `MatchName` / `match_name` | `string` | 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。 |
| `Enabled` / `enabled` | `bool` | true かつ所属リストも Enabled=true の場合にだけ適用します。 |


<a name="entry-api-uo-autobuyrules-uo-autobuyrules-examples"></a>
<a name="entry-api-uo-autobuyrules-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-chat"></a>
<a name="entry-api-uo-autobuyrules-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-related"></a>
<a name="entry-api-uo-autobuyrules-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autoclosedoordelayms"></a>

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms"></a>
<a name="entry-api-uo-autoclosedoordelayms-uoautoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autoclosedoordelayms)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-signatures"></a>
<a name="entry-api-uo-autoclosedoordelayms-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-purpose"></a>
<a name="entry-api-uo-autoclosedoordelayms-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 扉を閉じるまでの遅延.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-parameters"></a>
<a name="entry-api-uo-autoclosedoordelayms-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 扉を閉じるまでの遅延. ミリ秒. 値は 0…5000 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-returns"></a>
<a name="entry-api-uo-autoclosedoordelayms-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `0`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-ownership"></a>
<a name="entry-api-uo-autoclosedoordelayms-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-behavior"></a>
<a name="entry-api-uo-autoclosedoordelayms-実際の動作"></a>
### 実際の動作

コントローラーは通過した扉と所有者の設定を記録します。到達できる位置から、開いていると確認できた扉だけを閉じます。Stop は保留動作を取り消します。遅延はサーバー規則を変えません。

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-examples"></a>
<a name="entry-api-uo-autoclosedoordelayms-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-chat"></a>
<a name="entry-api-uo-autoclosedoordelayms-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-related"></a>
<a name="entry-api-uo-autoclosedoordelayms-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoCloseDoors](JA-UO-Topic-gameplay-settings#uo-autoclosedoors)


<a name="entry-api-uo-autoclosedoors"></a>

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors"></a>
<a name="entry-api-uo-autoclosedoors-uoautoclosedoors"></a>
## UO.AutoCloseDoors

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autoclosedoors)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-signatures"></a>
<a name="entry-api-uo-autoclosedoors-c-シグネチャ"></a>
### C# シグネチャ

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-purpose"></a>
<a name="entry-api-uo-autoclosedoors-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 通過後に扉を閉じる設定.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-parameters"></a>
<a name="entry-api-uo-autoclosedoors-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-returns"></a>
<a name="entry-api-uo-autoclosedoors-戻り値"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-ownership"></a>
<a name="entry-api-uo-autoclosedoors-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-behavior"></a>
<a name="entry-api-uo-autoclosedoors-実際の動作"></a>
### 実際の動作

コントローラーは通過した扉と所有者の設定を記録します。到達できる位置から、開いていると確認できた扉だけを閉じます。Stop は保留動作を取り消します。遅延はサーバー規則を変えません。

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-examples"></a>
<a name="entry-api-uo-autoclosedoors-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-chat"></a>
<a name="entry-api-uo-autoclosedoors-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-related"></a>
<a name="entry-api-uo-autoclosedoors-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)


<a name="entry-api-uo-autolootbagserial"></a>

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial"></a>
<a name="entry-api-uo-autolootbagserial-uoautolootbagserial"></a>
## UO.AutoLootBagSerial

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootbagserial)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-signatures"></a>
<a name="entry-api-uo-autolootbagserial-c-シグネチャ"></a>
### C# シグネチャ

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-purpose"></a>
<a name="entry-api-uo-autolootbagserial-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品の格納バッグ.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-parameters"></a>
<a name="entry-api-uo-autolootbagserial-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `uint` | 読み込まれたコンテナの serial。`0` は現在のバックパックです。不明または不適切なバッグを指定しても利用可能にはなりません。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-returns"></a>
<a name="entry-api-uo-autolootbagserial-戻り値"></a>
### 戻り値

`uint` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `0`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-ownership"></a>
<a name="entry-api-uo-autolootbagserial-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-behavior"></a>
<a name="entry-api-uo-autolootbagserial-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-examples"></a>
<a name="entry-api-uo-autolootbagserial-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-chat"></a>
<a name="entry-api-uo-autolootbagserial-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-related"></a>
<a name="entry-api-uo-autolootbagserial-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootdelay"></a>

<a name="entry-api-uo-autolootdelay-uo-autolootdelay"></a>
<a name="entry-api-uo-autolootdelay-uoautolootdelay"></a>
## UO.AutoLootDelay

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootdelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-signatures"></a>
<a name="entry-api-uo-autolootdelay-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-purpose"></a>
<a name="entry-api-uo-autolootdelay-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品取得の遅延.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-parameters"></a>
<a name="entry-api-uo-autolootdelay-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 戦利品取得の遅延. ミリ秒. 値は 0…10000 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-returns"></a>
<a name="entry-api-uo-autolootdelay-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `600`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-ownership"></a>
<a name="entry-api-uo-autolootdelay-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-behavior"></a>
<a name="entry-api-uo-autolootdelay-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-examples"></a>
<a name="entry-api-uo-autolootdelay-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-chat"></a>
<a name="entry-api-uo-autolootdelay-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-related"></a>
<a name="entry-api-uo-autolootdelay-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootenabled"></a>

<a name="entry-api-uo-autolootenabled-uo-autolootenabled"></a>
<a name="entry-api-uo-autolootenabled-uoautolootenabled"></a>
## UO.AutoLootEnabled

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-signatures"></a>
<a name="entry-api-uo-autolootenabled-c-シグネチャ"></a>
### C# シグネチャ

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-purpose"></a>
<a name="entry-api-uo-autolootenabled-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品の自動取得.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-parameters"></a>
<a name="entry-api-uo-autolootenabled-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-returns"></a>
<a name="entry-api-uo-autolootenabled-戻り値"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-ownership"></a>
<a name="entry-api-uo-autolootenabled-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-behavior"></a>
<a name="entry-api-uo-autolootenabled-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-examples"></a>
<a name="entry-api-uo-autolootenabled-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-chat"></a>
<a name="entry-api-uo-autolootenabled-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-related"></a>
<a name="entry-api-uo-autolootenabled-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootfromground"></a>

<a name="entry-api-uo-autolootfromground-uo-autolootfromground"></a>
<a name="entry-api-uo-autolootfromground-uoautolootfromground"></a>
## UO.AutoLootFromGround

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootfromground)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-signatures"></a>
<a name="entry-api-uo-autolootfromground-c-シグネチャ"></a>
### C# シグネチャ

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-purpose"></a>
<a name="entry-api-uo-autolootfromground-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 地面からの取得.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-parameters"></a>
<a name="entry-api-uo-autolootfromground-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-returns"></a>
<a name="entry-api-uo-autolootfromground-戻り値"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-ownership"></a>
<a name="entry-api-uo-autolootfromground-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-behavior"></a>
<a name="entry-api-uo-autolootfromground-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-examples"></a>
<a name="entry-api-uo-autolootfromground-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-chat"></a>
<a name="entry-api-uo-autolootfromground-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-related"></a>
<a name="entry-api-uo-autolootfromground-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootlists"></a>

<a name="entry-api-uo-autolootlists-uo-autolootlists"></a>
<a name="entry-api-uo-autolootlists-uoautolootlists"></a>
## UO.AutoLootLists

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootlists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="entry-api-uo-autolootlists-uo-autolootlists-signatures"></a>
<a name="entry-api-uo-autolootlists-c-シグネチャ"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-purpose"></a>
<a name="entry-api-uo-autolootlists-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルールのリスト.

<a name="entry-api-uo-autolootlists-uo-autolootlists-parameters"></a>
<a name="entry-api-uo-autolootlists-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootlists-uo-autolootlists-returns"></a>
<a name="entry-api-uo-autolootlists-戻り値"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autolootlists-uo-autolootlists-ownership"></a>
<a name="entry-api-uo-autolootlists-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootlists-uo-autolootlists-behavior"></a>
<a name="entry-api-uo-autolootlists-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="entry-api-uo-autolootlists-uo-autolootlists-fields"></a>
<a name="entry-api-uo-autolootlists-要素のフィールド"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="entry-api-uo-autolootlists-uo-autolootlists-examples"></a>
<a name="entry-api-uo-autolootlists-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-chat"></a>
<a name="entry-api-uo-autolootlists-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-related"></a>
<a name="entry-api-uo-autolootlists-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrange"></a>

<a name="entry-api-uo-autolootrange-uo-autolootrange"></a>
<a name="entry-api-uo-autolootrange-uoautolootrange"></a>
## UO.AutoLootRange

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootrange)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="entry-api-uo-autolootrange-uo-autolootrange-signatures"></a>
<a name="entry-api-uo-autolootrange-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-purpose"></a>
<a name="entry-api-uo-autolootrange-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 取得半径.

<a name="entry-api-uo-autolootrange-uo-autolootrange-parameters"></a>
<a name="entry-api-uo-autolootrange-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 取得半径. ワールドのタイル. 値は 0…30 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootrange-uo-autolootrange-returns"></a>
<a name="entry-api-uo-autolootrange-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `2`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-ownership"></a>
<a name="entry-api-uo-autolootrange-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootrange-uo-autolootrange-behavior"></a>
<a name="entry-api-uo-autolootrange-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-examples"></a>
<a name="entry-api-uo-autolootrange-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-chat"></a>
<a name="entry-api-uo-autolootrange-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-related"></a>
<a name="entry-api-uo-autolootrange-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrules"></a>

<a name="entry-api-uo-autolootrules-uo-autolootrules"></a>
<a name="entry-api-uo-autolootrules-uoautolootrules"></a>
## UO.AutoLootRules

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autolootrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="entry-api-uo-autolootrules-uo-autolootrules-signatures"></a>
<a name="entry-api-uo-autolootrules-c-シグネチャ"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-purpose"></a>
<a name="entry-api-uo-autolootrules-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルール.

<a name="entry-api-uo-autolootrules-uo-autolootrules-parameters"></a>
<a name="entry-api-uo-autolootrules-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autolootrules-uo-autolootrules-returns"></a>
<a name="entry-api-uo-autolootrules-戻り値"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="entry-api-uo-autolootrules-uo-autolootrules-ownership"></a>
<a name="entry-api-uo-autolootrules-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autolootrules-uo-autolootrules-behavior"></a>
<a name="entry-api-uo-autolootrules-実際の動作"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="entry-api-uo-autolootrules-uo-autolootrules-fields"></a>
<a name="entry-api-uo-autolootrules-要素のフィールド"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Graphic` / `graphic` | `ushort` | 正確なアイテム graphic/type、0…65535。serial ではありません。 |
| `Hue` / `hue` | `ushort` | AnyHue=false の場合の正確な色、0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true はすべての色を許可します。 |
| `Amount` / `amount` | `ushort` | 0 は利用できるスタック全体、他の値は数量制限です。販売リストでは1つの提示内で同じルールに一致する行を合計します。 |
| `MaxPrice` / `max_price` | `uint` | 販売リストの最大単価。0 は無制限。戦利品取得では使いません。 |
| `MatchName` / `match_name` | `string` | 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。 |
| `Enabled` / `enabled` | `bool` | true かつ所属リストも Enabled=true の場合にだけ適用します。 |


<a name="entry-api-uo-autolootrules-uo-autolootrules-examples"></a>
<a name="entry-api-uo-autolootrules-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-chat"></a>
<a name="entry-api-uo-autolootrules-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-related"></a>
<a name="entry-api-uo-autolootrules-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-automenu"></a>

[Українська](UO-Commands-02#entry-api-uo-automenu) · [Русский](RU-UO-Commands-02#entry-api-uo-automenu) · [English](EN-UO-Commands-02#entry-api-uo-automenu) · [Deutsch](DE-UO-Commands-02#entry-api-uo-automenu) · [Français](FR-UO-Commands-02#entry-api-uo-automenu) · [Italiano](IT-UO-Commands-02#entry-api-uo-automenu) · [Español](ES-UO-Commands-02#entry-api-uo-automenu) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-automenu) · [日本語](JA-UO-Commands-02#entry-api-uo-automenu) · [한국어](KO-UO-Commands-02#entry-api-uo-automenu)

<a name="entry-api-uo-automenu-uoautomenu"></a>
## UO.AutoMenu

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-automenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

更新時に、タイトルが `prompt` を含む開いたメニューと、文字列が `choice` を含む項目を大文字と小文字を区別せずに探します。所有者が有効な間、または明示的な取り消しまで繰り返し応答できます。

<a name="entry-api-uo-automenu-引数"></a>
### 引数

- `prompt` — サーバーメニュータイトルの部分文字列。
- `choice` — メニュー項目署名の部分文字列。

<a name="entry-api-uo-automenu-戻り値"></a>
### 戻り値

`void`。この呼び出しではフックが登録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。

<a name="entry-api-uo-automenu-動作"></a>
### 動作

- 更新時に、タイトルが `prompt` を含む開いたメニューと、文字列が `choice` を含む項目を大文字と小文字を区別せずに探します。所有者が有効な間、または明示的な取り消しまで繰り返し応答できます。


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-automenu-メニュー自動応答の有効期間"></a>
### メニュー自動応答の有効期間

スクリプトが作成した規則は、その実行と現在の名前付きバックグラウンド処理の呼び出しに属します。所有者が停止、正常終了、または未処理例外で終了すると、その規則は自動的に無効になります。

`UO.WaitMenu` の各規則は選択成功後に消費されます。`UO.AutoMenu` と 2 引数の `UO.VendorMenu` は、所有者が有効な間だけ繰り返し応答できます。「永続」は、この有効期間内で繰り返せることを意味します。

バックグラウンド処理を停止しても、メイン処理、他のスクリプト、手動のコンソール設定の規則は残ります。`UO.CancelMenu()` は従来どおり、このクライアントの全自動応答を明示的に消去します。所有者の後始末として `finally` に追加しないでください。

`UO.MenuHookPresent()` は期限切れの登録を除去し、このクライアントに任意の所有者の有効な規則があれば `1`、なければ `0` を返します。

規則を登録する例では `UO.Wait(10000)` により、10 秒の待機中も所有者を有効に保ちます。この呼び出し自体はメニューを開きません。その間に適切なゲーム内オブジェクトを開いてください。所有者の終了時に、未使用の規則も無効になります。

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-automenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-automenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
// メニューの待機中も所有者を有効に保ちます。
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-1-素材の選択というタイトルのメニューが表示されるまで待ち銅というテキストの項目を選択します---直接スクリプト"></a>
#### 1。 「素材の選択」というタイトルのメニューが表示されるまで待ち、「銅」というテキストの項目を選択します。 - 直接スクリプト

**引数と実行の流れ：**

- 「素材の選択」というタイトルのメニューが表示されるまで待ち、「銅」というテキストの項目を選択します。

```csharp
UO.AutoMenu("Choose material", "Copper");
// メニューの待機中も所有者を有効に保ちます。
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-2部分文字列は大文字と小文字を区別せずに比較されますフックはその後に一致するメニューにも影響します---スクリプト機能"></a>
#### 2。部分文字列は大文字と小文字を区別せずに比較されます。フックは、その後に一致するメニューにも影響します。 - スクリプト機能

**引数と実行の流れ：**

- 部分文字列は大文字と小文字を区別せずに比較されます。フックは、その後に一致するメニューにも影響します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    // メニューの待機中も所有者を有効に保ちます。
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-automenu-3-規則はこの実行に属する--シナリオクラス"></a>
#### 3. 規則はこの実行に属する — シナリオクラス

**引数と実行の流れ：**

- 所有者が終了すると、この規則は自動的に無効になります。他の所有者の規則は有効なままです。
- メニューが表示される前に、他のスクリプト アクションを実行できます。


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
        UO.AutoMenu("Choose material", "Iron");
        // メニューの待機中も所有者を有効に保ちます。
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-automenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**引数:** `prompt` (Any), `choice` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b5a1aaeac4db1917).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](JA-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autonavigatearoundobstacles"></a>

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-uoautonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autonavigatearoundobstacles)

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-signatures"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-c-シグネチャ"></a>
### C# シグネチャ

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-purpose"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — Step コマンドの障害物回避.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-parameters"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-returns"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-戻り値"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-ownership"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-behavior"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-実際の動作"></a>
### 実際の動作

Step は実行ごとの範囲を制限した回避プランナーを使います。探索は小分けで実行し、予算 0 では迂回を探しません。先読み 0 でも次のタイルは確認します。MoveTo 経路は独自の明示引数を持ちます。

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-examples"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-chat"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-related"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-autosell"></a>

<a name="entry-api-uo-autosell-uo-autosell"></a>
<a name="entry-api-uo-autosell-uoautosell"></a>
## UO.AutoSell

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autosell)

[Українська](UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="entry-api-uo-autosell-c-シグネチャ"></a>
### C# シグネチャ

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autosell-用途"></a>
### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

<a name="entry-api-uo-autosell-パラメーター"></a>
### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。

<a name="entry-api-uo-autosell-戻り値"></a>
### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

<a name="entry-api-uo-autosell-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-autosell-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autosell-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

<a name="entry-api-uo-autosell-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSell 0x0F51 -1 3
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)


<a name="entry-api-uo-autoselldelay"></a>

<a name="entry-api-uo-autoselldelay-uo-autoselldelay"></a>
<a name="entry-api-uo-autoselldelay-uoautoselldelay"></a>
## UO.AutoSellDelay

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autoselldelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-signatures"></a>
<a name="entry-api-uo-autoselldelay-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-purpose"></a>
<a name="entry-api-uo-autoselldelay-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動売却の遅延.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-parameters"></a>
<a name="entry-api-uo-autoselldelay-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 自動売却の遅延. ミリ秒. 値は 0…65535 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-returns"></a>
<a name="entry-api-uo-autoselldelay-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-ownership"></a>
<a name="entry-api-uo-autoselldelay-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-behavior"></a>
<a name="entry-api-uo-autoselldelay-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-examples"></a>
<a name="entry-api-uo-autoselldelay-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-chat"></a>
<a name="entry-api-uo-autoselldelay-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-related"></a>
<a name="entry-api-uo-autoselldelay-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellenabled"></a>

<a name="entry-api-uo-autosellenabled-uo-autosellenabled"></a>
<a name="entry-api-uo-autosellenabled-uoautosellenabled"></a>
## UO.AutoSellEnabled

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autosellenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-signatures"></a>
<a name="entry-api-uo-autosellenabled-c-シグネチャ"></a>
### C# シグネチャ

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-purpose"></a>
<a name="entry-api-uo-autosellenabled-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動売却.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-parameters"></a>
<a name="entry-api-uo-autosellenabled-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-returns"></a>
<a name="entry-api-uo-autosellenabled-戻り値"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-ownership"></a>
<a name="entry-api-uo-autosellenabled-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-behavior"></a>
<a name="entry-api-uo-autosellenabled-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-examples"></a>
<a name="entry-api-uo-autosellenabled-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-chat"></a>
<a name="entry-api-uo-autosellenabled-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-related"></a>
<a name="entry-api-uo-autosellenabled-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoselllists"></a>

<a name="entry-api-uo-autoselllists-uo-autoselllists"></a>
<a name="entry-api-uo-autoselllists-uoautoselllists"></a>
## UO.AutoSellLists

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autoselllists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="entry-api-uo-autoselllists-uo-autoselllists-signatures"></a>
<a name="entry-api-uo-autoselllists-c-シグネチャ"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-purpose"></a>
<a name="entry-api-uo-autoselllists-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 売却ルールのリスト.

<a name="entry-api-uo-autoselllists-uo-autoselllists-parameters"></a>
<a name="entry-api-uo-autoselllists-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autoselllists-uo-autoselllists-returns"></a>
<a name="entry-api-uo-autoselllists-戻り値"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autoselllists-uo-autoselllists-ownership"></a>
<a name="entry-api-uo-autoselllists-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autoselllists-uo-autoselllists-behavior"></a>
<a name="entry-api-uo-autoselllists-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="entry-api-uo-autoselllists-uo-autoselllists-fields"></a>
<a name="entry-api-uo-autoselllists-要素のフィールド"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="entry-api-uo-autoselllists-uo-autoselllists-examples"></a>
<a name="entry-api-uo-autoselllists-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-chat"></a>
<a name="entry-api-uo-autoselllists-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-related"></a>
<a name="entry-api-uo-autoselllists-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellrules"></a>

<a name="entry-api-uo-autosellrules-uo-autosellrules"></a>
<a name="entry-api-uo-autosellrules-uoautosellrules"></a>
## UO.AutoSellRules

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autosellrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="entry-api-uo-autosellrules-uo-autosellrules-signatures"></a>
<a name="entry-api-uo-autosellrules-c-シグネチャ"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-purpose"></a>
<a name="entry-api-uo-autosellrules-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 売却ルール.

<a name="entry-api-uo-autosellrules-uo-autosellrules-parameters"></a>
<a name="entry-api-uo-autosellrules-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autosellrules-uo-autosellrules-returns"></a>
<a name="entry-api-uo-autosellrules-戻り値"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="entry-api-uo-autosellrules-uo-autosellrules-ownership"></a>
<a name="entry-api-uo-autosellrules-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autosellrules-uo-autosellrules-behavior"></a>
<a name="entry-api-uo-autosellrules-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="entry-api-uo-autosellrules-uo-autosellrules-fields"></a>
<a name="entry-api-uo-autosellrules-要素のフィールド"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Graphic` / `graphic` | `ushort` | 正確なアイテム graphic/type、0…65535。serial ではありません。 |
| `Hue` / `hue` | `ushort` | AnyHue=false の場合の正確な色、0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true はすべての色を許可します。 |
| `Amount` / `amount` | `ushort` | 0 は利用できるスタック全体、他の値は数量制限です。販売リストでは1つの提示内で同じルールに一致する行を合計します。 |
| `MaxPrice` / `max_price` | `uint` | 販売リストの最大単価。0 は無制限。戦利品取得では使いません。 |
| `MatchName` / `match_name` | `string` | 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。 |
| `Enabled` / `enabled` | `bool` | true かつ所属リストも Enabled=true の場合にだけ適用します。 |


<a name="entry-api-uo-autosellrules-uo-autosellrules-examples"></a>
<a name="entry-api-uo-autosellrules-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-chat"></a>
<a name="entry-api-uo-autosellrules-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-related"></a>
<a name="entry-api-uo-autosellrules-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoloadfile"></a>

<a name="entry-api-uo-autoloadfile-uo-autoloadfile"></a>
<a name="entry-api-uo-autoloadfile-uoautoloadfile"></a>
## UO.AutoloadFile

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-autoloadfile)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-signatures"></a>
<a name="entry-api-uo-autoloadfile-c-シグネチャ"></a>
### C# シグネチャ

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-purpose"></a>
<a name="entry-api-uo-autoloadfile-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 起動ファイルの選択.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-parameters"></a>
<a name="entry-api-uo-autoloadfile-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `path` | `string` | 現在のセッションの Autoload フォルダーに存在する、対応形式のファイル名。管理機能の既存セレクターで検証・保存します。選択しても実行や再起動はしません。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-returns"></a>
<a name="entry-api-uo-autoloadfile-戻り値"></a>
### 戻り値

`string` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `"autoload.csx"`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-ownership"></a>
<a name="entry-api-uo-autoloadfile-有効範囲"></a>
### 有効範囲

現在のキャラクター／セッションで共有するホスト設定です。実行ごとの設定に対する明示的な例外であり、スクリプトとチャットは同じ検証済みホスト設定を変更します。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-behavior"></a>
<a name="entry-api-uo-autoloadfile-実際の動作"></a>
### 実際の動作

管理機能の Autoload 名前空間に存在する `.csx`、`.cs`、`.csproj`、`.cse`、`.dll`、`.exe` に対応します。選択は起動設定を保存するだけで実行中のスクリプトは再起動しません。ファイルがなければエラーです。

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-examples"></a>
<a name="entry-api-uo-autoloadfile-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-chat"></a>
<a name="entry-api-uo-autoloadfile-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-related"></a>
<a name="entry-api-uo-autoloadfile-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)


<a name="entry-api-uo-backpack"></a>

[Українська](UO-Commands-03#entry-api-uo-backpack) · [Русский](RU-UO-Commands-03#entry-api-uo-backpack) · [English](EN-UO-Commands-02#entry-api-uo-backpack) · [Deutsch](DE-UO-Commands-02#entry-api-uo-backpack) · [Français](FR-UO-Commands-02#entry-api-uo-backpack) · [Italiano](IT-UO-Commands-02#entry-api-uo-backpack) · [Español](ES-UO-Commands-02#entry-api-uo-backpack) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-backpack) · [日本語](JA-UO-Commands-02#entry-api-uo-backpack) · [한국어](KO-UO-Commands-02#entry-api-uo-backpack)

<a name="entry-api-uo-backpack-uobackpack"></a>
## UO.Backpack

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-backpack-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Backpack();
```

現在のキャラクターが装備しているバックパックの ID を返します。

<a name="entry-api-uo-backpack-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-backpack-戻り値"></a>
### 戻り値

int - serial/ID、graphic/type、レイヤー、項目数、bool ではありません。 0 - 現在のオブジェクトはありません。すべての 32 ビット serial が保存されます。 == true や > 0 ではなく、!= 0 を確認してください。保存された結果自体は更新されません。現在のプレーヤーのレイヤーBackpackで削除されていないアイテムを検索します。プレイヤーがいない/破壊された、バックパックやバッグが取り外されていない - 0。内容ではなくコンテナを返します。新しいバッグは作成しません。

<a name="entry-api-uo-backpack-動作"></a>
### 動作

- パラメータはありません。ゲーム ストリームの Invoke を介してローカル データを読み取ります。スクリプトをキャンセルすると、そのスレッドの待機が中断されます。パッケージを送信せず、コンテナ/ターゲットを開けず、アイテムを転送しません。
- 括弧のない組み込みの self/backpack は、スクリプト変数によってオーバーライドされない限り、再度読み取られます。文字列名は受信コマンドによって処理されます。持ち運び先の「self」はバックパックを意味し、UO.Self()はキャラクターのserialを返します。 ID コンテナーの場合は、明示的に UO.Backpack() を使用します。
- World.Clear はプレーヤーを削除します。その後の読み取り値は 0 となります。ワールドに入るか、装備しているバッグを変更すると、IDが変化します。個々の読み取りはアトミックではありません。ゼロ以外の ID は、接続、サーバーの解像度、コンテンツの読み込みを証明しません。

<a name="entry-api-uo-backpack-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-backpack-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="entry-api-uo-backpack-1読み取りと出力-id---直接スクリプト"></a>
#### 1。読み取りと出力 ID - 直接スクリプト

**引数と実行の流れ：**

- id には 1 回の呼び出しの結果が格納されます。 HEX はログ用に serial をフォーマットします。この例では何も選択または使用していません。

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-backpack-2変更の検出-id---スクリプト関数"></a>
#### 2。変更の検出 ID - スクリプト関数

**引数と実行の流れ：**

- before/afterは250ms間隔で読み込まれます。 UO.Wait は例としてのみ追加されました。等しいとは、最終的な ID が同一であることを意味します。中間の変更が見逃される可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-backpack-3フル機能-isownserial---スクリプトクラス"></a>
#### 3。フル機能 IsOwnSerial - スクリプトクラス

**引数と実行の流れ：**

- 候補者 - ID LastTarget が保存されました。 IsOwnSerial(候補)は 1 つの serial を受け取り、bool: true を現在の非ゼロの自身の ID に対して、それ以外の場合は false を返します。関数定義は完全に示されています。目標は変わりません。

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-backpack-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a66c65e9431dafe7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](JA-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bandageself"></a>

[Українська](UO-Commands-03#entry-api-uo-bandageself) · [Русский](RU-UO-Commands-03#entry-api-uo-bandageself) · [English](EN-UO-Commands-02#entry-api-uo-bandageself) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bandageself) · [Français](FR-UO-Commands-02#entry-api-uo-bandageself) · [Italiano](IT-UO-Commands-02#entry-api-uo-bandageself) · [Español](ES-UO-Commands-02#entry-api-uo-bandageself) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) · [日本語](JA-UO-Commands-02#entry-api-uo-bandageself) · [한국어](KO-UO-Commands-02#entry-api-uo-bandageself)

<a name="entry-api-uo-bandageself-uobandageself"></a>
## UO.BandageSelf

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-bandageself-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.BandageSelf();
```

キャラクターをUO.Wait-ターゲットとして配置し、バックパックから選択したタイプ`0x0E21`の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。

<a name="entry-api-uo-bandageself-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-bandageself-戻り値"></a>
### 戻り値

`void`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。

<a name="entry-api-uo-bandageself-動作"></a>
### 動作

- ランタイムはターゲット `Self` を設定し、バックパックからタイプ `0x0E21` と任意の hue に最もよく一致するアイテムを検索し、それを使用します。包帯が見つからない場合、検索によってシステム ログに報告されます。検索結果は呼び出し元のスクリプトに返されません。治療の可能性と結果はキャラクターのサーバー状態に依存します。

<a name="entry-api-uo-bandageself-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-bandageself-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-1バックパックに入っている包帯を自分自身に一度使用してください---直接スクリプト"></a>
#### 1。バックパックに入っている包帯を自分自身に一度使用してください。 - 直接スクリプト

**引数と実行の流れ：**

- バックパックに入っている包帯を自分自身に一度使用してください。

```csharp
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-2まず接続を確認してからアクションをディスパッチします呼び出しは治療の終了を待ちません---スクリプト機能"></a>
#### 2。まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。 - スクリプト機能

**引数と実行の流れ：**

- まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bandageself-3この手順では包帯の使用のみが報告されており治療の成功については報告されていません---スクリプトクラス"></a>
#### 3。この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。 - スクリプトクラス

**引数と実行の流れ：**

- この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bandageself-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](JA-Runtime-Helpers-2#helper-257a7a7130e3fa8e).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](JA-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](JA-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookcleartext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookcleartext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookcleartext) · [English](EN-UO-Commands-02#entry-api-uo-bookcleartext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookcleartext) · [Français](FR-UO-Commands-02#entry-api-uo-bookcleartext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookcleartext) · [Español](ES-UO-Commands-02#entry-api-uo-bookcleartext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookcleartext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookcleartext)

<a name="entry-api-uo-bookcleartext-uobookcleartext"></a>
## UO.BookClearText

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-bookcleartext-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.BookClearText();
```

開いている編集可能なブックのすべてのページからテキストを削除し、タイトルと著者を保持します。

<a name="entry-api-uo-bookcleartext-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-bookcleartext-戻り値"></a>
### 戻り値

void - 値なし。これは書き込みリクエストであり、true/false やサーバーの確認ではありません。サーバーにより編集が禁止されている場合があります。

<a name="entry-api-uo-bookcleartext-動作"></a>
### 動作

- まず、ゲームアクションを使用して目的の本を開きます。コマンドは最後に開いたブックを使用します: ID ブックは受け入れられません。複数の本をお持ちの場合は、正しいものを選択してください。 Get は、すでにロードされているページを読み取りますが、それ自体は不足しているページを要求しません。
- マネージャーでは、本の内容がセッションに保存されており、グラフィックなしで利用できます。ゲーム ウィンドウを閉じるとブックとドラフトが保存され、再度開くと復元されます。ワークブック自体を閉じると、開いているワークブックからそのワークブックが削除されます。接続を切断すると、サーバーの予約がリセットされます。
- 変更は、編集中の書籍にのみ適用できます。無効なページや長すぎるテキストは拒否されます。 BookSetText は最初の送信前にすべてのページをチェックします。遅延ページの誤りによって部分的な書き込みが行われることはありません。
- BookClearText は各ページに空のテキストを送信します。これにより、本の以前のテキストが破壊されます。編集したコピーに使用します。タイトルも作者もそのままです。

<a name="entry-api-uo-bookcleartext-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-bookcleartext-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-1直接適用---直接スクリプト"></a>
#### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-2練習シナリオ---シナリオ機能"></a>
#### 2。練習シナリオ - シナリオ機能

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="entry-api-uo-bookcleartext-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookcleartext-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](JA-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookgetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookgetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookgetpagetext)

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetext"></a>
## UO.BookGetPageText

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-bookgetpagetext-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.BookGetPageText(object? page);
```

最後に開いた本の 1 ページのテキストを読みます。

<a name="entry-api-uo-bookgetpagetext-引数"></a>
### 引数

- `page` — serial 本ではなく、1 のページ番号。上限は、サーバーによって報告されるページ数です。

<a name="entry-api-uo-bookgetpagetext-戻り値"></a>
### 戻り値

string — 末尾に空行を含まない、改行文字で区切られたページ行。ワークブックが開いていない場合、ページがまだ受信されていない場合、または数値が正しくない場合にも、空の文字列が返されます。これは、ページが存在すること、またはページが書き込み可能であることを示すものではありません。

<a name="entry-api-uo-bookgetpagetext-動作"></a>
### 動作

- まず、ゲームアクションを使用して目的の本を開きます。コマンドは最後に開いたブックを使用します: ID ブックは受け入れられません。複数の本をお持ちの場合は、正しいものを選択してください。 Get は、すでにロードされているページを読み取りますが、それ自体は不足しているページを要求しません。
- マネージャーでは、本の内容がセッションに保存されており、グラフィックなしで利用できます。ゲーム ウィンドウを閉じるとブックとドラフトが保存され、再度開くと復元されます。ワークブック自体を閉じると、開いているワークブックからそのワークブックが削除されます。接続を切断すると、サーバーの予約がリセットされます。
- 変更は、編集中の書籍にのみ適用できます。無効なページや長すぎるテキストは拒否されます。 BookSetText は最初の送信前にすべてのページをチェックします。遅延ページの誤りによって部分的な書き込みが行われることはありません。

<a name="entry-api-uo-bookgetpagetext-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-bookgetpagetext-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-bookgetpagetext-1直接適用---直接スクリプト"></a>
#### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-2練習シナリオ---シナリオ機能"></a>
#### 2。練習シナリオ - シナリオ機能

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookgetpagetext-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**引数:** `page` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](JA-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetheader"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetheader) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetheader) · [English](EN-UO-Commands-02#entry-api-uo-booksetheader) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetheader) · [Français](FR-UO-Commands-02#entry-api-uo-booksetheader) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetheader) · [Español](ES-UO-Commands-02#entry-api-uo-booksetheader) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetheader) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetheader)

<a name="entry-api-uo-booksetheader-uobooksetheader"></a>
## UO.BookSetHeader

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-booksetheader-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.BookSetHeader(object? title, object? author);
```

開いている編集可能なブックのタイトルと著者を指定します。

<a name="entry-api-uo-booksetheader-引数"></a>
### 引数

- `title` — タイトル;グラフィックエディターとコマンドは、最初の 47 文字を保存します。
- `author` — Author;最初の 29 文字が保存されます。

<a name="entry-api-uo-booksetheader-戻り値"></a>
### 戻り値

void - 値なし。これは書き込みリクエストであり、true/false やサーバーの確認ではありません。サーバーにより編集が禁止されている場合があります。

<a name="entry-api-uo-booksetheader-動作"></a>
### 動作

- まず、ゲームアクションを使用して目的の本を開きます。コマンドは最後に開いたブックを使用します: ID ブックは受け入れられません。複数の本をお持ちの場合は、正しいものを選択してください。 Get は、すでにロードされているページを読み取りますが、それ自体は不足しているページを要求しません。
- マネージャーでは、本の内容がセッションに保存されており、グラフィックなしで利用できます。ゲーム ウィンドウを閉じるとブックとドラフトが保存され、再度開くと復元されます。ワークブック自体を閉じると、開いているワークブックからそのワークブックが削除されます。接続を切断すると、サーバーの予約がリセットされます。
- 変更は、編集中の書籍にのみ適用できます。無効なページや長すぎるテキストは拒否されます。 BookSetText は最初の送信前にすべてのページをチェックします。遅延ページの誤りによって部分的な書き込みが行われることはありません。

<a name="entry-api-uo-booksetheader-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-booksetheader-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-1直接適用---直接スクリプト"></a>
#### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-2練習シナリオ---シナリオ機能"></a>
#### 2。練習シナリオ - シナリオ機能

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="entry-api-uo-booksetheader-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。
- 補助関数はそのまま与えられます。 true は、ローカルのチェックと呼び出しのみを実行することを意味します。サーバーによる録音の確認は返されません。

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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetheader-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**引数:** `title` (Any), `author` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](JA-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-booksetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-booksetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetpagetext)

<a name="entry-api-uo-booksetpagetext-uobooksetpagetext"></a>
## UO.BookSetPageText

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-booksetpagetext-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.BookSetPageText(object? page, object? text);
```

開いている編集可能なブックの 1 ページのテキストを置き換えます。

<a name="entry-api-uo-booksetpagetext-引数"></a>
### 引数

- `page` — serial 本ではなく、1 のページ番号。上限は、サーバーによって報告されるページ数です。
- `text` — テキスト。行は Chr(10) ​​で区切られています。 Chr(13)が削除されました。 1 ページあたり最大 10 行、1 行あたり最大 53 文字。ヌル文字は禁止されています。

<a name="entry-api-uo-booksetpagetext-戻り値"></a>
### 戻り値

void - 値なし。これは書き込みリクエストであり、true/false やサーバーの確認ではありません。サーバーにより編集が禁止されている場合があります。

<a name="entry-api-uo-booksetpagetext-動作"></a>
### 動作

- まず、ゲームアクションを使用して目的の本を開きます。コマンドは最後に開いたブックを使用します: ID ブックは受け入れられません。複数の本をお持ちの場合は、正しいものを選択してください。 Get は、すでにロードされているページを読み取りますが、それ自体は不足しているページを要求しません。
- マネージャーでは、本の内容がセッションに保存されており、グラフィックなしで利用できます。ゲーム ウィンドウを閉じるとブックとドラフトが保存され、再度開くと復元されます。ワークブック自体を閉じると、開いているワークブックからそのワークブックが削除されます。接続を切断すると、サーバーの予約がリセットされます。
- 変更は、編集中の書籍にのみ適用できます。無効なページや長すぎるテキストは拒否されます。 BookSetText は最初の送信前にすべてのページをチェックします。遅延ページの誤りによって部分的な書き込みが行われることはありません。

<a name="entry-api-uo-booksetpagetext-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-booksetpagetext-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-1直接適用---直接スクリプト"></a>
#### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-2練習シナリオ---シナリオ機能"></a>
#### 2。練習シナリオ - シナリオ機能

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksetpagetext-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。
- 補助関数はそのまま与えられます。 true は、ローカルのチェックと呼び出しのみを実行することを意味します。サーバーによる録音の確認は返されません。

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetpagetext-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**引数:** `page` (Any), `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](JA-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


