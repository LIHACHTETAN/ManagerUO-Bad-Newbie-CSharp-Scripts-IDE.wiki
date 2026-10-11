[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-スクリプトエンジン

ソースコードはRoslynをコンパイルします。コンパイルされたスクリプトは、通常の .NET 10/CoreCLR を実行します。


準備されたコードは複数のセッションにわたって使用できますが、ゲーム オブジェクトと引数は実行ごとに個別に渡されます。コンパイル キャッシュは文字をマージしません。

元に戻すポイントは、制御されたステートメントとループに追加されます。 `finally` はリソース解放を保存します。キャンセルをサポートしていないブロックしているサードパーティ通話は、自動的にはキャンセル可能になりません。長時間待機する場合は `WaitAsync` を使用し、ネイティブの非同期操作の場合は `Cancellation` を渡します。

動的にコンパイルされたスクリプトには、通常の .NET コードの機能があります。ファイルとゲーム API のアクセス許可は、ローカル プロセスと選択したセッションによって決まります。

キャンセルリクエストは協力的です。 `Cancellation` 転送なしの `Task.Delay`、キャンセルサポートなしでサードパーティのタスクとライブラリ呼び出しを待機している場合は、`Stop` を押した後も続行できます。キャンセル要求が行われると、その実行に関するさらなるゲーム活動は禁止されます。これは、.NET コードを直ちに終了させるものではありません。
