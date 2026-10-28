[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

呼び出し元によって表示が変わります。ゲーム内チャットのコマンドは、項目、値、Ctrl+C、スクロールを備えた表を開きます。通常の C# スクリプトは、ゲーム画面が開いていても、ウィンドウやターゲットなしで文字列を受け取ります。取得できるのはクライアントが知る情報です。

引数なしの Info と InfoTile は、画面内チャットではターゲットを開始します。スクリプトの Info() は最後の物件ターゲットまたは自分を、InfoTile() は足元の地形を読みます。serial、type、座標で対象を指定できます。InfoTile(x,y,map) の第3引数はマップ番号です。

Hide は読み込み済みの物件をローカルで隠し、Hiding スキルは使いません。Resend/Resync はこの状態を解除し、元の描画状態を戻します。繰り返し Hide した場合も同じです。物件情報やサーバーの Hidden フラグは変わりません。

Mount と Dismount は手動ダブルクリックや戦闘モードの攻撃処理を使わず、使用要求を送ります。int は Mount レイヤー上の現在のアイテム serial であり、成功フラグではありません。応答は非同期なので Mount はまだ 0、Dismount は取り外し前の serial を返す場合があります。応答後に ObjAtLayer("Mount") を確認してください。

`UO.SetGlobal` と `UO.GetGlobal` は、同じポータブルインストール内の全スクリプトとプロファイルで名前空間を共有します。オンラインの Manager／Full Client／Client セッションとオフライン IDE も同じ保存先です。C# のローカル変数、フィールド、定数は各スコープと実行に属し、自動的に共有キーにはなりません。保存値は文字列で、存在しないキーは `"N/A"` を返します。キーは大文字と小文字を区別し、`region` 形式は `region/name` の組を使います。共通ファイル `Manager/Game Manager/CSharp/globals.json` をプロセス間ロックで読み直し、再起動後も保持します。Shared 形式も明示的に同じ保存先を使います。`Globals` 表示はスクリプトの起動と無関係に共有値を更新でき、オフライン IDE でも同様です。

完全な `shared-status.csx` の例は、共有キーを書き込んで読み返します。`status` 変数はこの C# コードに属し、`manual.example.status` キーは他のスクリプトやプロファイルから利用できます。

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

プレフィックスは C# Scripts IDE で設定し、# は例です。引数は空白区切りで、引用符内の文字列は一つの引数です。id は serial、type は graphic です。xy x y [z] は位置にある最初の読み込み済み対象、type のみは最初の一致対象です。InfoTile(x,y,map) の第3引数は Z ではなくマップです。

InfoGump() は最新のサーバーダイアログまたはクライアントのウィンドウを読みます。ID やインデックスで指定でき、last、LastGump、Last Gump は最新を意味します。InfoGumps は一覧を返し、検査ウィンドウ自体は含めません。表を開くのは画面内コマンドだけです。

- [UO.Info](JA-API-UO-Info)
- [UO.InfoTile](JA-API-UO-InfoTile)
- [UO.InfoGump](JA-API-UO-InfoGump)
- [UO.InfoGumps](JA-API-UO-InfoGumps)
- [UO.InfoColor](JA-API-UO-InfoColor)
- [UO.InfoFindList](JA-API-UO-InfoFindList)
- [UO.Hide](JA-API-UO-Hide)
- [UO.Mount](JA-API-UO-Mount)
- [UO.Dismount](JA-API-UO-Dismount)
- [UO.SetGlobal](JA-API-UO-SetGlobal)
- [UO.GetGlobal](JA-API-UO-GetGlobal)
- [UO.SetGlobalShared](JA-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](JA-API-UO-GetGlobalShared)
