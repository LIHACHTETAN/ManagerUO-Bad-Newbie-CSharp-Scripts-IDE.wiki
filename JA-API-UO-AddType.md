[Українська](API-UO-AddType) · [Русский](RU-API-UO-AddType) · [English](EN-API-UO-AddType) · [Deutsch](DE-API-UO-AddType) · [Français](FR-API-UO-AddType) · [Italiano](IT-API-UO-AddType) · [Español](ES-API-UO-AddType) · [繁體中文](ZH-TW-API-UO-AddType) · [日本語](JA-API-UO-AddType) · [한국어](KO-API-UO-AddType)

# UO.AddType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

アイテムまたは本体グラフィック タイプ mobile のフレンドリ名を保存します。たとえば、UO.AddType("bandage", 0x0E21) の後には、各行で数値 type を繰り返さなくても、「bandage」という名前で包帯を検索または使用できます。これは、名前 → グラフィック マッピングを設定することであり、項目を作成したり、特定の ID を記憶したりするものではありません。

## 引数

- `name` - 引用符で囲まれた必須の文字列 - タイプ名。エッジ スペースは削除されます。大文字と小文字は重要ではありません。「包帯」と「包帯」は 1 つのエントリです。空の文字列、数値名、任意の単語、文字 |および制御文字は禁止されています。これはパラメータ値であり、新しい変数や UO コマンドではありません。後続の呼び出しにも引用符が必要です。
- `type` - オプションの int 0..65535: 0x0E21 や 3617 などのグラフィック/type。 10 進数/16 進数の文字列、またはすでに保存されている型の名前を使用できます。後者は現在の番号をコピーしますが、名前間の接続は作成されません。 0x40001001 形式の ID、負の数、分数、不明な名前は受け入れられません。引数がない場合は、選択カーソルが表示されます。コンテナ内を含むロードされた項目をクリックするか、mobile をクリックします。選択したオブジェクトのグラフィックが保存されます。地面や静止タイルには適しません。

## 戻り値

void - 戻り値はありません。 var result = を指定せず、true/1 との比較もせずに、別の行に記述します。このコマンドは、選択された type、serial、または成功フラグを返しません。マウスでキャンセルすると、古いエントリが保持されます。以前に名前がなかった場合は、未定義のままになります。スクリプトの次の行は通常のキャンセルの後に実行されるため、ユーザーが確実に新しい項目を選択したと仮定してアクションを自動的にトリガーしないでください。

## 動作

- AddType(name, type) の形式は、カーソルやネットワーク アクションを使用せずに、番号を即座に保存します。同じ名前の繰り返しにより、そのタイプが置き換えられます。値が間違っていても、前のエントリは破壊されません。フォーム AddType(名前) は選択を待っています。 Esc キー、カーソルを別のアクションに置き換えるキー、または不適切なターゲットを使用すると、エントリは変更されないままになります。スクリプトを強制的に停止すると、待機が中断され、それに属するカーソルのみが解放されます。
- 型名は AddObject とは別に保持されます。同じ単語が FindType では type を、UseObject では serial を表す可能性があります。 AddType("供給", 0x0E21) は、それ自体では UseObject("供給") を有効にしません。特定の項目については、AddObject/GetSerial を使用します。アイテムファミリー - AddType とパラメータ type の場合。
- 名前はパラメータ type FindType (すべての形式)、FindTypeEx、FindTypesArrayEx、FindList、FindNotoriety、GetWorldItems、UseType、UseFromGround、Count、 CountGround、CountEx、EquipT、WaitTargetType、WaitTargetGround、WaitTargetObjectType。 GetMobiles/FindAnyType/WaitTarget タイプのマスクでは、 | を使用して名前を組み合わせることができます。または配列。悪名に関するルールは別のままです。 human/near という単語とその他の FindMobile フィルターは上書きされません。
- グラフィックのみが保存され、色、数量、コンテナ、アイテム名、レイヤー、プロパティは保存されません。同じ種類の異なる色の 2 つのアイテムを検索するには、別の色が必要です。このエントリは、アイテムが現在存在すること、利用可能であること、またはサーバーがアクションを許可することを確認するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。見つかった金の山を 1 つ増やす - 直接スクリプト

**引数と実行の流れ：**

- gold_stack - 名前; 0x0EED – Graphic gold. FindType: -1 - 任意の色、ground - 地球、2 - 検索範囲。文字列 serial または空の文字列が返されます。
- MoveItem は、見つかった serial、スタック全体の 0、および宛先として backpack を受け取ります。これは 1 つのスタックであり、半径内のすべてのスタックではありません。転送の可用性と実際の結果はサーバーによって異なります。型定義自体は何も持ちません。

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。健康状態が低い場合にのみ包帯を使用する - スクリプト機能

**引数と実行の流れ：**

- 文字列番号 0x0E21 は int グラフィックとして保存されます。 Life/MaxHP HP 文字を比較します。 FindType はナップザック内の任意の色を再帰的に検索します。距離の -1 は標準の検索動作を使用します。
- selfは適用目的、FindTypeの後の包帯はserialの変数です。ターゲットのキューはアイテムを使用する前に準備されます。スクリプトは使用状況を送信しますが、処理がすでに完了していることを表明しません。処理タイマー/ルールはサーバーによって異なります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。ツールをマウスに割り当て、別のプロシージャとして適用します - スクリプト クラス

**引数と実行の流れ：**

- Main には名前のみが含まれるため、カーソルが開きます。 ID や色ではなく、ツールのタイプが保存されます。 UseSavedTool は通常のスタンドアロン プロシージャ C# であり、組み込みコマンドではありません。
- UseType はバックパック内の任意の色の保存済みタイプのインスタンスを検索し、それを使用します。欠落している場合は、int serial または 0 を返します。名前が定義されていない場合、それは 0 の結果ではなく、引数エラーです。割り当て解除後、Main は UseSavedTool を呼び出しません。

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
