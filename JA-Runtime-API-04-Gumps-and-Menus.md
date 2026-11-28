[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# ランタイム API - ガンプとメニュー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](JA-UO-Topic-menus-context-menus#uo-automenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

永続的なメニュー フックを登録します。適切なキャプションを持つサーバー メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](JA-UO-Topic-gumps#uo-cancelgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバーガンプを閉じます。


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](JA-UO-Topic-menus-context-menus#uo-cancelmenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](JA-UO-Topic-gumps#uo-closeclientgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

ServerSerial が渡された ID と一致するローカルサーバーのガンプを削除します。


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](JA-UO-Topic-menus-context-menus#uo-closemenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

CancelForBadNewbie を介して、アクティブな古いサーバーのメニューをすべてキャンセルします。


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](JA-UO-Topic-client-ui#uo-closesimplegump)

[Client UI](JA-UO-Topic-client-ui)

厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。


<a id="api-uo-getgump"></a>
### [UO.GetGump](JA-UO-Topic-gumps#uo-getgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Gump ウィンドウ](JA-UO-Topic-gumps)

通常のサーバーのガンプ ボタンの説明を返します。


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](JA-UO-Topic-gumps#uo-getgumpcount)

[Gump ウィンドウ](JA-UO-Topic-gumps)

短縮版 GetGumpsCount: アクティブなサーバーガンプの数。


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](JA-UO-Topic-gumps#uo-getgumpfulllines)

[Gump ウィンドウ](JA-UO-Topic-gumps)

ネストされたサーバーガンプを含む、すべての生きている要素の説明を返します。


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](JA-UO-Topic-gumps#uo-getgumpid)

[Gump ウィンドウ](JA-UO-Topic-gumps)

サーバーの Gump インデックスから GumpID ウィンドウ タイプ ID を読み取ります。


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](JA-UO-Topic-gumps#uo-getgumpinfo)

[Gump ウィンドウ](JA-UO-Topic-gumps)

単一サーバーガンプの識別子と要素の一貫したスナップショットを返します。


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](JA-UO-Topic-gumps#uo-getgumpscount)

[Gump ウィンドウ](JA-UO-Topic-gumps)

アクティブなサーバーのガンプの数を返します。


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](JA-UO-Topic-gumps#uo-getgumpserial)

[Gump ウィンドウ](JA-UO-Topic-gumps)

サーバーガンプインデックスによってserial​​インスタンス/ウィンドウ所有者を読み取ります。


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](JA-UO-Topic-gumps#uo-getgumpshortlines)

[Gump ウィンドウ](JA-UO-Topic-gumps)

サーバーガンプのテキスト要素とボタンの説明を返します。


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

すでに開いている古いサーバーメニューの項目を読み取ります。


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](JA-UO-Topic-menus-context-menus#uo-getmenuitems)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

すでに開いている古いサーバーメニューの項目を読み取ります。


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

すでに開いている古いサーバーメニューの項目を読み取ります。


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](JA-UO-Topic-gumps#uo-gumpautocheckbox)

[Gump ウィンドウ](JA-UO-Topic-gumps)

最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](JA-UO-Topic-gumps#uo-gumpautoradiobutton)

[Gump ウィンドウ](JA-UO-Topic-gumps)

最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](JA-UO-Topic-gumps#uo-gumpexists)

[Gump ウィンドウ](JA-UO-Topic-gumps)

1 つのセレクターまたは正確なペア serial/GumpID を使用して、サーバー Gump の存在を確認します。


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](JA-UO-Topic-gumps#uo-gumpobject)

[Gump ウィンドウ](JA-UO-Topic-gumps)

後続の呼び出しのために既存のサーバー ガンプを選択します。


<a id="api-uo-infogump"></a>
### [UO.InfoGump](JA-UO-Topic-diagnostics-introspection#uo-infogump)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

サーバー ウィンドウの詳細なインスペクタを開きます: GumpID、シリアル、位置、寸法、ページ、ボタンと ButtonID、テキスト、入力フィールド、ラジオ ボタン。引数を指定しないと、以前に選択された、または最後にアクティブなサーバー ガンプが選択されます。引数は GumpID/serial によって解決され、次にリスト インデックスによって解決されます。 -1 のみが選択された/最後のウィンドウを意味します。他の負の int は、0x87654321 など、32 ビット ID を保持します。検査されたウィンドウがSendGumpSelect(buttonId)に選択されます。適切なウィンドウがない場合、クライアントはこれを報告します。コマンドは何も返しません。

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](JA-UO-Topic-diagnostics-introspection#uo-infogumps)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

引数を指定しないと、アクティブなサーバー ウィンドウ、そのインデックス、GumpID、serial、およびサイズのリストが開きます。クライアントの内部窓はこのリストには含まれません。フォーム InfoGumps(gump) は、InfoGump(gump) のように、指定されたウィンドウの詳細インスペクターを開きます。リストは開設当時の状況を反映しています。

<a id="api-uo-isgump"></a>
### [UO.IsGump](JA-UO-Topic-gumps#uo-isgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](JA-UO-Topic-gumps#uo-isgumpcanbeclosed)

[Gump ウィンドウ](JA-UO-Topic-gumps)

サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。


<a id="api-uo-lastgump"></a>
### [UO.LastGump](JA-UO-Topic-gumps#uo-lastgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

選択したサーバーガンプの 1 つのフィールドを読み取ります。このスクリプトによって選択されたウィンドウ、または現在のリストの最後の要素を使用します。


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](JA-UO-Topic-menus-context-menus#uo-menuhookpresent)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

登録されているメニューフックの有無を読み取ります。


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](JA-UO-Topic-menus-context-menus#uo-menupresent)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

MenuPresent は WaitingMenu を直接呼び出します。


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](JA-UO-Topic-gumps#uo-numgumpbutton)

[Gump ウィンドウ](JA-UO-Topic-gumps)

厳密なウィンドウ インデックスと正確な ButtonID に基づいて、既存のサーバーのガンプ ボタンをアクティブにします。


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](JA-UO-Topic-gumps#uo-numgumpcheckbox)

[Gump ウィンドウ](JA-UO-Topic-gumps)

サーバーガンプ内のフラグの状態をインデックスによって設定します。


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](JA-UO-Topic-gumps#uo-numgumpradiobutton)

[Gump ウィンドウ](JA-UO-Topic-gumps)

サーバーガンプのラジオボタンの状態をインデックスによって設定します。


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](JA-UO-Topic-quests-virtues#uo-reqvirtuesgump)

[クエストと美徳](JA-UO-Topic-quests-virtues)

キャラクターの美徳ウィンドウを要求します。


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](JA-UO-Topic-gumps#uo-selectgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

後続の呼び出しのために既存のサーバー ガンプを選択します。


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](JA-UO-Topic-gumps#uo-sendgumpselect)

[Gump ウィンドウ](JA-UO-Topic-gumps)

選択したサーバー ガンプの ButtonID を送信します。


<a id="api-uo-setgump"></a>
### [UO.SetGump](JA-UO-Topic-gumps#uo-setgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

既存のサーバーガンプのフィールドを変更します。


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](JA-UO-Topic-gumps#uo-waitgump)

[Gump ウィンドウ](JA-UO-Topic-gumps)

ボタンに対する一連のワンタイム応答を登録します。スクリプトはすぐに実行を続けます。ウィンドウがない場合でも、30 秒の遅延は発生しません。


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](JA-UO-Topic-gumps#uo-waitgumpcheck)

[Gump ウィンドウ](JA-UO-Topic-gumps)

現在のガンプの最大 3 つのチェックボックス フィールドを変更します。


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](JA-UO-Topic-gumps#uo-waitgumpentry)

[Gump ウィンドウ](JA-UO-Topic-gumps)

現在のガンプの最大 3 つのテキスト入力フィールドを変更します。


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](JA-UO-Topic-menus-context-menus#uo-waitingformenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

必要なサーバー メニューの表示数には制限があります。


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](JA-UO-Topic-menus-context-menus#uo-waitingmenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

_world.ServerMenus.Snapshot().Length != 0 を読み取ります。


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](JA-UO-Topic-menus-context-menus#uo-waitmenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

ワンタイムメニューフックを3つまで登録できます。
