[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

Monaco エディタは Eclipse Theia シェルで実行されます。 Roslyn は、コンパイル チェック、現在のスニペット置換ヒント、ホバー タイプ情報、定義へのジャンプ、ファイル構造、およびオーバーロード シグネチャを提供します。

## 作成、開いて保存

|フォーマット |使い方 |
| --- | --- |
| `.csx` | C# - 現在のゲームセッションのシナリオ。 `UO`、`Args`、`Cancellation`、`WaitAsync`、`Checkpoint`がご利用いただけます。 |
| `.cs` |名前空間とクラスを備えた典型的な完全な C# プログラム: `ICSharpScript`、`Main`、またはトップレベル演算子。 |
| `.csproj` | `NuGet`、`ProjectReference` を使用して SDK をプロジェクトし、通常のビルド/実行を行います。 |
| `.sln`、`.slnx` |ワークスペース テキスト ファイル: 開いて保存します。これらは実行するスタンドアロン スクリプトではありません。 |
| `.dll` | 実行可能なスクリプトのエントリポイントを持つマネージドアセンブリは成果物として実行できます。エントリポイントのないライブラリは Reference/HintPath または #r で参照します。Compile 後は .dll.csharp.json と依存ファイルも一緒に移してください。 |
| `.cse` | 保護されたスクリプト：Run はパスワードなしで動作し、保護の作成と Decrypt によるソース復元にはパスワードが必要です。 |
|他のテキスト形式 |強制的に `.csx` に名前を変更することなく、元の拡張子を使用して作成、開いて、保存します。 |
|バイナリ形式 |利用可能な表示または関連アプリケーション。バイナリデータをデコードしたり、C#-text として保存しないでください。 |

## スクリプトの操作

- 選択した形式のファイルを作成するか、既存のファイルを開きます。
- `Validate` はコンパイルエラーを示します。
- `Run` は、現在のセッションでサポートされているスクリプトまたはプロジェクトを実行します。
- `Pause`/`Resume` は現在の実行を制御します。 `Stop` はキャンセルを要求します。
- `UO.` の後のツールチップには、変数 - C# タイプのメンバーの後にゲーム メソッドが表示されます。ホバーすると、タイプと署名に関する情報が表示されます。定義に移動すると、対応するコードの場所が開きます。

## ソースコード行ごとのデバッグ

`.csx` と通常の `.cs` では、最初の実行可能行、現在のファイルと行で停止、ブレークポイント、`Pause`/`Continue`、次の行に移動 (`Step`)、キャンセル (`Stop`) が利用可能です。

一時停止と停止はソースのチェックポイントで反映されます。外部ライブラリのブロッキング呼び出しには、そのライブラリ側のキャンセル対応が必要です。`Step` は計測用コードが挿入された次のソース行へ進みます。任意の `StepInto`／`StepOut` にはマネージドデバッガが必要です。

## 選択した実行の変数スナップショット

`Locals` と C# ソースのフィールド・定数には、実行中の計測用コードがチェックポイントで記録したスナップショットが表示されます。実際の実行とソースフレームを選択してください。他のスクリプトが並行して動いていても、値はその実行だけに属します。一時停止中のスナップショットは固定され、実行終了後も最後に取得した値が保持されます。

プレビューはコピーしたデータを使い、ユーザー定義の getter、列挙子、`ToString`、任意の式を実行しません。表示対象はソースフレームであり、CLR スタック全体ではありません。ポインター、`ref`、ref-like 型、未取得の値は利用不可と表示されます。`Watch` は選択した C# スコープで取得済みの識別子だけを読み取ります。`count + 1` のような式やメソッド呼び出しは評価しません。

完全な `inspection.csx` の例です。Debug を開始し、`UO.Print` にブレークポイントを設定します。`count`、`state`、`limit` を確認し、`Watch` には `count` などの取得済みの名前を入力してください。

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## 今回の起動試行のエラー

読み込んだスクリプトのエラーは、終了後や編集後も次の起動試行まで保持されます。新しい試行では所有元ファイルの以前のエラーだけを消し、今回のエラーを表示します。実行が成功すると、そのファイルの一覧は空になります。プロジェクトでは、別のソースファイルにあるエラーも起動した `.csproj` に属します。アンロードすると所有元のエラーが消え、他のスクリプトのエラーは残ります。古い実行や検証から遅れて届いた結果は破棄されます。一度も起動していない文書では、通常のエディター検証が継続します。

エディタファイルと自動実行セットは別々に管理されます。次回マネージャー プロファイルを開始するときに実行するには、サポートされているスクリプトをこのプロファイルのスクリプト セットに保存します。

[プログラム構造](JA-CSharp-Structure) · [マニュアル C#](JA-CSharp-Language-Manual) ​​· [完全なリファレンス C#](JA-CSharp-Complete-Reference) · [ゲームコマンド](JA-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
通常の `.cs` または `.csproj` では、アセンブリに `ICSharpScript` が含まれていても `Main` またはトップレベルステートメントが優先されます。実行可能なエントリポイントがない場合は、パブリックで非抽象、パブリックな引数なしコンストラクターを持つ `ICSharpScript` クラスを 1 つ提供してください。通常のコードでは渡されたコンテキストまたは `CSharpScriptContext.Current` 経由でゲーム API を使用し、未宣言のグローバル変数 `UO` は提供されません。
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [C# のコンパイルと逆コンパイル](JA-CSharp-Compile-and-Decompile)
- [保護された C# スクリプトとパスワード](JA-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client と Full_Client は C# スクリプトと AutoLoad に対応し、Manager と同じゲームセッションを共有します。ゲーム画面を閉じて再度開いても、接続と実行中のスクリプトは維持されます。組み込みの C# Scripts IDE は Full_Client で利用できます。通常の Client では Manager と Macros からスクリプトを操作し、Bad Newbie で C# と AutoLoad を有効または無効にできます。


[Info / Hide / Mount / Global](JA-Information-and-Shared-Globals)

[コマンドのモードとオフライン IDE](JA-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

Manager ではキャラクター一覧の下にあるスクリプトタブでデバッグを開きます。実際に実行されたネイティブ UO コマンド、引数、結果、エラーを表示し、行を選択すると引数を確認できます。パネルを開くと観察が始まり、スクリプトの再起動は不要です。UO.Wait など C# が直接処理する操作は一覧に表示されない場合があります。スクリプト出力は別に表示されます。

<!-- CSHARP-ENTRY-SELECTION -->
## Main と選択ファイル

.csx にはコマンドを直接記述します。実行一覧の Main はメイン実行を表します。.cs ではトップレベルステートメント、static Main、ICSharpScript を使用できます。Start、Pause、Stop は選択したファイルと実行が対象です。読み込み済みでも未実行のファイルは一時停止・停止できません。


<!-- CSHARP-COMPILER-SAFETY -->
## 有効な C# コードを変数表示より優先する

C# の規則はユーザーの元のソースコードに対して確認されます。本来のコンパイラエラーは元のファイル、行、列を保持し、変数表示用に生成されたコードが有効なコードにエラーを持ち込むことはありません。

ローカル定数は、宣言後に現在のスコープで読み取りが許可される場合だけスナップショットに含まれます。取得できない値は省略され、後のチェックポイントで表示される場合があります。フィールド定数には通常の C# の規則が適用されます。

変数表示が構文と互換性を持たない場合、値を読み取らずにコンパイルを再試行します。正しく挿入できる実行制御のチェックポイントは維持されます。最終手段では生成による変換を行わず元の C# を使用します。このモードには C# のローカル変数やフィールドのスナップショットも、`Pause`/`Step` 用のソースコードのチェックポイントもありません。`UO.SetGlobal`/`UO.GetGlobal` の共有ストアはローカル変数の表示とは独立しています。

次の完全な `.csx` 例は `5` を表示します。デバッガーはローカル定数 `limit` を宣言前に読み取りません。

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## 大きなファイルと値の確認

`.cs` と `.csproj` は通常の完全な C# のままです。変数のスナップショットを繰り返すと生成コードが過度に増える場合、省略するのは任意の値取得だけです。この軽量モードでも実行チェックポイント、ブレークポイント、Pause/Step/Stop は維持され、ソースの長さ・構文・実行は制限されません。ローカル変数やフィールドを表示できない場合がありますが、前回の実行値で代用しません。`UO.SetGlobal`/`UO.GetGlobal` による共有 UO 値は独立して利用できます。

## エラーの読み方

Problems、エディターのヒント、詳細メッセージには、実際のエラーコードと原文、ファイル、行、列が保持されます。原因、根拠のある期待内容、例は選択した言語で表示されます。対応するソースのスナップショットがある場合のみトークンを表示します。現在の編集行は検査時から変わっている可能性があります。例はエラーの種類を説明するもので、自動修正を保証しません。ネイティブエラーは元の種類を保ち、文中に `CSxxxx` があってもコンパイラーエラーにはなりません。

## 明示的に開いたスクリプト

明示的に読み込んだサブフォルダーのファイルは、カタログ更新後も実行可能な Main を保持します。ワークスペースの索引作成だけで他の文書を読み込んだり実行したりしません。カタログ更新は読み込み解除の命令ではありません。

## 独立した2つのプロシージャ設定

これらの API オプションはスクリプトの実行コンテキストに属します。画面の 3 つのチェックボックスには別の [AutoLoad の起動ルール](JA-AutoLoad-and-Macros#autoload-launch-rules) が適用されます。

管理機能が新しいプロシージャの受付を確認します。true では他のプロシージャが実行中、一時停止中、停止処理中の場合に受付を拒否します。既存の実行は終了させません。

同じファイルの管理対象プロシージャは取り消し可能な受付キューを使います。待機はゲームスレッドを止めません。通常の直接 C# メソッド呼び出しの意味は変わりません。

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

GUI の C# IDE チェックボックスはエディターを制御し、エンジン実行は制御しません。Manager による明示的なセッションモジュール許可は別の制御です。

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## 独立した C# 言語の例

ローカルの Client と Full_Client ソースには、`Project_Client/tests/CSharpLanguageSemantics/Scripts` と `Project_Full/tests/CSharpLanguageSemantics/Scripts` に読みやすい独立した22本のプログラムがあります。期待結果は `language-cases.json` に記載されています。ソースまたはシリアル化したコンパイル済み形式と、観察の有効・無効を組み合わせた88ケースです。具体的な言語の例であり、すべてのプログラムや .NET API 全体の検証を意味しません。

<!-- CSHARP-CANCELLATION-CLEANUP -->
## CLR のキャンセルハンドラー

標準の CancellationToken.Register と UnsafeRegister の直接呼び出しでは、ブロック形式と式形式の callback、メソッドグループ、delegate 変数の cleanup を保持します。他の通常のスクリプト処理は引き続き Stop に従います。

登録用 delegate、dynamic、リフレクション、外部ライブラリ、式ツリーを使う間接登録は自動的に書き換えません。2番目の完全な例のように、callback に ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup を明示的に適用できます。これは cleanup API であり、別の言語構文ではありません。

Stop 後も UO ゲームコマンドはブロックされます。CLR cleanup はリソースの解放を完了できます。CancelAsync は async void callback の完了を待ちません。その継続処理は別の CLR 処理です。

直接登録の例。キャンセル時にプログラムの隣へ cleanup-direct.log を作成します。

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

間接的な登録呼び出し用の明示的なラッパー。cleanup-indirect.log もプログラムの隣に保存します。

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## 実行状態とゲーム設定

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

GUI の C# IDE チェックボックスはエディターを制御し、エンジン実行は制御しません。Manager による明示的なセッションモジュール許可は別の制御です。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

[ゲームセッションと再接続](JA-Sessions-and-Reconnect) · [エラー番号と対処方法](JA-Errors)
