[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

classMask のカスタム機器クラスを作成するか、UO.AttackNearest に置き換えます。 You choose a name and graphic/type things;組み込みの役職は必要ありません。

## 引数

- `name` — あなたの名前を含む空でない文字列 (例: "DTMH"、"my_group"、"archer_with_shield")。大文字と小文字は重要ではありません。端の周囲のスペースは削除されます。 | 、;禁止: これらは優先順位の区切り文字です。 any/all/-1 は、フィルターを無効にするために予約されています。
- `required` — 1 つの type、代替グループのフラット配列または必須グループの配列。各グループは type またはフラット アレイです。各グループから少なくとも 1 つは必要です。空の必須グループは許可されません。各 type は、int/数値/16 進文字列 1..65534 です。グループの配列よりも深いネストは受け入れられません。これらは graphic のものであり、serial や body のキャラクターではありません。
- `forbidden` — オプションの type または不正な型のフラット配列。デフォルトでは、禁止されている項目はありません。空の配列も許可されます。そのようなアイテムを着用している場合はルールに適合しません。同じ境界線 1..65534; -1/いずれもここでは受け入れられません。必須グループに代わるすべての選択肢を完全に禁止することは不可能です。

## 戻り値

int 1 - ルールがチェックされ、記録されました。無効なタイプ/名前/空の必須グループ/不一致によりスクリプト エラーが発生しますが、これは try/CATCH; によって捕捉できます。以前のルールが残ります。 serial や見つかった文字は返さず、攻撃も開始しません。

## 動作

- この名前はカスタム ラベルであり、サーバーの職業ではありません。ルールには、DTMH、my_group、またはその他の単語を付けることができます。エンジンはキャラクター名によってサーバー上のスキル/クラスを決定しません。
- 必須では、1 つの type またはフラット アレイはリストの少なくとも 1 つを意味します。グループの配列は、各グループから少なくとも 1 つのものが必要であることを意味します。たとえば、[革、杖] には革と杖が必要です。これは代替案のセットであり、リストされているワードローブ全体を着用する必要があるわけではありません。
- 禁止されたアイテムを着用した場合、たとえ必須条件が満たされていたとしても、そのキャラクターはこのルールから除外されます。レザーと禁止されているチェーンはレザーのルールを満たしません。他のルールも引き続きテストされます。
- バックパック 21 を除く、レイヤー 1..24 に着用されている積載アイテムのみがカウントされます。バックパック/チェスト、マウント25、雑誌26..28、バンク29の中身は衣類とみなされません。 graphic/type を比較します。 serial、名前、およびhue はここでは使用されません。
- 適切な機器がロードされていないと、リストは一致しません。サーバーが機器をまだ送信していない場合、ローカル データに禁止項目が存在しないことは、サーバー上に禁止項目が存在しないことを証明するものではありません。クライアントは隠されたデータを推測しません。
- ルールは、その関数とインクルードを含む 1 つのランタイム スクリプトに属します。他の独立した起動には転送されず、プロファイルにも保存されません。再起動する場合は、一般的な設定手順などで再定義してください。 SetClassMask を繰り返すと、新しいデータが完全に検証された後にのみ、ルールが同じ名前で置き換えられます。
- 配列は登録時にコピーされます。元の配列を変更しても、SetClassMask を繰り返すというルールは変わりません。複数の一致ルールは、classMask の名前の順序によって解決されます。標準的なサーバー服装テーブルはありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 DTMH: チェーンなしの自分のスキン - 直接スクリプト

**引数と実行の流れ：**

- DTMH - あなたの名前だけ。 myLeather/forbiddenChain の値は例です。サーバーの実際の graphic に置き換えるか補足してください。フラットリストとは、完全なセットではなく、OR を意味します。

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。あなたの名前、持ち物、攻撃の順序 - スクリプトの機能

**引数と実行の流れ：**

- DTMH が最初に選択されます。適切なDTMH - ヘビー、次にハンターがない場合のみ。 10 細胞上の DTMH は、2 細胞に負荷がかかるよりも優先されます。順序を逆にするには、classMask の行を変更します。 2 つの DTMH のうち、最も近いものが選択されます。
- Gear は完全に縮小されたユーザー機能 C# であり、別個のコマンド UO ではありません。 Gear(革、譜)の 2 つの配列は、2 つの必要なグループを形成します。革に型を加えることで選択肢が広がります。革製品を2つ着用する必要はありません。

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
```

### 3。変数宣言による必要な型の完全なセット - スクリプト クラス

**引数と実行の流れ：**

- 変数 required[1] を宣言すると、インデックス 0 と 1 を持つ 2 つの要素が作成されます。 2 つのネストされたグループには胴体と武器が必要です。平ら [torsoType,weaponType] は胴体または武器を意味します。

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。次の攻撃の前にルールで服を着替える - 直接スクリプト

**引数と実行の流れ：**

- 再登録すると、ルールのコピーが置き換えられます。古い名前がそのまま残るため、優先行を書き換える必要はありません。

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
