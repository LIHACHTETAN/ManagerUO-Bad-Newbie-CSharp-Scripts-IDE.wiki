# UO コマンド 3

<a name="entry-api-uo-booksettext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksettext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksettext) · [English](EN-UO-Commands-02#entry-api-uo-booksettext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksettext) · [Français](FR-UO-Commands-02#entry-api-uo-booksettext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksettext) · [Español](ES-UO-Commands-02#entry-api-uo-booksettext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) · [日本語](JA-UO-Commands-03#entry-api-uo-booksettext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksettext)

<a name="entry-api-uo-booksettext-uobooksettext"></a>
## UO.BookSetText

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-booksettext-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.BookSetText(object? text);
```

開いている編集可能なブックの最初のページからテキストを書き込みます。

<a name="entry-api-uo-booksettext-引数"></a>
### 引数

- `text` — テキスト。行は Chr(10) ​​で区切られています。 Chr(13)が削除されました。 1 ページあたり最大 10 行、1 行あたり最大 53 文字。ヌル文字は禁止されています。

<a name="entry-api-uo-booksettext-戻り値"></a>
### 戻り値

void - 値なし。これは書き込みリクエストであり、true/false やサーバーの確認ではありません。サーバーにより編集が禁止されている場合があります。

<a name="entry-api-uo-booksettext-動作"></a>
### 動作

- まず、ゲームアクションを使用して目的の本を開きます。コマンドは最後に開いたブックを使用します: ID ブックは受け入れられません。複数の本をお持ちの場合は、正しいものを選択してください。 Get は、すでにロードされているページを読み取りますが、それ自体は不足しているページを要求しません。
- マネージャーでは、本の内容がセッションに保存されており、グラフィックなしで利用できます。ゲーム ウィンドウを閉じるとブックとドラフトが保存され、再度開くと復元されます。ワークブック自体を閉じると、開いているワークブックからそのワークブックが削除されます。接続を切断すると、サーバーの予約がリセットされます。
- 変更は、編集中の書籍にのみ適用できます。無効なページや長すぎるテキストは拒否されます。 BookSetText は最初の送信前にすべてのページをチェックします。遅延ページの誤りによって部分的な書き込みが行われることはありません。
- BookSetText: Chr(12) は明示的にページを分割します。 Chr(12) が存在しない場合、10 行ごとに 1 ページが形成されます。残りの古いページはクリアされません。完全に置き換えるには、まず BookClearText を個別に呼び出します。空白のテキストは最初のページのみを置き換えます。

<a name="entry-api-uo-booksettext-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-booksettext-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="entry-api-uo-booksettext-1直接適用---直接スクリプト"></a>
#### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-2練習シナリオ---シナリオ機能"></a>
#### 2。練習シナリオ - シナリオ機能

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksettext-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**引数:** `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](JA-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bow"></a>

[Українська](UO-Commands-03#entry-api-uo-bow) · [Русский](RU-UO-Commands-03#entry-api-uo-bow) · [English](EN-UO-Commands-02#entry-api-uo-bow) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bow) · [Français](FR-UO-Commands-02#entry-api-uo-bow) · [Italiano](IT-UO-Commands-02#entry-api-uo-bow) · [Español](ES-UO-Commands-02#entry-api-uo-bow) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bow) · [日本語](JA-UO-Commands-03#entry-api-uo-bow) · [한국어](KO-UO-Commands-02#entry-api-uo-bow)

<a name="entry-api-uo-bow-uobow"></a>
## UO.Bow

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-bow-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Bow();
```

GameActions.EmoteAction 経由で弓キャラクターのアクションを送信します。

<a name="entry-api-uo-bow-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-bow-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-bow-動作"></a>
### 動作

- これはキャラクターのアニメーション/アクションです。このコマンドはサーバー確認を返さず、アニメーションの終了を待ちません。

<a name="entry-api-uo-bow-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-bow-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="entry-api-uo-bow-1-bow---直接スクリプト"></a>
#### 1。 Bow - 直接スクリプト

**引数と実行の流れ：**

- 弓を1つ送ります。

```csharp
UO.Bow();
```

<a name="entry-api-uo-bow-2接続時のお辞儀---スクリプト機能"></a>
#### 2。接続時のお辞儀 - スクリプト機能

**引数と実行の流れ：**

- アクションを送信する前に、接続を確認します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bow-3-hello-プロシージャ---スクリプト-クラス"></a>
#### 3。 Hello プロシージャ - スクリプト クラス

**引数と実行の流れ：**

- 完全に宣言されたプロシージャは同じアクションをディスパッチします。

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bow-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](JA-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-buy"></a>

<a name="entry-api-uo-buy-uo-buy"></a>
<a name="entry-api-uo-buy-uobuy"></a>
## UO.Buy

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-buy)

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="entry-api-uo-buy-c-シグネチャ"></a>
### C# シグネチャ

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

<a name="entry-api-uo-buy-用途"></a>
### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

<a name="entry-api-uo-buy-パラメーター"></a>
### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。
- `maxPrice` / `price` — 販売リストの最大単価。0 は無制限。戦利品取得では使いません。
- `name` — 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。

初期値: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

<a name="entry-api-uo-buy-戻り値"></a>
### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

<a name="entry-api-uo-buy-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-buy-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-buy-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

<a name="entry-api-uo-buy-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,Buy 0x0E21 -1 10 4 ""
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)


<a name="entry-api-uo-calcdir"></a>

<a name="entry-api-uo-calcdir-uocalcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="entry-api-uo-calcdir-uo-calcdir-c-のシグネチャ"></a>
<a name="entry-api-uo-calcdir-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

あるワールドポイントから別のワールドポイントへの方向を計算します。キャラクターは動きません。

<a name="entry-api-uo-calcdir-uo-calcdir-引数"></a>
<a name="entry-api-uo-calcdir-引数"></a>
### 引数

- `xfrom` — 開始点の X 座標。
- `yfrom` — 開始点の Y 座標。
- `xto` — X 割り当て座標。
- `yto` — Y 割り当て座標。

<a name="entry-api-uo-calcdir-uo-calcdir-戻り値"></a>
<a name="entry-api-uo-calcdir-戻り値"></a>
### 戻り値

int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。

<a name="entry-api-uo-calcdir-uo-calcdir-動作"></a>
<a name="entry-api-uo-calcdir-動作"></a>
### 動作

- 座標のみを計算します。バッチなし、待機なし、マップ読み込みなし、障害物チェックなし、Z なし、世界地図なし。チームは通行可能なルートを探索するものではなく、目標の達成を保証するものではありません。点は同じ座標系に属している必要があります。障害物を避けると道が長くなる可能性があります。
- 4 つのパラメータすべてが必要です。世界座標 int を文書化された範囲 0..65535 で送信します。 object?署名内の は、商品の ID ではなく、ユニバーサルアダプターを示します。これらのコマンドには、デフォルト値、胸部内の座標、5 番目の Z および 1 つのオブジェクトによるオーバーロードはありません。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

<a name="entry-api-uo-calcdir-uo-calcdir-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-calcdir-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-calcdir-uo-calcdir-簡単な例"></a>
<a name="entry-api-uo-calcdir-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-calcdir-uo-calcdir-1直接計算---直接スクリプト"></a>
<a name="entry-api-uo-calcdir-1直接計算---直接スクリプト"></a>
#### 1。直接計算 - 直接スクリプト

**引数と実行の流れ：**

- 出発地 (100,100)、目的地 (101,100): X は増加しますが、Y は変化しません。メインは int 2 - 東に戻ります。移動コマンドは呼び出されません。
- int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="entry-api-uo-calcdir-uo-calcdir-2結果を正しくチェックするのはスクリプトの機能です"></a>
<a name="entry-api-uo-calcdir-2結果を正しくチェックするのはスクリプトの機能です"></a>
#### 2。結果を正しくチェックするのはスクリプトの機能です

**引数と実行の流れ：**

- 両方の点が等しい (100,100)。 direct=100 は一致を意味するため、Main は string 「すでにそこにあります」を返します。異なる時点では、別のブランチが機能します。チェックされているのは、true ではなく、100 です。
- int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-calcdir-uo-calcdir-3完全なスクリプト解析---スクリプト-クラス"></a>
<a name="entry-api-uo-calcdir-3完全なスクリプト解析---スクリプト-クラス"></a>
#### 3。完全なスクリプト解析 - スクリプト クラス

**引数と実行の流れ：**

- (20,20) から (19,21) に進む場合、X は減少し、Y は増加します: UO.CalcDir は 5 を返します。 RebuildDirection はこのアルゴリズムのすべての分岐を示し、5 も与えます。メインは「5:5」を返します。 4 つのアシスタント パラメータはすべて同じ座標の意味を持ちます。
- int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-calcdir-uo-calcdir-コマンドの実装"></a>
<a name="entry-api-uo-calcdir-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-calcdir-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
<a name="entry-api-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**引数:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](JA-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-calcdir-uo-cancelmove"></a>


<a name="entry-api-uo-callsub"></a>

[Українська](UO-Commands-03#entry-api-uo-callsub) · [Русский](RU-UO-Commands-03#entry-api-uo-callsub) · [English](EN-UO-Commands-02#entry-api-uo-callsub) · [Deutsch](DE-UO-Commands-03#entry-api-uo-callsub) · [Français](FR-UO-Commands-03#entry-api-uo-callsub) · [Italiano](IT-UO-Commands-03#entry-api-uo-callsub) · [Español](ES-UO-Commands-03#entry-api-uo-callsub) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-callsub) · [日本語](JA-UO-Commands-03#entry-api-uo-callsub) · [한국어](KO-UO-Commands-03#entry-api-uo-callsub)

<a name="entry-api-uo-callsub-uocallsub"></a>
## UO.CallSub

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-callsub-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CallSub(object? subrutineName);
```

RegisterRoutine(名前、ハンドラー) を介して、現在の実行に以前に登録された C# デリゲートを起動します。この呼び出しは、ヘルパーが完了する前に制御を返します。登録された 1 つのタスクをそれ自体に課すことはできません。

<a name="entry-api-uo-callsub-引数"></a>
### 引数

- `subrutineName` は、RegisterRoutine によって指定された文字列名です。端の周りの空白は削除されます。登録名の検索では大文字と小文字は区別されません。

<a name="entry-api-uo-callsub-戻り値"></a>
### 戻り値

void - 結果なし。不明な名前 CallSub はエラーを引き起こし、すでにアクティブな名前の再実行はスキップされます。

<a name="entry-api-uo-callsub-動作"></a>
### 動作

`UO.FunRunning(name) == 0` は、取り消しを要求した直後にも返されます。前の callback の `finally` ブロックが終了したことを意味しません。前のワーカーが実際に終了するまで、同じローカル名の別の `CallSub` または `Exec` はスキップされます。

- 登録とタスクは同じ実行に属します。別のキャラクター、プロファイル、またはその後の実行には独自のレジストリがあります。
- RegisterRoutine は、`Action`、`Func<Task>`、またはExec への文字列引数の配列を持つデリゲートを受け入れます。登録を削除するとコードは実行されず、名前をそれ以上検索できなくなります。
- メイン スクリプトは、そのヘルパーが必要な間、アクティブなままにしておく必要があります。完了後、タスクはキャンセルされ、登録とサブスクリプションが解放されます。
- FunRunning はマネージャーインデックスではありません。 GetScriptsList と GetScriptState は独立したファイルの起動について説明します。ローカル コールバックは別のインデックスを受け取りません。
- コールバック エラーは、次回のチェック時にメイン スクリプトに渡されます。 WaitAsync、UO.Wait、およびインストルメント化されたC# ループは、一時停止、キャンセル、およびイベント キューの処理をサポートします。

<a name="entry-api-uo-callsub-アップロードされたc-ファイル"></a>
### アップロードされたC#-ファイル

ローカルのデリゲートに加えて、現在のマネージャーは、Child.csx::Main のようなキーを持つ明示的に読み込まれた C# エントリをサポートしています。 SubExists と FunRunning はそのようなキーを受け入れます。 CallSub は Args なしでファイルを実行し、Exec("exec Child.csx::Main 'north Gate' 42") は Args を渡します。スペースを含むキーは、Exec 内で引用符で囲まれます。一意の短い名前は許容されますが、あいまいな名前ではランダムなファイルが選択されません。ローカル登録が優先されます。ファイルの起動は、現在のワールド/マネージャー内で独自のコンテキストと有効期間を取得します。ローカル デリゲートは、それらを登録した実行に属します。

<a name="entry-api-uo-callsub-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-callsub-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.CallSub("Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-callsub-1オブザーバーを開始してメインを続行---直接スクリプト"></a>
#### 1。オブザーバーを開始してメインを続行 - 直接スクリプト

**引数と実行の流れ：**

- WeightWatch は以下のプロシージャの名前です。 Main は 3 つのサンプルを待たずに 77 を返します。 77 は、CallSub ではなく、Main の結果です。
- 例を別のファイルとして保存し、IDE/manager にロードして Main を実行すると、残りのプロシージャがこのディレクトリに保存されます。 WeightWatch/ManaWatch - ここで完全に定義されたトレーニング手順: UO.Wait(1000) の間隔で 3 回のウェイト/マナ測定、つまり 1000 ミリ秒、ワールドに入るときにのみ出力されます。これは継続的な監視ではありません。一時停止すると時間が長くなる可能性があります。 2 つのタスクを含む例では、プロシージャの同時起動を許可する必要があります。

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-2アクティブまたは一時停止されたタスクを再開しない---スクリプト関数"></a>
#### 2。アクティブまたは一時停止されたタスクを再開しない - スクリプト関数

**引数と実行の流れ：**

- StartIfIdle は最初に定義をチェックし、次にアクティビティをチェックします。 false は、リクエストが送信されなかったことを意味します。 true は、リクエスト CallSub のみが送信されたことを意味し、開始または完了の確認は送信されません。
- 例を別のファイルとして保存し、IDE/manager にロードして Main を実行すると、残りのプロシージャがこのディレクトリに保存されます。 WeightWatch/ManaWatch - ここで完全に定義されたトレーニング手順: UO.Wait(1000) の間隔で 3 回のウェイト/マナ測定、つまり 1000 ミリ秒、ワールドに入るときにのみ出力されます。これは継続的な監視ではありません。一時停止すると時間が長くなる可能性があります。 2 つのタスクを含む例では、プロシージャの同時起動を許可する必要があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
}

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-3-2-人の独立したオブザーバー---シナリオ-クラス"></a>
#### 3。 2 人の独立したオブザーバー - シナリオ クラス

**引数と実行の流れ：**

- 最初の CallSub は WeightWatch を開始し、2 番目の - ManaWatch を開始します。実行は独立しており、ローカル変数を交換しません。出力の順序は保証されません。
- 例を別のファイルとして保存し、IDE/manager にロードして Main を実行すると、残りのプロシージャがこのディレクトリに保存されます。 WeightWatch/ManaWatch - ここで完全に定義されたトレーニング手順: UO.Wait(1000) の間隔で 3 回のウェイト/マナ測定、つまり 1000 ミリ秒、ワールドに入るときにのみ出力されます。これは継続的な監視ではありません。一時停止すると時間が長くなる可能性があります。 2 つのタスクを含む例では、プロシージャの同時起動を許可する必要があります。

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-callsub-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-callsub-uocallsubsubrutinename--uocallsubstring"></a>
#### `UO.CallSub(subrutineName)` — `UO.CallSub(String)`

**引数:** `subrutineName` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](JA-Runtime-Helpers-C#helper-caa7d4eeab0ee40d).
- [`InjectionScript.Runtime.InjectionApiUO.CallSub`](JA-Runtime-Helpers-B#helper-b956df90f4c1f5ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](JA-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subrutineName)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "CallSub":
                string called = Convert.ToString(arguments[0]) ?? "";
                if (Exists(called)) Start(called);
                else if (events is ICSharpScriptHost host && host.HasCSharpScript(called)) host.ExecuteCSharpScript("exec \"" + called + "\"");
                else throw new ArgumentException($"Register the C# routine or load a C# script entry named '{called}' before calling it.");
                return true;
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-canchangename"></a>

[Українська](UO-Commands-03#entry-api-uo-canchangename) · [Русский](RU-UO-Commands-03#entry-api-uo-canchangename) · [English](EN-UO-Commands-02#entry-api-uo-canchangename) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canchangename) · [Français](FR-UO-Commands-03#entry-api-uo-canchangename) · [Italiano](IT-UO-Commands-03#entry-api-uo-canchangename) · [Español](ES-UO-Commands-03#entry-api-uo-canchangename) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canchangename) · [日本語](JA-UO-Commands-03#entry-api-uo-canchangename) · [한국어](KO-UO-Commands-03#entry-api-uo-canchangename)

<a name="entry-api-uo-canchangename-uocanchangename"></a>
## UO.CanChangeName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-canchangename-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CanChangeName(object? id);
```

クライアントが mobile の名前を変更できるという既知の兆候を確認します。

<a name="entry-api-uo-canchangename-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

<a name="entry-api-uo-canchangename-戻り値"></a>
### 戻り値

int 1 - ロードされた mobile には属性 IsRenamable があります。 int 0 - 属性が欠落しています。オブジェクトは mobile ではないか、不明または削除されています。これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-canchangename-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- これは、たとえばペットに対する最後のサーバー許可です。このコマンドはオブジェクトの名前を変更せず、後続のリクエストがサーバーによって受け入れられることを保証しません。

<a name="entry-api-uo-canchangename-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-canchangename-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-canchangename-1自分の状態を確認する---直接スクリプト"></a>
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

<a name="entry-api-uo-canchangename-2選択されたチェックmobile---スクリプト関数"></a>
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

<a name="entry-api-uo-canchangename-3一時停止前後の状態の比較---スクリプト-クラス"></a>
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
<a name="entry-api-uo-canchangename-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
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


<a name="entry-api-uo-cancelallmenuhooks"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [English](EN-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Français](FR-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Español](ES-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelallmenuhooks)

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-cancelallmenuhooks-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CancelAllMenuHooks();
```

登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。

<a name="entry-api-uo-cancelallmenuhooks-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-cancelallmenuhooks-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-cancelallmenuhooks-動作"></a>
### 動作

- ClearMenuHooks マネージャーに電話します。 AutoMenu と WaitMenu を含む、単一の永続的な選択ルールが削除されます。このコマンドは、すでに開いているメニューを閉じません。 CloseMenuはこれに使用されます。

<a name="entry-api-uo-cancelallmenuhooks-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-cancelallmenuhooks-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-1すべてのフックを削除---直接スクリプト"></a>
#### 1。すべてのフックを削除 - 直接スクリプト

**引数と実行の流れ：**

- 削除はクライアント メニュー フックのセット全体に適用されます。

```csharp
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-2アクションの制限-automenu---スクリプト関数"></a>
#### 2。アクションの制限 AutoMenu - スクリプト関数

**引数と実行の流れ：**

- フックはすぐに取り外されます。今後、一致するメニューは自動的に選択されなくなります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="entry-api-uo-cancelallmenuhooks-3自動選択を停止してメニューを閉じる---スクリプト-クラス"></a>
#### 3。自動選択を停止してメニューを閉じる - スクリプト クラス

**引数と実行の流れ：**

- 最初のコマンドはフックを削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelallmenuhooks-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5d0fb477b04eb64e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](JA-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelmove"></a>

<a name="entry-api-uo-cancelmove-uocancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="entry-api-uo-cancelmove-uo-cancelmove-c-のシグネチャ"></a>
<a name="entry-api-uo-cancelmove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CancelMove();
```

`UO.MoveOff()` を呼び出し、現在の実行における旧来の `MoveEnabled` フラグを `false` にします。

<a name="entry-api-uo-cancelmove-uo-cancelmove-引数"></a>
<a name="entry-api-uo-cancelmove-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-cancelmove-uo-cancelmove-戻り値"></a>
<a name="entry-api-uo-cancelmove-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-cancelmove-uo-cancelmove-動作"></a>
<a name="entry-api-uo-cancelmove-動作"></a>
### 動作

- `UO.MoveOff()` を呼び出し、現在の実行における旧来の `MoveEnabled` フラグを `false` にします。 `UO.MoveOn()` はフラグを `true` に戻します。 実行中の `Follow` や経路を停止するには `UO.MoverStop()` を呼び出します。

<a name="entry-api-uo-cancelmove-uo-cancelmove-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-cancelmove-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-cancelmove-uo-cancelmove-簡単な例"></a>
<a name="entry-api-uo-cancelmove-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-1動きを拒否---直接スクリプト"></a>
<a name="entry-api-uo-cancelmove-1-moveenabled-を-false-にする--直接スクリプト"></a>
#### 1. MoveEnabled を false にする — 直接スクリプト

**引数と実行の流れ：**

- `UO.CancelMove()` → `MoveEnabled=false`.

```csharp
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-2再度移動を許可---スクリプト機能"></a>
<a name="entry-api-uo-cancelmove-2-moveenabled-を元に戻す--スクリプト関数"></a>
#### 2. MoveEnabled を元に戻す — スクリプト関数

**引数と実行の流れ：**

- `UO.MoveOn()` はフラグを `true` に戻します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-3接続なし時の保護停止---スクリプト-クラス"></a>
<a name="entry-api-uo-cancelmove-3接続なし時の保護停止---スクリプト-クラス"></a>
#### 3。接続なし時の保護停止 - スクリプト クラス

**引数と実行の流れ：**

- 実行中の `Follow` や経路を停止するには `UO.MoverStop()` を呼び出します。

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelmove-uo-cancelmove-コマンドの実装"></a>
<a name="entry-api-uo-cancelmove-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-cancelmove-uo-cancelmove-uocancelmove--uocancelmove"></a>
<a name="entry-api-uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](JA-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-cancelmove-uo-dir"></a>


<a name="entry-api-uo-canceltrade"></a>

[Українська](UO-Commands-03#entry-api-uo-canceltrade) · [Русский](RU-UO-Commands-03#entry-api-uo-canceltrade) · [English](EN-UO-Commands-02#entry-api-uo-canceltrade) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canceltrade) · [Français](FR-UO-Commands-03#entry-api-uo-canceltrade) · [Italiano](IT-UO-Commands-03#entry-api-uo-canceltrade) · [Español](ES-UO-Commands-03#entry-api-uo-canceltrade) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canceltrade) · [日本語](JA-UO-Commands-03#entry-api-uo-canceltrade) · [한국어](KO-UO-Commands-03#entry-api-uo-canceltrade)

<a name="entry-api-uo-canceltrade-uocanceltrade"></a>
## UO.CancelTrade

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-canceltrade-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.CancelTrade(object? tradeNum);
```

選択した交換をキャンセルし、そのウィンドウを閉じます。

<a name="entry-api-uo-canceltrade-引数"></a>
### 引数

- `tradeNum` — 整数: 1 から TradeCount() までの現在のウィンドウ番号。 0 および負の値は許可されません。ここはserialではありません。

<a name="entry-api-uo-canceltrade-戻り値"></a>
### 戻り値

int: 1 (条件が満たされた) - ウィンドウが見つかり、閉じられ、閉じることによってキャンセル要求が送信されます。 0 (条件が満たされていない) - 窓がありません。これはサーバーの応答を待っていません。閉じたウィンドウを再度キャンセルしても、2 番目のパケットは送信されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-canceltrade-動作"></a>
### 動作

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 でウィンドウを番号付けします。 TradeContainer/TradeOpponent/TradeName および TradeCheck のすべての形式 - 0。これは、このクライアントの明らかな互換性です。異なるエンジンの外部リファレンス ブックは、異なる参照ポイントを使用します。
- 読み取りは、現在の世界のライブ ウィンドウを使用してゲーム スレッド上で実行されます。閉じた窓はカウントされません。読み取り呼び出しはパケットを送信せず、応答を待ちません。 UI の順序は、ウィンドウを開いたり閉じたり、上に移動したりすると変更されることがあります。この番号は永続的な識別子ではありません。
- ConfirmTrade とその TradeCheck レコードは、同意が変更された場合にのみパケットを送信します。他の人の同意はサーバーによって決定されます。 CancelTradeは一度キャンセルを送信します。 1/true はローカルの状態/処理であり、交換の完了を保証するものではありません。名前と両方の契約は、品目の構成が変わっていないことを証明するものではありません。

<a name="entry-api-uo-canceltrade-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-canceltrade-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-canceltrade-1直接読み取りまたはアクション---直接スクリプト"></a>
#### 1。直接読み取りまたはアクション - 直接スクリプト

**引数と実行の流れ：**

- 呼び出しは 1 回行われ、結果は value/result に格納されます。 0 は最初のインデックス、1 は最初の番号です (このコマンドの構文を参照)。 HEX は数値の serial を示します。 Convert.ToString — 数値または文字列。

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-2その他のスクリプトとオプション---スクリプト機能"></a>
#### 2。その他のスクリプトとオプション - スクリプト機能

**引数と実行の流れ：**

- ConfirmTrade とその TradeCheck レコードは、同意が変更された場合にのみパケットを送信します。他の人の同意はサーバーによって決定されます。 CancelTradeは一度キャンセルを送信します。 1/true はローカルの状態/処理であり、交換の完了を保証するものではありません。名前と両方の契約は、品目の構成が変わっていないことを証明するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-3すべての機能を備えた完全なヘルパー---スクリプト-クラス"></a>
#### 3。すべての機能を備えた完全なヘルパー - スクリプト クラス

**引数と実行の流れ：**

- ヘルパーは完全に指定されており、実際には Main から呼び出されます。範囲/ID チェックはエラーのリスクを軽減しますが、複数の呼び出しはアトミックではありません。呼び出し間でウィンドウが変更される可能性があります。アクション expectedPartner — 保存された serial キャラクター。これは交換の価格や内容をレビューするものではありません。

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canceltrade-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-canceltrade-uocanceltradetradenum--uocanceltradeany"></a>
#### `UO.CancelTrade(tradeNum)` — `UO.CancelTrade(Any)`

**引数:** `tradeNum` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-6adf0f3d34b02c99).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](JA-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelwaittarget"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelwaittarget) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelwaittarget) · [English](EN-UO-Commands-02#entry-api-uo-cancelwaittarget) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Français](FR-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Español](ES-UO-Commands-03#entry-api-uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelwaittarget) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelwaittarget) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelwaittarget)

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget"></a>
## UO.CancelWaitTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-cancelwaittarget-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CancelWaitTarget();
```

準備された十字線の応答をクリアします。

<a name="entry-api-uo-cancelwaittarget-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-cancelwaittarget-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

<a name="entry-api-uo-cancelwaittarget-動作"></a>
### 動作

- すでにサーバーに送信された応答は取り消されません。
- 開いているカーソルはアクティブのままです。後で手動で処理できます。
- キューはクライアントに共通です。キューのクリアは、すべてのプロシージャの準備された応答に適用されます。

<a name="entry-api-uo-cancelwaittarget-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-cancelwaittarget-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-1準備を解除---直接スクリプト"></a>
#### 1。準備を解除 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- self に対する保留中の応答は削除されます。

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-2以前に準備したポイントを置き換える---スクリプト関数"></a>
#### 2。以前に準備したポイントを置き換える - スクリプト関数

**引数と実行の流れ：**

- 1445/1690/0 は、ワールド内の新しいポイントの例です。
- 古い回答は、新しい目標を設定する前に削除されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-cancelwaittarget-3タイムアウト後の拒否---スクリプトクラス"></a>
#### 3。タイムアウト後の拒否 - スクリプトクラス

**引数と実行の流れ：**

- UO.Wait=1000 ミリ秒は、この例の制限です。
- スキルの成功ではなく、残りのキューがチェックされます。サーバー十字線がない場合、次の外部コマンドは古い応答を受信しません。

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelwaittarget-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](JA-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cast"></a>

[Українська](UO-Commands-03#entry-api-uo-cast) · [Русский](RU-UO-Commands-03#entry-api-uo-cast) · [English](EN-UO-Commands-03#entry-api-uo-cast) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cast) · [Français](FR-UO-Commands-03#entry-api-uo-cast) · [Italiano](IT-UO-Commands-03#entry-api-uo-cast) · [Español](ES-UO-Commands-03#entry-api-uo-cast) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cast) · [日本語](JA-UO-Commands-03#entry-api-uo-cast) · [한국어](KO-UO-Commands-03#entry-api-uo-cast)

<a name="entry-api-uo-cast-uocast"></a>
## UO.Cast

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-cast-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Cast(object? spellName);
```

名前で呪文の使用を要求します。パラメーターは 1 つだけです: spellName (例: UO.Cast("Heal"))。ターゲットは個別に選択されます。マウスで表示された十字線を使用するか、Cast の前に WaitTargetObject を使用します。リクエストを受け入れても、効果が成功したことは確認されません。

<a name="entry-api-uo-cast-引数"></a>
### 引数

- `spellName` - 必須行 - 引用符で囲んだ呪文の英語名：「Heal」、「Cure」、「Greater Heal」。名前はインターフェイスとともに翻訳されません。この辞書は、組み込みのエイリアスや綴りの単語も認識します。数値 IDという行を含む29「ターゲット、距離、知名度、 maxZ と wait はパラメータではありません Cast. [全員の名前と学校](JA-Spell-Catalog).

<a name="entry-api-uo-cast-戻り値"></a>
### 戻り値

int: 1/true - クライアントはリクエストを受け入れました。 0/false - 名前が認識されないか、リクエストがローカルで拒否されました。 if UO.Cast("Heal") { ... } と書くか、1/true と比較することができます。これらはID の呪文や治癒/ダメージの証拠ではありません。引数が欠落しているか、余分な引数があるとエラーが発生します。このコマンドは、呪文を狙って完了することを期待していません。

<a name="entry-api-uo-cast-動作"></a>
### 動作

- 単一形式: UO.Cast(spellName)。 2 番目以降の引数はありません。ターゲットの検索、応答の準備、待機、クリアは別のコマンドで実行されます。
- 手動で選択するには、前のキュー CancelWaitTarget をクリアし、Cast を呼び出して、十字線で目的のオブジェクトをクリックします。 Cast 自体はキューをクリアしません。スクリプトが事前にキューを準備していた可能性があります。
- 自動ターゲットの場合は、最初に WaitTargetObject(serial/alias) を呼び出し、次に Cast(name) を呼び出します。この順序により、サーバーの素早い狙いに対応することができます。範囲のない呪文については、答えを用意しないでください。
- サーバーは、呪文の利用可能性、リソース、有効なターゲット、範囲、効果を決定します。肯定的な結果は、ローカルでのリクエストの受け入れを確認するだけです。
- サーバーに障害が発生した場合、準備されたキューは無人のままになる可能性があります。制限された待機またはローカル障害の後に、CancelWaitTarget を削除します。他のスクリプトをターゲットと並行して実行しないでください。
- 受け入れられたリクエストは TicksSpell を更新します。 Cast は、HP がアニメーション化、回復、または変更されるのを待ちません。カタログ ID では内部プロトコルについて説明していますが、引数内の名前は置き換えられません。

<a name="entry-api-uo-cast-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-cast-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="entry-api-uo-cast-1治療法-マウスでターゲットを選択---直接スクリプト"></a>
#### 1。治療法: マウスでターゲットを選択 - 直接スクリプト

**引数と実行の流れ：**

- Cast に対する唯一の議論は Cure です。起動後、ゲームサイトを使用してキャラクターを選択します。サーバー障害とゲーム内の結果を確認してください。

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-cast-2ヒール-自分用の個別のターゲット---スクリプト機能"></a>
#### 2。ヒール: 自分用の個別のターゲット - スクリプト機能

**引数と実行の流れ：**

- self — 引数 WaitTargetObject; Cast に対する唯一の引数は Heal です。 3000 - この例では目標時間は 3 秒ですが、治癒の完了を保証するものではありません。最後に、失敗した場合は残りの応答を削除します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-cast-3選択した味方のフル機能---シナリオクラス"></a>
#### 3。選択した味方のフル機能 - シナリオクラス

**引数と実行の流れ：**

- spellName、ターゲット、cleanupDelayMs - 関数 CastAtObject のパラメータ、オーバーロード UO.Cast ではありません。内部的には、Cast は spellName のみを受け入れます。 ASC は文字列 ID を数値に変換します。 4000 — キュークリアの遅延。 true は、処理の成功ではなく、リクエストの受け入れを意味します。

<a name="entry-api-uo-cast-呪文--呪文"></a>
### 呪文 / 呪文

[呪文/呪文](JA-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cast-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-cast-uocastspellname--uocaststring"></a>
#### `UO.Cast(spellName)` — `UO.Cast(String)`

**引数:** `spellName` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Cast`](JA-Runtime-Helpers-F#helper-fc74e9e407031700).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](JA-Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-castability"></a>

[Українська](UO-Commands-03#entry-api-uo-castability) · [Русский](RU-UO-Commands-03#entry-api-uo-castability) · [English](EN-UO-Commands-03#entry-api-uo-castability) · [Deutsch](DE-UO-Commands-03#entry-api-uo-castability) · [Français](FR-UO-Commands-03#entry-api-uo-castability) · [Italiano](IT-UO-Commands-03#entry-api-uo-castability) · [Español](ES-UO-Commands-03#entry-api-uo-castability) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-castability) · [日本語](JA-UO-Commands-03#entry-api-uo-castability) · [한국어](KO-UO-Commands-03#entry-api-uo-castability)

<a name="entry-api-uo-castability-uocastability"></a>
## UO.CastAbility

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-castability-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CastAbility(object? abilityId);
```

UseAbility を介して、現在の武器の現在選択されている能力を切り替えます。すでに選択されている能力を再度呼び出すと、その選択が解除されます。

<a name="entry-api-uo-castability-引数"></a>
### 引数

- `abilityId` — ResolveClassicUOAbilityId によって解決される能力名または番号文字列。未知の値は 0 を与えます。

<a name="entry-api-uo-castability-戻り値"></a>
### 戻り値

int 1 — クライアントは現在のプライマリ/セカンダリ能力を呼び出しました。 0 - キャラクターなし、不明 ID、または能力が現在の武器と一致しません。

<a name="entry-api-uo-castability-動作"></a>
### 動作

- 1 は、サーバーによるリソースのヒットまたはライトオフの成功ではなく、クライアント要求の受け入れを記述します。現在のプライマリ/セカンダリ能力ではないIDは、ディレクトリ内にある場合でも0を返します。
- GameActions.UsePrimaryAbility/UseSecondaryAbility 0x80 ビットを確認します。ビットがオフの場合、他のオプションの選択を解除し、選択した能力を送信します。すでに有効になっている場合は、ID 0 を送信して無効にします。次にビットが切り替わります。 1 を返すと、シャットダウンを含む、このクライアント ブランチへの呼び出しが確認されます。

<a name="entry-api-uo-castability-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-castability-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-castability-1アビリティ名の解決---直接スクリプト"></a>
#### 1。アビリティ名の解決 - 直接スクリプト

**引数と実行の流れ：**

- カタログ内の入手可能性は、武器のマッチングとは別のものです。

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-castability-2名前で呼び出す---スクリプト関数"></a>
#### 2。名前で呼び出す - スクリプト関数

**引数と実行の流れ：**

- 名前は ID に解決され、現在の武器と照合されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-castability-3無効な-id---スクリプト-クラス"></a>
#### 3。無効な ID - スクリプト クラス

**引数と実行の流れ：**

- ゼロはディレクトリの外にあり、アクティブ化せずに 0 を返します。

<a name="entry-api-uo-castability-呪文--呪文"></a>
### 呪文 / 呪文

[呪文/呪文](JA-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-castability-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilityinteger"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(Integer)`

**引数:** `abilityId` (Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](JA-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](JA-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilitystring"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(String)`

**引数:** `abilityId` (Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](JA-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](JA-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](JA-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-casttoobject"></a>

[Українська](UO-Commands-03#entry-api-uo-casttoobject) · [Русский](RU-UO-Commands-03#entry-api-uo-casttoobject) · [English](EN-UO-Commands-03#entry-api-uo-casttoobject) · [Deutsch](DE-UO-Commands-03#entry-api-uo-casttoobject) · [Français](FR-UO-Commands-03#entry-api-uo-casttoobject) · [Italiano](IT-UO-Commands-03#entry-api-uo-casttoobject) · [Español](ES-UO-Commands-03#entry-api-uo-casttoobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-casttoobject) · [日本語](JA-UO-Commands-03#entry-api-uo-casttoobject) · [한국어](KO-UO-Commands-03#entry-api-uo-casttoobject)

<a name="entry-api-uo-casttoobject-uocasttoobject"></a>
## UO.CastToObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-casttoobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

待機オブジェクトのターゲットを配置し、名前または数値 ID で呪文を送信します。

<a name="entry-api-uo-casttoobject-引数"></a>
### 引数

- `spellName` - string は、スペースの代わりにアンダースコアを含む呪文の名前、またはブリッジの場合は数値 ID です。Cast。
- `objID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="entry-api-uo-casttoobject-戻り値"></a>
### 戻り値

int/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。

<a name="entry-api-uo-casttoobject-動作"></a>
### 動作

- 文字列形式は CastAtTarget を通過します。数値形式では、WaitTargetObject を入力し、次にブリッジCast を入力します。 Cast が失敗すると、保留中のターゲットはキャンセルされます。承認されると、ticksSpell が更新されます。
- ブリッジは、非正の spellId、接続なし、および無効な文字を拒否します。タイマーはキャストの終了ではなく、送信をマークします。オブジェクトへの影響の結果はサーバーによって異なります。

<a name="entry-api-uo-casttoobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-casttoobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-casttoobject-1自分へのご褒美---直接脚本"></a>
#### 1。自分へのご褒美 - 直接脚本

**引数と実行の流れ：**

- Heal は、self を次のサーバー カーソルのターゲットにします。

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="entry-api-uo-casttoobject-2数値-id---スクリプト関数"></a>
#### 2。数値 ID - スクリプト関数

**引数と実行の流れ：**

- 数値形式は ID 4 をクライアントに渡します。 1 はリクエストの送信を意味します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-casttoobject-3-check-selected-object---script-class"></a>
#### 3。 Check Selected Object - Script Class

**引数と実行の流れ：**

- ローカルの存在チェックは、欠落している lasttarget の使用を回避するのに役立ちます。

<a name="entry-api-uo-casttoobject-呪文--呪文"></a>
### 呪文 / 呪文

[呪文/呪文](JA-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-casttoobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**引数:** `spellName` (Any), `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](JA-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](JA-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](JA-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](JA-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](JA-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changejournallength"></a>

[Українська](UO-Commands-03#entry-api-uo-changejournallength) · [Русский](RU-UO-Commands-03#entry-api-uo-changejournallength) · [English](EN-UO-Commands-03#entry-api-uo-changejournallength) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changejournallength) · [Français](FR-UO-Commands-03#entry-api-uo-changejournallength) · [Italiano](IT-UO-Commands-03#entry-api-uo-changejournallength) · [Español](ES-UO-Commands-03#entry-api-uo-changejournallength) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changejournallength) · [日本語](JA-UO-Commands-03#entry-api-uo-changejournallength) · [한국어](KO-UO-Commands-03#entry-api-uo-changejournallength)

<a name="entry-api-uo-changejournallength-uochangejournallength"></a>
## UO.ChangeJournalLength

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-changejournallength-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ChangeJournalLength(object? newLength);
```

保持されるクライアント ログ履歴の制限を変更します。

<a name="entry-api-uo-changejournallength-引数"></a>
### 引数

- `newLength` — int に変換するレコードの数。ランタイム制限は以下の1; JournalManager は上記の定数からの制限です。MAX_JOURNAL_HISTORY_COUNT。

<a name="entry-api-uo-changejournallength-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-changejournallength-動作"></a>
### 動作

- 状態JournalLengthを保存し、SetJournalLengthを呼び出します。 JournalManager は、最も古いエントリを新しい制限まで削除することで、既存の履歴を削減します。フィルタリングされたエントリとログ表示は別のメカニズムです。

<a name="entry-api-uo-changejournallength-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-changejournallength-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ChangeJournalLength");
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-1-100-レコードの履歴---直接スクリプト"></a>
#### 1。 100 レコードの履歴 - 直接スクリプト

**引数と実行の流れ：**

- 新しい制限により、保存されるレコードの数が制限されます。

```csharp
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-2最小限の履歴---スクリプト関数"></a>
#### 2。最小限の履歴 - スクリプト関数

**引数と実行の流れ：**

- 制限が減少すると、古いエントリは削除されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

<a name="entry-api-uo-changejournallength-3-null-入力---スクリプト-クラス"></a>
#### 3。 Null 入力 - スクリプト クラス

**引数と実行の流れ：**

- ゼロはログをクリアするのではなく、1 に正規化されます。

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changejournallength-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-changejournallength-uochangejournallengthnewlength--uochangejournallengthany"></a>
#### `UO.ChangeJournalLength(newLength)` — `UO.ChangeJournalLength(Any)`

**引数:** `newLength` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-F#helper-fe4fd1249a6c11f9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](JA-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changeprofile"></a>

[Українська](UO-Commands-03#entry-api-uo-changeprofile) · [Русский](RU-UO-Commands-03#entry-api-uo-changeprofile) · [English](EN-UO-Commands-03#entry-api-uo-changeprofile) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changeprofile) · [Français](FR-UO-Commands-03#entry-api-uo-changeprofile) · [Italiano](IT-UO-Commands-03#entry-api-uo-changeprofile) · [Español](ES-UO-Commands-03#entry-api-uo-changeprofile) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changeprofile) · [日本語](JA-UO-Commands-03#entry-api-uo-changeprofile) · [한국어](KO-UO-Commands-03#entry-api-uo-changeprofile)

<a name="entry-api-uo-changeprofile-uochangeprofile"></a>
## UO.ChangeProfile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-changeprofile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ChangeProfile(object? name);
```

セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。

<a name="entry-api-uo-changeprofile-引数"></a>
### 引数

- `name` — 選択したシャードのTryResolveProfileCharacter によって解決された、保存されたプロファイル/キャラクター名。空の/不明な名前は -4 を与えます。

<a name="entry-api-uo-changeprofile-戻り値"></a>
### 戻り値

int: 0 — 選択範囲が準備されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 — 複数のスクリプトが実行されます。 -4 - プロファイル名/シャードは許可されません。

<a name="entry-api-uo-changeprofile-動作"></a>
### 動作

- ChangeProfile は空のシャード/キャラクターを渡します。 ExtChangeProfile では、明示的なシャードとキャラクターが許可されます。マネージャー セッションでは、ClassicUO マネージャーで別のセッションを選択する必要があります。実行中のセッションはそのプロファイルを保存します。
- 成功すると、現在のプロファイルを保存してアンロードし、LastServerName を変更し、設定を保存して次の文字を割り当てます。接続自体は開始されません。 Connect は別途呼び出されます。

<a name="entry-api-uo-changeprofile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-changeprofile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-changeprofile-1失敗コードのチェック---直接スクリプト"></a>
#### 1。失敗コードのチェック - 直接スクリプト

**引数と実行の流れ：**

- 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-changeprofile-2空の名前---スクリプト関数"></a>
#### 2。空の名前 - スクリプト関数

**引数と実行の流れ：**

- 他に違反がなく無効化されたスタンドアロン クライアントは、空の名前に対して -4 を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-changeprofile-3選択が成功した後の接続---スクリプト-クラス"></a>
#### 3。選択が成功した後の接続 - スクリプト クラス

**引数と実行の流れ：**

- Connect はコード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changeprofile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**引数:** `name` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](JA-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charname"></a>

[Українська](UO-Commands-03#entry-api-uo-charname) · [Русский](RU-UO-Commands-03#entry-api-uo-charname) · [English](EN-UO-Commands-03#entry-api-uo-charname) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charname) · [Français](FR-UO-Commands-03#entry-api-uo-charname) · [Italiano](IT-UO-Commands-03#entry-api-uo-charname) · [Español](ES-UO-Commands-03#entry-api-uo-charname) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charname) · [日本語](JA-UO-Commands-03#entry-api-uo-charname) · [한국어](KO-UO-Commands-03#entry-api-uo-charname)

<a name="entry-api-uo-charname-uocharname"></a>
## UO.CharName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-charname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.CharName();
```

キャラクターの名前を読み上げます。

<a name="entry-api-uo-charname-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-charname-戻り値"></a>
### 戻り値

string はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは、serial またはプロファイル パスではありません。ゲーム名/タイトルは言語 IDE によって翻訳されません。

<a name="entry-api-uo-charname-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-charname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-charname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-charname-1ログイン後にテキストを表示---直接スクリプト"></a>
#### 1。ログイン後にテキストを表示 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。self が読み取られます。
- 空の文字列は明示的に処理されます。これは「0」というテキストではありません。

```csharp
var text = UO.CharName();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charname-2ログメッセージにテキストを追加---スクリプト関数"></a>
#### 2。ログメッセージにテキストを追加 - スクリプト関数

**引数と実行の流れ：**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には Convert.ToString は必要ありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-charname-3-2-つのスナップショットを比較する---シナリオ-クラス"></a>
#### 3。 2 つのスナップショットを比較する - シナリオ クラス

**引数と実行の流れ：**

- どちらの呼び出しも self を参照します。 UO.Wait は一時停止1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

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
        var previous = UO.CharName();
        await Delay(1000);
        var current = UO.CharName();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](JA-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charprint"></a>

[Українська](UO-Commands-03#entry-api-uo-charprint) · [Русский](RU-UO-Commands-03#entry-api-uo-charprint) · [English](EN-UO-Commands-03#entry-api-uo-charprint) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charprint) · [Français](FR-UO-Commands-03#entry-api-uo-charprint) · [Italiano](IT-UO-Commands-03#entry-api-uo-charprint) · [Español](ES-UO-Commands-03#entry-api-uo-charprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [日本語](JA-UO-Commands-03#entry-api-uo-charprint) · [한국어](KO-UO-Commands-03#entry-api-uo-charprint)

<a name="entry-api-uo-charprint-uocharprint"></a>
## UO.CharPrint

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-charprint-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。

<a name="entry-api-uo-charprint-引数"></a>
### 引数

- `id` はオブジェクトのシリアル番号であり、graphic/type や座標ではありません。 3 引数形式の UO.CharPrint は、self、lasttarget、および格納されたオブジェクト名も理解します。 UO.ClientPrintEx の SenderID には、UO.Hex2Int(UO.GetSerial("self") などの番号を使用します。文字列エイリアスはそこでオブジェクトとして解決されません。
- `color` は RGB ではなく、UO hue です。数値の最下位 16 ビットが取得されます。 0x0044 は一例です。 -1は「任意の色」という意味ではなく、0xFFFFになります。カラーConColorはここでは使用されていません。

<a name="entry-api-uo-charprint-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-charprint-動作"></a>
### 動作

- オブジェクトはロードされたワールドに存在する必要があり、削除されてはなりません。空のテキストや欠落しているターゲットは描画されません。このコマンドはサーバーからオブジェクトをダウンロードしません。サーバーと他のプレイヤーはこのメッセージを受け取りません。ゲーム ウィンドウがなければ、碑文は世界中で見ることができません。これはマネージャーの syslog に代わるものではありません。
- UO.CharPrint(color, msg) は自分のキャラクターを選択します。 UO.CharPrint(id, color, msg) は指定されたオブジェクトを選択します。どちらの形式でもフォント 3 が使用されます。 UO.ClientPrintEx には、SenderID、Color、Font、Text の順で 4 つの引数すべてが必要です。
- フォント番号は UO であり、ポイント サイズや Windows フォント名ではありません。番号は 0..255 の範囲に制限されます。特定のフォントが利用できるかどうかは、ゲーム ファイルによって異なります。例では、3 が通常のフォント番号です。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](JA-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-charprint-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-charprint-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-1-uocharprint---1---直接スクリプト"></a>
#### 1。 UO.CharPrint - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の形式 CharPrint は、その文字の上に Ready を配置します。 ClientPrintEx は、UO.Hex2Int(UO.GetSerial("self") 経由でserial) を受け取り、フォントを明示的に 3 に渡します。碑文にはゲームモードは含まれていません。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-2-uocharprint--2--スクリプト関数"></a>
#### 2。 UO.CharPrint — 2 — スクリプト関数

**引数と実行の流れ：**

- ターゲット — 最後のターゲットの serial。この例では、ゼロはタグ付けする人がいないことを意味します。選択されたターゲット - ローカル シグネチャのみ: ターゲットは攻撃されず、アクティブ サーバー ターゲットは満たされません。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charprint-3-uocharprint---3---シナリオクラス"></a>
#### 3。 UO.CharPrint - 3 - シナリオクラス

**引数と実行の流れ：**

- ShowWeightWarning の全文を以下に宣言します。彼女はその重さを既知の正の制限と比較し、過負荷になった場合にのみキャラクターを上書きします。何も捨てません。 Convert.ToString は重みをテキストに変換します。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charprint-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**引数:** `color` (Integer/String), `msg` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**引数:** `color` (Integer/String), `msg` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**引数:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**引数:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](JA-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-chartitle"></a>

[Українська](UO-Commands-03#entry-api-uo-chartitle) · [Русский](RU-UO-Commands-03#entry-api-uo-chartitle) · [English](EN-UO-Commands-03#entry-api-uo-chartitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-chartitle) · [Français](FR-UO-Commands-03#entry-api-uo-chartitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-chartitle) · [Español](ES-UO-Commands-03#entry-api-uo-chartitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-chartitle) · [日本語](JA-UO-Commands-03#entry-api-uo-chartitle) · [한국어](KO-UO-Commands-03#entry-api-uo-chartitle)

<a name="entry-api-uo-chartitle-uochartitle"></a>
## UO.CharTitle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-chartitle-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.CharTitle();
```

キャラクターのタイトルを読み上げます。

<a name="entry-api-uo-chartitle-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-chartitle-戻り値"></a>
### 戻り値

string はクライアントに知られているタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは、serial またはプロファイル パスではありません。ゲーム名/タイトルは言語 IDE によって翻訳されません。

<a name="entry-api-uo-chartitle-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-chartitle-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-chartitle-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-chartitle-1ログイン後にテキストを表示---直接スクリプト"></a>
#### 1。ログイン後にテキストを表示 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。self が読み取られます。
- 空の文字列は明示的に処理されます。これは「0」というテキストではありません。

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-chartitle-2ログメッセージにテキストを追加---スクリプト関数"></a>
#### 2。ログメッセージにテキストを追加 - スクリプト関数

**引数と実行の流れ：**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には Convert.ToString は必要ありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-chartitle-3-2-つのスナップショットを比較する---シナリオ-クラス"></a>
#### 3。 2 つのスナップショットを比較する - シナリオ クラス

**引数と実行の流れ：**

- どちらの呼び出しも self を参照します。 UO.Wait は一時停止1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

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
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-chartitle-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](JA-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charactertitle"></a>

[Українська](UO-Commands-03#entry-api-uo-charactertitle) · [Русский](RU-UO-Commands-04#entry-api-uo-charactertitle) · [English](EN-UO-Commands-03#entry-api-uo-charactertitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charactertitle) · [Français](FR-UO-Commands-03#entry-api-uo-charactertitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-charactertitle) · [Español](ES-UO-Commands-03#entry-api-uo-charactertitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) · [日本語](JA-UO-Commands-03#entry-api-uo-charactertitle) · [한국어](KO-UO-Commands-03#entry-api-uo-charactertitle)

<a name="entry-api-uo-charactertitle-uocharactertitle"></a>
## UO.CharacterTitle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-charactertitle-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.CharacterTitle();
```

キャラクターのタイトルを読み上げます。

<a name="entry-api-uo-charactertitle-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-charactertitle-戻り値"></a>
### 戻り値

string はクライアントに知られているタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは、serial またはプロファイル パスではありません。ゲーム名/タイトルは言語 IDE によって翻訳されません。

<a name="entry-api-uo-charactertitle-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-charactertitle-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-charactertitle-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="entry-api-uo-charactertitle-1ログイン後にテキストを表示---直接スクリプト"></a>
#### 1。ログイン後にテキストを表示 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。self が読み取られます。
- 空の文字列は明示的に処理されます。これは「0」というテキストではありません。

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charactertitle-2ログメッセージにテキストを追加---スクリプト関数"></a>
#### 2。ログメッセージにテキストを追加 - スクリプト関数

**引数と実行の流れ：**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には Convert.ToString は必要ありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-charactertitle-3-2-つのスナップショットを比較する---シナリオ-クラス"></a>
#### 3。 2 つのスナップショットを比較する - シナリオ クラス

**引数と実行の流れ：**

- どちらの呼び出しも self を参照します。 UO.Wait は一時停止1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charactertitle-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](JA-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](JA-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](JA-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklos"></a>

[Українська](UO-Commands-04#entry-api-uo-checklos) · [Русский](RU-UO-Commands-04#entry-api-uo-checklos) · [English](EN-UO-Commands-03#entry-api-uo-checklos) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklos) · [Français](FR-UO-Commands-03#entry-api-uo-checklos) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklos) · [Español](ES-UO-Commands-03#entry-api-uo-checklos) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklos) · [日本語](JA-UO-Commands-03#entry-api-uo-checklos) · [한국어](KO-UO-Commands-03#entry-api-uo-checklos)

<a name="entry-api-uo-checklos-uochecklos"></a>
## UO.CheckLOS

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-checklos-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.CheckLOS(object? xfrom, object? yfrom, object? zfrom, object? xto, object? yto, object? zto, object? worldNum);
```

CheckPortableLineOfSight を介して 2 つのマップポイント間のラインのローカル通過可能性をチェックします。

<a name="entry-api-uo-checklos-引数"></a>
### 引数

- `xfrom` — ソース X: 0..65535。
- `yfrom` — ソース Y: 0..65535。
- `zfrom` — イニシャル Z、int。
- `xto` - 終了 X: 0..65535。
- `yto` - 終了 Y: 0..65535。
- `zto` — 最終 Z、int。
- `worldNum` - 0..255。ゼロ以外の長さのビームは、現在ロードされている _world.Map/World.Map のみを読み取ります。 CheckWorldStep を介して、WorldNum == _world.MapIndex とライブ Player.Pathfinder が必要です。別のファセットはロードまたは要求されていません。マップ/キャラクター/パスファインダーがないか、ステップが利用できません - 0。同一の X/Y を除外すると、セルのサイクル全体がスキップされます。X/Y が 0..65535、WorldNum が 0..255 で、abs(Zfrom-Zto)<=20 は、カードがロードされていない場合やカード番号が異なる場合でも、1 を返します。これは、ジオメトリや到達可能性を証明するものではありません。結果はローカルであり、LOS サーバー ソリューションではありません。

<a name="entry-api-uo-checklos-戻り値"></a>
### 戻り値

int 1 — ローカル光線は X/Y に到達し、最終的な高さは Zto との差が 20 以内です。 0 - 無効な座標、障害物、またはチェック限界。

<a name="entry-api-uo-checklos-動作"></a>
### 動作

- ビームはブレゼンハム アルゴリズムを使用して、最大 4096 ステップで移動します。各セルでは、BadLocations、CheckWorldStep、および返された高さが考慮されます。
- LosOptions != 0 に加えて CheckLosCell が使用される場合。ビット 0x100 は、対角線の両側の正方形をチェックします。ローカル ジオメトリ チェックでは、サーバー固有の LOS ルールは検証されず、何も移動されません。
- マイナー byte (値 & 0xFF) はアルゴリズム 1..4 を選択します。 CheckLosCell のマイナー byte の他の値には、3 アルゴリズムが使用されます。アルゴリズム1/2は壁と通行不能をブロックし、3はさらにNoShootをブロックし、4は0x200でのみNoShootを有効にし、0x400でのみ窓の障害物を許可します。ビット 0x100 は、選択されたアルゴリズムの各対角ビーム ステップの両側のセルをさらにチェックします。 value=0 は追加の CheckLosCell/対角チェックを無効にしますが、BadLocations と CheckWorldStep は残ります。たとえば、4+0x100+0x200+0x400 は 3 つのフラグを持つカスタムを選択します。 setter は、正規化されたアルゴリズムではなく、元の int を保持します。
- ゼロ以外の長さのビームは、現在ロードされている _world.Map/World.Map のみを読み取ります。 CheckWorldStep を介して、WorldNum == _world.MapIndex とライブ Player.Pathfinder が必要です。別のファセットはロードまたは要求されていません。マップ/キャラクター/パスファインダーがないか、ステップが利用できません - 0。同一の X/Y を除外すると、セルのサイクル全体がスキップされます。X/Y が 0..65535、WorldNum が 0..255 で、abs(Zfrom-Zto)<=20 は、ロードされているカードがなくても、または異なるカード番号があっても、1 を返します。これは、ジオメトリや到達可能性を証明するものではありません。結果はローカルであり、LOS サーバー ソリューションではありません。
- CheckLosCell は、1 つのセルのロードされた Land/Static/Multi/Item をバイパスします。 ABS(rayZ-land.Z)<=20 の通行不能な土地ブロック。 Static/Multi/Item フラグは、tile.Z-2 .. tile.Z+max(1,Height)+2; の範囲でのみ有効です。許可されたカスタム ウィンドウは、Wall/Impassable/NoShoot がチェックされるまでスキップされます。 X/Y ビームはブレゼンハムを使用し、最大 4096 ステップ。 Z はサーフェス CheckWorldStep から取得され、Zto に補間されません。最終的な高さの許容差は 20 です。

<a name="entry-api-uo-checklos-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-checklos-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-checklos-1現在のセルの行---直接スクリプト"></a>
#### 1。現在のセルの行 - 直接スクリプト

**引数と実行の流れ：**

- 同一の点が許容される X/Y/マップ内を通過します。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="entry-api-uo-checklos-2-checking-adjacent-cell---script-function"></a>
#### 2。 Checking adjacent cell - script function

**引数と実行の流れ：**

- 隣接セルの高さと透過率はローカル マップから読み取られます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="entry-api-uo-checklos-3無効な座標--スクリプト-クラス"></a>
#### 3。無効な座標 — スクリプト クラス

**引数と実行の流れ：**

- 負の X は、マップを通過せずに 0 という結果で拒否されます。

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklos-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-checklos-uochecklosxfrom-yfrom-zfrom-xto-yto-zto-worldnum--uochecklosanyanyanyanyanyanyany"></a>
#### `UO.CheckLOS(xfrom, yfrom, zfrom, xto, yto, zto, worldNum)` — `UO.CheckLOS(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `xfrom` (Any), `yfrom` (Any), `zfrom` (Any), `xto` (Any), `yto` (Any), `zto` (Any), `worldNum` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-3cd9c5950d82e4d6).
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](JA-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklag"></a>

[Українська](UO-Commands-04#entry-api-uo-checklag) · [Русский](RU-UO-Commands-04#entry-api-uo-checklag) · [English](EN-UO-Commands-03#entry-api-uo-checklag) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklag) · [Français](FR-UO-Commands-03#entry-api-uo-checklag) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklag) · [Español](ES-UO-Commands-03#entry-api-uo-checklag) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklag) · [日本語](JA-UO-Commands-03#entry-api-uo-checklag) · [한국어](KO-UO-Commands-03#entry-api-uo-checklag)

<a name="entry-api-uo-checklag-uochecklag"></a>
## UO.CheckLag

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-checklag-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

割り当てられた時間内にゲームサーバーから新しい応答を受信したかどうかを確認します。ネットワーク遅延後にスクリプトを続行する前に便利です。

<a name="entry-api-uo-checklag-引数"></a>
### 引数

- `timeout` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。
- `timeoutMS` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。
- `retries` - 再試行 - 追加の繰り返し数ではなく、試行の合計数。 int に変換され、以下から 1 に制限されます。たとえば、(250、3) - 250 ミリ秒で最大 3 回の試行。応答が成功すると、チェックが早期に完了します。

<a name="entry-api-uo-checklag-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - 新しい応答を受信しました。 0 (条件が満たされていない) - リクエストは不可能か、制限時間が経過しています。単一パラメータ登録 object?実際にはこれ int を返します。これは ping 値や試行回数ではありません。

<a name="entry-api-uo-checklag-動作"></a>
### 動作

- CheckLag() は 1 回試行し、最大 10000 ミリ秒待機します。 CheckLag(timeoutMS) - 指定された期待値での 1 回の試行。 CheckLag(タイムアウト、再試行) は、成功するか試行の合計回数がなくなるまでチェックを繰り返します。
- 待機すると、ゲームのアクションを確認するのではなく、呼び出しスクリプトが遅延します。このコマンドは再接続せず、ネットワーク設定も変更しません。サーバーが echo に応答しない場合があります: 失敗自体は、接続が切断されたことを証明するものではありません。タイミングはフローのスケジューリングにも依存します。すべてのフレームでアクティブなチェックを呼び出さないでください。スクリプトを停止すると待機が中断されます。
- [UO.GetPing](JA-UO-Commands-13#entry-api-uo-getping) · [UO.CheckLag](JA-UO-Commands-03#entry-api-uo-checklag) · [UO.IsOnline](JA-UO-Commands-18#entry-api-uo-isonline)

<a name="entry-api-uo-checklag-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-checklag-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="entry-api-uo-checklag-1-checklag---1---直接スクリプト"></a>
#### 1。 CheckLag - 1 - 直接スクリプト

**引数と実行の流れ：**

- パラメーターのないフォームは、最大 10 秒まで待機することができます。 true は新鮮なエコー応答を意味します。非表示は別のコマンドによって呼び出され、ゲームの仕組みによってオーバーライドできます。

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-2-checklag--2--スクリプト関数"></a>
#### 2。 CheckLag — 2 — スクリプト関数

**引数と実行の流れ：**

- 250 — 1 回の試行を待機中、3 — 試行の合計数。成功した場合、それ以上の試行は行われません。 0 ではスクリプトは続行されません。これは、250 ミリ秒の ping 測定や追加の 3 回の繰り返しではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-3-checklag---3---シナリオクラス"></a>
#### 3。 CheckLag - 3 - シナリオクラス

**引数と実行の流れ：**

- CanContinue(timeoutMs, 試行) は最初に UO.IsOnline をチェックし、次に最新の答えをチェックします。 false と 0 は、この述語と同等です。 500 ミリ秒と 2 試行は個別に指定されます。この機能は自動再接続をトリガーしません。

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklag-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](JA-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="entry-api-uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**引数:** `timeoutMS` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="entry-api-uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**引数:** `timeout` (Any), `retries` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](JA-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-circletrans"></a>

[Українська](UO-Commands-04#entry-api-uo-circletrans) · [Русский](RU-UO-Commands-04#entry-api-uo-circletrans) · [English](EN-UO-Commands-03#entry-api-uo-circletrans) · [Deutsch](DE-UO-Commands-03#entry-api-uo-circletrans) · [Français](FR-UO-Commands-03#entry-api-uo-circletrans) · [Italiano](IT-UO-Commands-03#entry-api-uo-circletrans) · [Español](ES-UO-Commands-03#entry-api-uo-circletrans) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-circletrans) · [日本語](JA-UO-Commands-03#entry-api-uo-circletrans) · [한국어](KO-UO-Commands-03#entry-api-uo-circletrans)

<a name="entry-api-uo-circletrans-uocircletrans"></a>
## UO.CircleTrans

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-circletrans-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

アクティブなプロファイルの透明度サークル設定を読み取るか変更します。

<a name="entry-api-uo-circletrans-引数"></a>
### 引数

- `enabled` - int: 0 は無効になり、ゼロ以外の値は有効になります。引数がない場合、設定は読み取り専用になります。

<a name="entry-api-uo-circletrans-戻り値"></a>
### 戻り値

引数なし int 1/0;引数のあるフォームは null を返します。

<a name="entry-api-uo-circletrans-動作"></a>
### 動作

- プロファイルがない場合に読み取ると、0 が与えられます。プロファイルのないエントリではエラーが出力されます。プロファイルがある場合は、UseCircleOfTransparencyを変更してプロファイルを保存します。これはクライアントの視覚的なカスタマイズです。

<a name="entry-api-uo-circletrans-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-circletrans-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="entry-api-uo-circletrans-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 読んでもプロフィールは変わりません。

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-circletrans-2透明性を有効にする---スクリプト機能"></a>
#### 2。透明性を有効にする - スクリプト機能

**引数と実行の流れ：**

- 記録では透明サークルがオンのままになります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="entry-api-uo-circletrans-3以前の値を復元---スクリプト-クラス"></a>
#### 3。以前の値を復元 - スクリプト クラス

**引数と実行の流れ：**

- 保存されたフラグは、一時的な設定変更後に復元されます。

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-circletrans-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](JA-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](JA-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="entry-api-uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**引数:** `enabled` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](JA-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](JA-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadlocationlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadlocationlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadlocationlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadlocationlist)

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist"></a>
## UO.ClearBadLocationList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearbadlocationlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearBadLocationList();
```

SetBadLocation によって保存されたすべてのペアを削除します。

<a name="entry-api-uo-clearbadlocationlist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearbadlocationlist-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

<a name="entry-api-uo-clearbadlocationlist-動作"></a>
### 動作

- サーバー上のマップ、キャラクター、障害物は変更されません。アプリケーションのランタイム リストのみがクリアされます。
- すでに受信したパス配列および走行ルートの禁止スナップショットは変更されない。新しい結果を得るには、パス要求を繰り返すか、移動を再度開始します。リスト SetBadObject は個別にクリアされます。

<a name="entry-api-uo-clearbadlocationlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearbadlocationlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-1リストのクリア---直接スクリプト"></a>
#### 1。リストのクリア - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。
- 戻り値はありません。

```csharp
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-2新しい禁止セットの開始---スクリプト関数"></a>
#### 2。新しい禁止セットの開始 - スクリプト関数

**引数と実行の流れ：**

- まず、前のペアが削除され、次に新しいペアが追加されます。
- これは物理的な障害やクライアント カードの変更ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="entry-api-uo-clearbadlocationlist-3クリーニング後の繰り返し計算---シナリオ-クラス"></a>
#### 3。クリーニング後の繰り返し計算 - シナリオ クラス

**引数と実行の流れ：**

- 目標は東の 4 セル、最適化 = true、精度 = 0 です。
- クリア後​​の空の配列は、一般的な障害または検索制限が原因である可能性があります。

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadlocationlist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist--uoclearbadlocationlist"></a>
#### `UO.ClearBadLocationList()` — `UO.ClearBadLocationList()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-14ef9787c740ea3e).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadobjectlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadobjectlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadobjectlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadobjectlist)

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist"></a>
## UO.ClearBadObjectList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearbadobjectlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearBadObjectList();
```

現在のランタイムで SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。

<a name="entry-api-uo-clearbadobjectlist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearbadobjectlist-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

<a name="entry-api-uo-clearbadobjectlist-動作"></a>
### 動作

- パラメータはありません。リストが空のときに再度呼び出しても安全です。
- SetBadLocation を浄化したり、自然の障害物を除去したりするものではありません。新しい移動またはパスの要求では、クリアされたリストが使用されます。以前に開始されたルートは、独自のスナップショットを保存します。

<a name="entry-api-uo-clearbadobjectlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearbadobjectlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-1項目ルールのリセット---直接スクリプト"></a>
#### 1。項目ルールのリセット - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。通話は別の回線に記録されます。
- 結果 true/false はなく、削除されたルールの数もありません。

```csharp
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-2ルールセットの置換---スクリプト関数"></a>
#### 2。ルールセットの置換 - スクリプト関数

**引数と実行の流れ：**

- クリア後​​は任意の色のtype=0x398Cのみが追加されます。
- 半径=2は、次のルートの適切なアイテムの周囲の5×5の正方形を除外します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="entry-api-uo-clearbadobjectlist-3アプリケーション禁止完全リセット後のパス再計算---スクリプトクラス"></a>
#### 3。アプリケーション禁止完全リセット後のパス再計算 - スクリプトクラス

**引数と実行の流れ：**

- 2 つのリストは独立しています。両方のコマンドを呼び出して両方をリセットします。
- 東の 3 つの正方形はターゲットの例です。マップの通行可能性、高度、探索限界は維持されます。空の配列も有効な結果です。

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadobjectlist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist--uoclearbadobjectlist"></a>
#### `UO.ClearBadObjectList()` — `UO.ClearBadObjectList()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8c66bd14721298cc).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearchatuserignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearchatuserignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearchatuserignore) · [English](EN-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearchatuserignore) · [日本語](JA-UO-Commands-03#entry-api-uo-clearchatuserignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearchatuserignore)

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore"></a>
## UO.ClearChatUserIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearchatuserignore-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearChatUserIgnore();
```

大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。

<a name="entry-api-uo-clearchatuserignore-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearchatuserignore-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clearchatuserignore-動作"></a>
### 動作

- フィルターを削除しても、履歴エントリは削除されず、AddJournalIgnore テキスト フィルターはキャンセルされません。

<a name="entry-api-uo-clearchatuserignore-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearchatuserignore-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。

```csharp
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- ベンダーに代わってメッセージの表示を再度有効にします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="entry-api-uo-clearchatuserignore-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearchatuserignore-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](JA-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearclassmask"></a>

[Українська](UO-Commands-04#entry-api-uo-clearclassmask) · [Русский](RU-UO-Commands-04#entry-api-uo-clearclassmask) · [English](EN-UO-Commands-03#entry-api-uo-clearclassmask) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearclassmask) · [Français](FR-UO-Commands-03#entry-api-uo-clearclassmask) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearclassmask) · [Español](ES-UO-Commands-03#entry-api-uo-clearclassmask) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearclassmask) · [日本語](JA-UO-Commands-03#entry-api-uo-clearclassmask) · [한국어](KO-UO-Commands-03#entry-api-uo-clearclassmask)

<a name="entry-api-uo-clearclassmask-uoclearclassmask"></a>
## UO.ClearClassMask

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearclassmask-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

現在のスクリプト ランタイムの 1 つのカスタム機器ルールまたはすべてのルールを削除します。セットを再構成する前、または一時的な優先順位を無効にする前に役立ちます。

<a name="entry-api-uo-clearclassmask-引数"></a>
### 引数

- `name` — SetClassMask に渡されるオプションの名前。大文字と小文字は重要ではありません。引数を指定しないと、このランタイムのすべてのルールが削除されます。これは優先文字列ではありません。「mage|tank」はここでは許可されません。一度に 1 つずつ削除するか、引数なしで呼び出します。

<a name="entry-api-uo-clearclassmask-戻り値"></a>
### 戻り値

int — 削除されたルールの数。名前 1 は削除を意味し、0 - そのようなルールはありませんでした。引数がない場合、ブール型フラグではなく、0..N が返されます。したがって、全体的な結果を true ではなく > 0 と比較してください。

<a name="entry-api-uo-clearclassmask-動作"></a>
### 動作

- すでに送信された攻撃はキャンセルされず、スクリプトも停止されません。キャラクターの装備は変更されません。
- 削除されると、名前は次の AttackNearest には不明のままになります。 classMask からも削除するか、再度登録してください。不明な名前はすべての選択をブロックします。
- 他の人のランタイムとルールは影響を受けません。クラスを使用しない通常の検索の場合は、空の必須服装セットではなく、classMask=-1 を使用します。

<a name="entry-api-uo-clearclassmask-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearclassmask-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-clearclassmask-1一時クラスを削除し残りの-1-つである直接スクリプトを使用します"></a>
#### 1。一時クラスを削除し、残りの 1 つである直接スクリプトを使用します。

**引数と実行の流れ：**

- 除去しても武器が切り替わったり、戦闘が終了したりすることはありません。さらなる分類を変更するだけです。

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-2別のタスクのすべてのルールを再作成する---スクリプト関数"></a>
#### 2。別のタスクのすべてのルールを再作成する - スクリプト関数

**引数と実行の流れ：**

- 削除されました — 削除されたルールの数。新しいセットは、クライアントを再起動せずに、同じランタイムで作成されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-3ルールをリセットし通常の即時ターゲット---シナリオ-クラスに移動します"></a>
#### 3。ルールをリセットし、通常の即時ターゲット - シナリオ クラスに移動します。

**引数と実行の流れ：**

- リモート名を渡さないでください。結果は 0 になります。 -1 は衣服のみを無効にします。他のフィルターは引き続き機能します。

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearclassmask-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](JA-Runtime-Helpers-B#helper-b0630efda832f0ad).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](JA-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="entry-api-uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**引数:** `name` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](JA-Runtime-Helpers-4#helper-40c20bfd791b7655).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](JA-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](JA-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearcontextmenu"></a>

[Українська](UO-Commands-04#entry-api-uo-clearcontextmenu) · [Русский](RU-UO-Commands-04#entry-api-uo-clearcontextmenu) · [English](EN-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Français](FR-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Español](ES-UO-Commands-03#entry-api-uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearcontextmenu) · [日本語](JA-UO-Commands-03#entry-api-uo-clearcontextmenu) · [한국어](KO-UO-Commands-03#entry-api-uo-clearcontextmenu)

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu"></a>
## UO.ClearContextMenu

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearcontextmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearContextMenu();
```

現在のローカル コンテキスト メニュー モデルを削除します。

<a name="entry-api-uo-clearcontextmenu-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearcontextmenu-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clearcontextmenu-動作"></a>
### 動作

- モデルがある場合は、ServerMenus.Context で Dispose を呼び出します。次のリクエストの後に新しいサーバー メニューが表示される場合があります。ここはCloseMenuではありません。

<a name="entry-api-uo-clearcontextmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearcontextmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- 現在のローカル コンテキスト メニュー モデルを削除します。

```csharp
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- スナップショットの読み取り後にローカル コンテキスト メニューを削除します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="entry-api-uo-clearcontextmenu-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearcontextmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fcfa5ca733504de5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](JA-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfigures"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfigures) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfigures) · [English](EN-UO-Commands-03#entry-api-uo-clearfigures) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfigures) · [Français](FR-UO-Commands-03#entry-api-uo-clearfigures) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfigures) · [Español](ES-UO-Commands-03#entry-api-uo-clearfigures) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfigures) · [日本語](JA-UO-Commands-03#entry-api-uo-clearfigures) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfigures)

<a name="entry-api-uo-clearfigures-uoclearfigures"></a>
## UO.ClearFigures

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearfigures-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearFigures();
```

すべてのカスタム マップ形状とそのランタイム エントリを削除します。

<a name="entry-api-uo-clearfigures-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearfigures-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clearfigures-動作"></a>
### 動作

- WorldMapGump.ClearBadNewbieMapFigures と状態.MapFigures をクリアします。ベースマップとUserStaticsは変更されません。
- ClearBadNewbieMapFigures は、進行中の WorldMapGump の静的コレクションをクリアし、その後コマンドは MapFigures の実行時状態をクリアします。このクリーンアップの範囲は、呼び出し元のスクリプトの名前だけでなく、クライアント コレクション全体によって決まります。
- 通常のカスタム マップ ラベル (userMarkers.usr) は保持されます。

<a name="entry-api-uo-clearfigures-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearfigures-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- すべてのカスタム マップ形状とそのランタイム エントリを削除します。

```csharp
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 現在のマップのローカル形状を作成してから、すべてのカスタム形状を削除します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="entry-api-uo-clearfigures-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfigures-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](JA-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


