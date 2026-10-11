[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# ランタイム API — ターゲットと全体

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](JA-UO-Topic-targeting#uo-canceltarget)

[Targeting](JA-UO-Topic-targeting)

現在のターゲット カーソルがアクティブな場合、それをオーバーライドします。

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](JA-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](JA-UO-Topic-targeting)

現在のターゲットトラップをキャンセルします(WaitTargetObject、WaitTargetXYZ、WaitTargetTileなどで設定)

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](JA-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](JA-UO-Topic-targeting)

ユーザーのローカル アイテム/キャラクター選択十字線を開きます。前回の応答をリセットします。これはサーバーの照準や自動ターゲットではありません。 ClientTargetResponsePresent/WaitForClientTargetResponse の後に、ClientTargetResponse を通して結果を読み取ります。土地の選択は目的とはみなされません。前のリクエストの古いコールバックは無視されます。

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](JA-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](JA-UO-Topic-targeting)

ユーザーのローカルサイトを開き、タイルとオブジェクトを選択できるようにします。答えは ClientTargetResponse を通じて取得されます。新しいリクエストは古いレスポンスをリセットします。

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](JA-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](JA-UO-Topic-targeting)

配列 [serial, graphic, x, y, z] のコピーを返します。接地/静的の場合、serial は 0 と等しくなります。回答の前に、キャンセルまたは不適切な選択があった場合、配列は空になります。まず長さを確認してください。選択が完了したという事実は、5 つの要素を保証するものではありません。

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](JA-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](JA-UO-Topic-targeting)

最後のユーザー選択のコールバックがすでに完了している場合は 1 を返し、そうでない場合は 0 を返します。完了はキャンセルを意味する場合があります。 ClientTargetResponse()の長さを別途ご確認ください。

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](JA-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](JA-UO-Topic-targeting)

ターゲットのトラップが現在準備されている場合、つまり、以前の呼び出し WaitTargetObject、WaitTargetSelf、WaitTargetLast、WaitTargetTile、WaitTargetXYZ、WaitTargetType、または WaitTargetGround がターゲットへの応答をキューに入れていて、まだ機能していない場合は、true を返します。

<a id="api-uo-target"></a>
### [UO.Target](JA-UO-Topic-targeting#uo-target)

[Targeting](JA-UO-Topic-targeting)

オーバーロードが異なれば、実行される操作も異なります。 Target() は、現在/準備されているターゲットをキャンセルします。 Target(object) は、WaitTargetObject と同様にオブジェクトをキューに入れます。 Target(targetKey,target) は、明示的なターゲット ID を含むプロトコル応答を送信します。 target には、serial、名前付きオブジェクト、または文字列「lasttile」を指定できます。 7 つの引数は、targetKey、オブジェクト、targetType、graphic/type、x、y、z を指定します。 targetType=0 — オブジェクト、1 — セル。通常のスクリプトの場合、WaitTargetObject/WaitTargetTile が推奨されます。低レベル フォームの場合、targetKey はサーバー リクエストと一致する必要があります。

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](JA-UO-Topic-targeting#uo-targetbyresource)

[Targeting](JA-UO-Topic-targeting)

リソースタイプを持つ指定されたオブジェクトをターゲットとして、「リソースによるターゲット」パケットをサーバーに送信します。

<a id="api-uo-targetid"></a>
### [UO.TargetID](JA-UO-Topic-targeting#uo-targetid)

[Targeting](JA-UO-Topic-targeting)

現在のターゲット カーソルの ID を返します。

<a id="api-uo-targeting"></a>
### [UO.Targeting](JA-UO-Topic-targeting#uo-targeting)

[Targeting](JA-UO-Topic-targeting)

サーバー/クライアント ターゲティング エンジン TargetManager が現在アクティブな場合は 1 を返し、それ以外の場合は 0 を返します。このチェックでは、ターゲットを選択したり、応答をキューに入れたりしません。

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](JA-UO-Topic-targeting#uo-targetpresent)

[Targeting](JA-UO-Topic-targeting)

サーバー/クライアント ターゲティング エンジン TargetManager が現在アクティブな場合は 1 を返し、それ以外の場合は 0 を返します。このチェックでは、ターゲットを選択したり、応答をキューに入れたりしません。

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](JA-UO-Topic-targeting#uo-targettoobject)

[Targeting](JA-UO-Topic-targeting)

このビルドでは、WaitTargetObject を呼び出し、serial を応答キューに入れます。したがって、チームはサーバーのサイトが表示される前でも応答を準備できます。戻り値はありません。応答を送信しても、サーバー アクションの成功は保証されません。

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](JA-UO-Topic-targeting#uo-targettotile)

[Targeting](JA-UO-Topic-targeting)

応答 type,x,y,z を WaitTargetTile 経由でサーバーターゲットのキューに入れます。 TargetToTile という名前は、必ずしも即時対応を意味するものではありません。まだ視界がない場合でも、対応は準備されたままです。

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](JA-UO-Topic-targeting#uo-targettoxyz)

[Targeting](JA-UO-Topic-targeting)

graphic/type=0 を使用して、x、y、z 座標をサーバーサイトへの応答キューに配置します。画面ピクセルではなく、ゲーム マップ座標が使用されます。

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](JA-UO-Topic-targeting#uo-tickstarget)

[Targeting](JA-UO-Topic-targeting)

対応するコマンドでターゲットが準備された時点で保存されている UO.Timer の値を返します。単位は 10 分の 1 秒です。 ID の光景ではありません。

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](JA-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](JA-UO-Topic-targeting)

