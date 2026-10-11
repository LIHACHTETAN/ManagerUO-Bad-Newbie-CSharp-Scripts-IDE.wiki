[Українська](API-UO-GumpAutoRadiobutton) · [Русский](RU-API-UO-GumpAutoRadiobutton) · [English](EN-API-UO-GumpAutoRadiobutton) · [Deutsch](DE-API-UO-GumpAutoRadiobutton) · [Français](FR-API-UO-GumpAutoRadiobutton) · [Italiano](IT-API-UO-GumpAutoRadiobutton) · [Español](ES-API-UO-GumpAutoRadiobutton) · [繁體中文](ZH-TW-API-UO-GumpAutoRadiobutton) · [日本語](JA-API-UO-GumpAutoRadiobutton) · [한국어](KO-API-UO-GumpAutoRadiobutton)

# UO.GumpAutoRadiobutton

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GumpAutoRadiobutton(object? arg0, object? arg1);
```

最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。

## 引数

- `RadiobuttonID` - int - 対応するタイプの要素の正確な ID。これはインデックスでも、GumpID でも、serial ウィンドウでもありません。 0 は、最初の要素を置換しない、通常の ID です。
- `Value` - int - 1 有効、0 無効。ゼロ以外の数値には次のものも含まれます。 0/1 が推奨されます。ラジオ ボタンを選択すると、そのグループの隣接するラジオ ボタンの選択が解除されます。

## 戻り値

void - 何も返しません。成功も、新しい値も、サーバーの確認も返しません。

## 動作

- 最初に現在のインターフェイス順序で既存のウィンドウをチェックし、次に新規または更新されたサーバー レイアウトをチェックします。タイプと ID が最初に一致したときに 1 回発火します。特定のウィンドウの場合は、インデックスを指定して NumGump* を使用します。
- すべての保留中のフィールドは、自動ボタン応答の前に適用されます。 1 つのスクリプト内の同じタイプの繰り返しと ID は、まだ実行されていない値を置き換えます。制限 — 1024 保留中のクライアント フィールド。それを超えるとスクリプト エラーが発生します。
- プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前を含む Terminate をキャンセルすると、待機が解消されます。 TerminateAllは、手続き完了後に残ったものも含めて全て削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。即時入力 - 直接スクリプト

**引数と実行の流れ：**

- 最初のパラメータ 33 は、目的の要素の例 ID です。 InfoGump の実際の ID に置き換えます。 2 番目は設定する値です。要素がない場合、アクションは保留されたままになります。

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

### 2。 Fill Before Open - Script Function

**引数と実行の流れ：**

- 33 は要素の ID 、100 は確認 ButtonID の例、0x40001234 はフォームを開くオブジェクトの serial です。 3 つの値をすべて独自の値に置き換えます。ウィンドウが後で到着した場合でも、フィールドは回答前に入力されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3。保留中の値の置換 - スクリプト クラス

**引数と実行の流れ：**

- どちらの呼び出しも ID 33 を使用します。要素がまだ出現していない場合は、最後の値が適用されます。ウィンドウがすでに開いている場合は、両方の変更が順番に即座に実行されます。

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```
