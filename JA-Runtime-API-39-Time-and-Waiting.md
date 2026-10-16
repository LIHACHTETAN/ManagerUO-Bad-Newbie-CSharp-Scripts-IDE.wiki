[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# ランタイム API - 時間と待機時間

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](JA-UO-Topic-magic#uo-addrecall)

[魔法](JA-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](JA-UO-Topic-scripts-runtime#uo-callsub)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

RegisterRoutine(名前、ハンドラー) を介して、現在の実行に以前に登録された C# デリゲートを起動します。この呼び出しは、ヘルパーが完了する前に制御を返します。登録された 1 つのタスクをそれ自体に課すことはできません。


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](JA-UO-Topic-client-connection#uo-connectedtime)

[クライアントと接続](JA-UO-Topic-client-connection)

キャラクターがワールドに最後に成功したときのカレンダー スタンプを返します。同じタスクを続行する前に待機中または一時停止中に接続が変更されたかどうかを理解するのに役立ちます。


<a id="api-uo-date"></a>
### [UO.Date](JA-UO-Topic-scripts-runtime#uo-date)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

コンピューターのローカルカレンダーの日付をYYMMDDという数値で読み取ります。毎日の一連のアクティビティに名前を付けたり、日付の変更を検出したりするのに役立ちます。


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](JA-UO-Topic-client-connection#uo-disconnectedtime)

[クライアントと接続](JA-UO-Topic-client-connection)

最後にゲーム接続が失われたときのカレンダー スタンプを返します。これは切断を診断し、接続が完了するまでの時間を見積もるために必要であり、ログイン試行回数を決定するために必要ではありません。


<a id="api-uo-exec"></a>
### [UO.Exec](JA-UO-Topic-scripts-runtime#uo-exec)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

テキスト ゲーム コマンドを実行するか、登録された C# デリゲートまたはロードされた C# ファイルを実行します。


<a id="api-uo-getping"></a>
### [UO.GetPing](JA-UO-Topic-client-connection#uo-getping)

[クライアントと接続](JA-UO-Topic-client-connection)

ゲームサーバーの応答遅延を読み取ります。引数を指定しないと、最後の次元が使用されます。タイムアウトを指定すると、新しい応答が要求されます。


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](JA-UO-Topic-movement#uo-getrunmounttimer)

[移動](JA-UO-Topic-movement)

馬の 1 つの走行ステップの設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](JA-UO-Topic-movement#uo-getrununmounttimer)

[移動](JA-UO-Topic-movement)

設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](JA-UO-Topic-scripts-runtime#uo-getscriptname)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

アクティブな実行の表示名を読み取ります。


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](JA-UO-Topic-scripts-runtime#uo-getscriptscount)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

このクライアントでのアクティブな実行をカウントします。


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](JA-UO-Topic-scripts-runtime#uo-getscriptslist)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

現在の数値スクリプトインデックスを返します。


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](JA-UO-Topic-scripts-runtime#uo-getscriptstate)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

実行ステータスをインデックスで読み取ります。


<a id="api-uo-hide"></a>
### [UO.Hide](JA-UO-Topic-client-ui#uo-hide)

[Client UI](JA-UO-Topic-client-ui)

引数を指定しないと、十字線で項目または文字をローカルに非表示にすることができます。 Hide(serial) は、クライアント側で指定されたロードされたオブジェクトを非表示にします。自分自身を隠すことはできません。サーバー オブジェクトは削除されず、非表示スキルも適用されません。サーバーの更新により、オブジェクトが再び表示される可能性があります。

<a id="api-uo-linetime"></a>
### [UO.LineTime](JA-UO-Topic-journal#uo-linetime)

[Journal](JA-UO-Topic-journal)

選択したログ エントリのカレンダー タイムスタンプを返します。


<a id="api-uo-openide"></a>
### [UO.OpenIDE](JA-UO-Topic-client-ui#uo-openide)

[Client UI](JA-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](JA-UO-Topic-scripts-runtime#uo-pauseresumescript)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

1 つのアクティブな実行の手動一時停止を切り替えます。現在の進行状況を失うことなく、マイニングや別の手順を一時的に停止するために使用します。


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[移動](JA-UO-Topic-movement)

馬に乗って走るときのステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[移動](JA-UO-Topic-movement)

歩く歩幅の間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](JA-UO-Topic-scripts-runtime#uo-setscriptname)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

1 つのアクティブな実行の表示名を変更します。リスト内で実行中のタスクと GetScriptName を介して実行中のタスクを区別するのに役立ちます。


<a id="api-uo-startscript"></a>
### [UO.StartScript](JA-UO-Topic-scripts-runtime#uo-startscript)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](JA-UO-Topic-scripts-runtime#uo-stopallscripts)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](JA-UO-Topic-scripts-runtime#uo-stopscript)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

一時停止中のものも含め、1 つのアクティブな起動のキャンセルを要求します。この実行を後で続行するのではなく、完了する必要がある場合に使用します。


<a id="api-uo-subexists"></a>
### [UO.SubExists](JA-UO-Topic-scripts-runtime#uo-subexists)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

指定された名前の C# デリゲートが現在の実行に登録されているかどうかを確認します。これは、リフレクションを通じて任意のメソッドを自動的に検索することなく、特定のセッションのコールバック関数のレジストリです。明示的にロードされたファイル入力には、キーによってアクセスすることもできます。


<a id="api-uo-terminate"></a>
### [UO.Terminate](JA-UO-Topic-scripts-runtime#uo-terminate)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](JA-UO-Topic-scripts-runtime#uo-time)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

数値 HHMMSS を使用してコンピューターのローカル時刻を読み取ります。持続時間を測定するためではなく、許容動作時間を選択するのに便利です。


<a id="api-uo-timer"></a>
### [UO.Timer](JA-UO-Topic-scripts-runtime#uo-timer)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

現在のランタイムの実行時間を 10 分の 1 秒単位で読み取ります。独自の遅延やアクションマークに適しています。


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](JA-UO-Topic-client-ui#uo-updatefigure)

[Client UI](JA-UO-Topic-client-ui)

既存のローカル マップ図の説明を置き換えます。


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

指定された時間、スクリプトの実行を一時停止します。

<a id="api-uo-waiting"></a>
### [UO.Waiting](JA-UO-Topic-scripts-runtime#uo-waiting)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

準備された応答がターゲット キューに残っているかどうかを確認します。
