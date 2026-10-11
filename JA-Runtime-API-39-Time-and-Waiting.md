[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# ランタイム API - 時間と待機時間

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](JA-UO-Topic-magic#uo-addrecall)

[魔法](JA-UO-Topic-magic)

このコマンドは、標準のオブジェクト Runbook に再コールチャージを追加するために使用されます。

<a id="api-uo-callsub"></a>
### [UO.CallSub](JA-UO-Topic-scripts-runtime#uo-callsub)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

プロシージャ名をスクリプト マネージャーに渡して実行します。プロシージャはクライアントからアクセスできる必要があります。 SubExists で存在を確認できます。名前の代わりにプログラム本体を受け入れません。

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](JA-UO-Topic-client-connection#uo-connectedtime)

[クライアントと接続](JA-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](JA-UO-Topic-scripts-runtime#uo-date)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

YYMMDD 形式の数値を返します。ここで、DD は日、MM は月、YY は年です (今後数年間は 2 桁のうちの 1 桁のみです)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](JA-UO-Topic-client-connection#uo-disconnectedtime)

[クライアントと接続](JA-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](JA-UO-Topic-scripts-runtime#uo-exec)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

読み込まれたスクリプト ファイルで、name 関数を実行します。

<a id="api-uo-getping"></a>
### [UO.GetPing](JA-UO-Topic-client-connection#uo-getping)

[クライアントと接続](JA-UO-Topic-client-connection)

引数を指定しないと、接続統計から保存されている ServerPing を返します。タイムアウトのあるフォームは、クライアント接続を介して ping テストを開始し、ミリ秒単位で指定された時間まで応答を待ちます。任意のノードに ping を送信する別の機能 ICMP と混同しないでください。

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](JA-UO-Topic-movement#uo-getrunmounttimer)

[移動](JA-UO-Topic-movement)

(馬などに乗って) 乗って走っているときのステップ間の遅延 (ミリ秒単位) を返します。

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](JA-UO-Topic-movement#uo-getrununmounttimer)

[移動](JA-UO-Topic-movement)

Move* 関数と Step* 関数で使用される、徒歩 (乗り物なし) で実行するときのステップ間の遅延 (ミリ秒単位) を返します。

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](JA-UO-Topic-scripts-runtime#uo-getscriptname)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](JA-UO-Topic-scripts-runtime#uo-getscriptscount)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](JA-UO-Topic-scripts-runtime#uo-getscriptslist)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](JA-UO-Topic-scripts-runtime#uo-getscriptstate)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](JA-UO-Topic-client-ui#uo-hide)

[Client UI](JA-UO-Topic-client-ui)

引数を指定しないと、十字線で項目または文字をローカルに非表示にすることができます。 Hide(serial) は、クライアント側で指定されたロードされたオブジェクトを非表示にします。自分自身を隠すことはできません。サーバー オブジェクトは削除されず、非表示スキルも適用されません。サーバーの更新により、オブジェクトが再び表示される可能性があります。

<a id="api-uo-linetime"></a>
### [UO.LineTime](JA-UO-Topic-journal#uo-linetime)

[Journal](JA-UO-Topic-journal)

JournalTimestamp を介して、見つかったログ行のタイムスタンプを返します。文字列が見つからない場合 - 0。これは待ち時間の長さではありません。単位は、このランタイムのログのタイムスタンプに対応します。

<a id="api-uo-openide"></a>
### [UO.OpenIDE](JA-UO-Topic-client-ui#uo-openide)

[Client UI](JA-UO-Topic-client-ui)

C# エディタを開きます。引数を指定しないと、通常のエディタ ウィンドウが開きます。パス付き - 指定されたファイル。相対パスは Autoload ディレクトリから解決され、絶対パスは直接使用されます。

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](JA-UO-Topic-scripts-runtime#uo-pauseresumescript)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[移動](JA-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[移動](JA-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](JA-UO-Topic-scripts-runtime#uo-setscriptname)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](JA-UO-Topic-scripts-runtime#uo-startscript)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](JA-UO-Topic-scripts-runtime#uo-stopallscripts)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](JA-UO-Topic-scripts-runtime#uo-stopscript)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](JA-UO-Topic-scripts-runtime#uo-subexists)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

マネージャー C# が指定された名前のプロシージャを見つけた場合は 1 を返し、それ以外の場合は 0 を返します。手順の存在は、それがすでに実行されていることを意味するものではありません。

<a id="api-uo-terminate"></a>
### [UO.Terminate](JA-UO-Topic-scripts-runtime#uo-terminate)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

マネージャー C# が名前で見つけたプロシージャを停止します。それが存在しない場合は何も行いません。このコマンドは Windows をシャットダウンしたり、クライアント全体を閉じたりしません。

<a id="api-uo-time"></a>
### [UO.Time](JA-UO-Topic-scripts-runtime#uo-time)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

HHMMSS 形式の数値を返します。ここで、SS は秒、MM は分、YY は時間です。

<a id="api-uo-timer"></a>
### [UO.Timer](JA-UO-Topic-scripts-runtime#uo-timer)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

実行時からの時間を 10 分の 1 秒単位で int として返します。差10 は約 1 秒に相当します。 UO のない Timer() とは異なり、秒を double として返します。非常に長期間の動作では、値は int の範囲に制限されます。

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](JA-UO-Topic-client-ui#uo-updatefigure)

[Client UI](JA-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

指定された時間、スクリプトの実行を一時停止します。

<a id="api-uo-waiting"></a>
### [UO.Waiting](JA-UO-Topic-scripts-runtime#uo-waiting)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

UO.Wait* コマンド (WaitTargetObject など)、または Cast 'Flame' などのいずれかの十字線トラップが設定されているかどうかを決定します。
