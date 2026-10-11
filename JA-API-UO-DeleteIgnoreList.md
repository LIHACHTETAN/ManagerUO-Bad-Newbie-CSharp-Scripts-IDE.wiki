[Українська](API-UO-DeleteIgnoreList) · [Русский](RU-API-UO-DeleteIgnoreList) · [English](EN-API-UO-DeleteIgnoreList) · [Deutsch](DE-API-UO-DeleteIgnoreList) · [Français](FR-API-UO-DeleteIgnoreList) · [Italiano](IT-API-UO-DeleteIgnoreList) · [Español](ES-API-UO-DeleteIgnoreList) · [繁體中文](ZH-TW-API-UO-DeleteIgnoreList) · [日本語](JA-API-UO-DeleteIgnoreList) · [한국어](KO-API-UO-DeleteIgnoreList)

# UO.DeleteIgnoreList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

名前付きフィルター全体、またはそのフィルター内で選択されたルールを削除します。他の例外を除いて、特定の type または hue を検索に戻す必要がある場合に使用します。

## 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。
- `type` - アイテムのグラフィック/type または body mobile。たとえば、0x0EED は金、0x0191 は女性の人体です。数値または数値文字列 ("0x0EED"、"3821"); -1/その他のネガティブ/0xFFFF - 任意のtype。 65535 より大きい値は許可されません。複数の type の場合は、複数のルールを追加します。転送されない場合は、リスト全体を削除します。色なしで渡された場合、すべてのルールはまさにこれ type になります。
- `color` - 色相: 0 - 無色のみ、0x0044 - 正確な色の例。陰性または 0xFFFF - 任意。 65535 より大きい値は許可されません。 [追加] のデフォルトは 1 です。 1 つのルール内の Type と hue は AND 条件で接続されます。異なるルール - または。削除する場合は、正確なルール マスクを設定します。 -1 は、すべての個別の色ではなく、「任意の色」ルールを削除します。

## 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

## 動作

- 数字 3821 と文字列 "0x0EED" は 1 つの type を表します。存在しないルールを削除しても何も変わりません。選択したリストの名前は、リスト自体が削除されても保持されます。それは空になります。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。セット全体を削除 - 直接スクリプト

**引数と実行の流れ：**

- 一時的にのみ削除されます。他のリストとIgnore(serial)は保持されます。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

### 2。 1 つの type のすべての色付けを許可 - スクリプト関数

**引数と実行の流れ：**

- 両方のローブ ルールは削除されましたが、ゴールド ルールは残ります。別のタイプの一般ルール -1,type-any が追加された場合、それ自体は削除されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

### 3。正確なカラールールのみを削除 - スクリプトクラス

**引数と実行の流れ：**

- 68 = 0x0044: 数字の形式は同じです。染色されていないローブは引き続き除外されます。この type に hue=-1 を伴うルールがある場合、引き続き色 68 が除外されます。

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```
