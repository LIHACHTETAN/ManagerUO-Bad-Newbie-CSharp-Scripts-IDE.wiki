[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

適切な戦闘ターゲットを 1 つ選択し、それを攻撃ハンドラーに渡します。フィルターは受け入れられる文字を制限します。カスタム classMask は、装備とクラスの優先順位、クラス内の最も近い選択肢を設定します。

## 引数

- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `body` - 特定のキャラクターのID や着用している鎧のtype ではなく、キャラクターの身体/NPC のグラフィック。数値、16 進文字列、文字列 "0x0190|0x0191"、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。標準グラフィックボディタイプの表。負の数 (デフォルトでは -1)、0xFFFF、「任意」、空の文字列または空の配列単独 - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `nearest` - true/1 は、デフォルトで最も近い一致する文字を選択します。等しい距離は、より小さい serial によって許可されます。 false/0 は、クライアント リストの順序で最初に一致したオブジェクトを保持し、最も遠いオブジェクトは選択しません。 classMask では、クラスの優先順位が最初に適用され、次にクラス内距離が適用されます。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `classMask` — 同じスクリプト ランタイム内の UO.SetClassMask によって事前定義されたルールの名前。たとえば、「DTMH|hunter|spare」 - 左から右の優先順位。文字列の配列も許可されます。名前は何でもよく、大文字と小文字は重要ではありません。行区切り文字: |、カンマ、または ;。リスト内の不明な名前/空の要素があると、選択全体が選択解除されます: 結果 0、攻撃なし。これは数値ビットマスクではありません。7 は 3 つのクラスを意味しません。引数 -1、「-1」、「any」、「all」、または空の文字列が欠落している場合は、クラス フィルターが個別に無効になります。メイジ/タンク/アーチャーは組み込まれていません。そのようなルールを登録しないと、一致しません。
- `aliveOnly` - true/1 は、IsDead != 0 のモバイルを除外します。 false/0 は、デフォルトではこの条件を追加しません。 HP をゼロと比較せず、死体アイテムを検索せず、ターゲットが召喚後に生き続けることを保証しません。
- `visibleOnly` - true/1 には、ClassicUO の現在の状態に従って IsVisible=1 が必要です。 false/0 は、デフォルトでは条件を追加しません。これはロードされたオブジェクトのクライアントに対する可視性であり、壁/視線のチェックではありません。幾何学的チェックのために、座標を含む別の UO.CheckLOS があります。サーバーは依然としてアクションを拒否する可能性があります。

## 戻り値

int - serial が選択された mobile、または適切なターゲットがない場合、または classMask が無効な場合は 0。これは、1/0 フラグでも、body/type でもなく、距離や攻撃の確認でもありません。敵を確認 != 0;敵 == true は C# では無効です: int は bool と比較できません。 ID がゼロ以外の場合でも、ClassicUO ハンドラーは Innocent 攻撃の確認を示すことができます。サーバーがアクションを拒否する場合があります。

## 動作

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

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 5 つのセル内の最も近い敵: 短い形式 - 直接スクリプト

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

### 2。指定されたボディと同じ高さのみ: クラスなしのすべてのフラグ - スクリプト関数

**引数と実行の流れ：**

- maxZ=0 は厳密な高さの比較に役立ちますが、ステップでターゲットが切断される可能性があります。 visibleOnly は壁をチェックしません。 9 つの引数はすべて署名されています。 ID を返しますが、true ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3。自分の名前、自分の持ち物、攻撃順序 - シナリオクラス

**引数と実行の流れ：**

- DTMH が最初に選択されます。適切なDTMH - ヘビー、次にハンターがない場合のみ。 10 細胞上の DTMH は、2 細胞に負荷がかかるよりも優先されます。順序を逆にするには、classMask の行を変更します。 2 つの DTMH のうち、最も近いものが選択されます。
- Gear は完全に縮小されたユーザー機能 C# であり、別個のコマンド UO ではありません。 Gear(革、譜)の 2 つの配列は、2 つの必要なグループを形成します。革に型を加えることで選択肢が広がります。革製品を2つ着用する必要はありません。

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

### 4。最も近い=false: 最も遠いものではなくリストの最初 - 直接スクリプト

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

### 5。ユーザーグループの並べ替え - スクリプト機能

**引数と実行の流れ：**

- 変更されるのはラベルの順序のみです。新しい衣類テーブルや名前をクライアントに追加する必要はありません。重いものでのフォールバックを防ぐには、それを優先順位から削除します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
