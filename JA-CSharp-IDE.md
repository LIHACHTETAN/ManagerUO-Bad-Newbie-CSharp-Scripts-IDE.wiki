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

制御された実行ポイントとの対話を一時停止および停止します。サードパーティ ライブラリへの任意のブロック呼び出しには、ネイティブのキャンセル サポートが必要です。任意のサードパーティ メソッドの開始と終了、ローカル変数の監視、および任意の式の評価には、別個の CLR デバッガが必要です。これらの可能性はここでは実装されていません。行ごとの `Step` は、完全な `StepInto`/`StepOut` とみなされるべきではありません。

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