ユーザーが最後のローカル選択を完了するまで待機します: 1 - コールバックの受信、0 - タイムアウト。パラメータはミリ秒単位、ポーリングステップは25 ミリ秒以下です。キャンセルするとリクエストも終了するため、ClientTargetResponse() 配列を確認してください。

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](JA-UO-Topic-targeting#uo-waitfortarget)

[Targeting](JA-UO-Topic-targeting)

サーバーの十字線が表示されるまで、指定されたミリ秒数を超えて待機しません。スコープが存在する場合は 1 を返し、時間が経過した場合は 0 を返します。ゼロまたは負のタイムアウトは、長い待ち時間なしでチェックすることを意味します。このビルドのポーリング期間は 25 ミリ秒以下です。 100 ms に関する古い参考文献の記述はここでは適用されません。オブジェクトを選択したり、自動ターゲットを設定したりしません。一般的な TargetManager がチェックされます。アクティブなローカル選択カーソルも結果に影響を与える可能性があります。サーバーリクエストを待つ方法として ClientRequestObjectTarget を使用しないでください。

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](JA-UO-Topic-targeting#uo-waittarget)

[Targeting](JA-UO-Topic-targeting)

コンパクトな自動ターゲット選択。特定の serial/名前付きオブジェクトは直接キューに入れられます。 0 および -1 の値により、type、色、距離、知名度、最も近いフィルター、および maxZ フィルターを使用して、ロードされた文字/アイテムによる検索が可能になります。 Ignore が考慮されます。一致するものがない場合、準備されたターゲットはクリアされます。チームはアイテムのキャストや使用を開始しません。

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](JA-UO-Topic-targeting#uo-waittargetground)

[Targeting](JA-UO-Topic-targeting)

グラフィックとオプションの色に基づいて地上でロードされたアイテムを検索し、ターゲット キューにserial を配置します。これはアイテムの検索であり、静的なマップ タイルではありません。結果がない場合は次回の自動応答をキャンセルします。

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](JA-UO-Topic-targeting#uo-waittargetlast)

[Targeting](JA-UO-Topic-targeting)

lasttarget をサーバー ターゲットへの応答キューに配置します。最後のターゲットがまだ有効であることを確認してください。

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](JA-UO-Topic-targeting#uo-waittargetobject)

[Targeting](JA-UO-Topic-targeting)

serial をサーバーターゲットへの応答キューに入れます。照準器がすでに利用可能な場合、管理者はすぐに対応できます。そうでなければ、ターゲットは次の光景を待ちます。 2 つの引数は、2 つのオブジェクトのシーケンスを指定します。このコマンドはアクション自体 (キャスト、ツールまたはスキルの使用) をトリガーしません。文字列形式は、self や lasttarget などの名前付きオブジェクトを解決します。

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](JA-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](JA-UO-Topic-targeting)

2 つのターゲットのシーケンスを準備します: 明示的に指定されたオブジェクト ID と、地面にあるグラフィック アイテム type/カラーです。いずれかのオブジェクトが見つからない場合、次の自動ターゲットはキャンセルされます。

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](JA-UO-Topic-targeting#uo-waittargetself)

[Targeting](JA-UO-Topic-targeting)

現在の文字をサーバー十字線の応答キューに入れます。 WaitTargetObject("self") と同等。

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](JA-UO-Topic-targeting#uo-waittargettile)

[Targeting](JA-UO-Topic-targeting)

サーバー ターゲットの応答キューにタイル座標を配置します。引数が 1 つの形式では、文字列「lasttile」のみを受け入れます。最後のタイルが欠けている場合、次の自動応答はキャンセルされます。 x、y、z 形式では、graphic/type=0 を使用します。 type,x,y,z 形式を使用すると、グラフィックスを指定できます。有効な地図座標と標高を使用してください。これはマウスによる地形選択コマンドではありません。

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](JA-UO-Topic-targeting#uo-waittargettype)

[Targeting](JA-UO-Topic-targeting)

バックパック内の指定されたグラフィックのアイテム (サブコンテナーのロード内容を含む) を検索し、見つかった serial をターゲット キューに配置します。省略した色は-1（任意の色）となります。アイテムが不足している場合は、その旨を報告し、次回の自動応答をキャンセルします。
