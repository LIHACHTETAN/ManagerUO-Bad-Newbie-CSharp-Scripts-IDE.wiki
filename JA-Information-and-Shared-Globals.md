[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Info クエリはデータをスクリプトに返し、ゲーム画面がある場合はフィールド名と値を分けた表も開きます。区切り線、選択、Ctrl+C、スクロールに対応します。画面がない場合は GUI を作成しません。クライアントが把握する情報のみ取得でき、サーバーの非公開状態は取得できません。

Info はアイテムやキャラクター、InfoTile は地形や静的オブジェクト、InfoGump は指定サーバー画面、InfoGumps は有効なサーバー画面一覧を調べます。Info と InfoTile の引数なし形式は画面でターゲットを要求します。画面なしでは serial や座標を指定してください。引数なしの戻り値は選択案内です。

Hide は読み込み済みオブジェクトをクライアント内だけで隠します。Hiding スキルは使用せず、自分のキャラクターは隠せません。引数なしではターゲット、serial では直接操作、type と座標では一致する対象を使用します。

Mount と Dismount は手動ダブルクリックや戦闘モードの攻撃処理を使わず、使用要求を送ります。int は Mount レイヤー上の現在のアイテム serial であり、成功フラグではありません。応答は非同期なので Mount はまだ 0、Dismount は取り外し前の serial を返す場合があります。応答後に ObjAtLayer("Mount") を確認してください。

SetGlobal と GetGlobal はすべてのスクリプト、プロファイル、Full Client/Client プロセスで共有されます。値は文字列で、存在しないキーは "N/A" です。キーは大文字と小文字を区別し、region 形式は region/name の組を使用します。Manager/Game Manager/CSharp/globals.json をプロセス間ロックで読み直し、再起動後も保持します。Shared 形式も同じ保存先です。

プレフィックスは C# Scripts IDE で設定し、# は例です。引数は空白区切りで、引用符内の文字列は一つの引数です。id は serial、type は graphic です。xy x y [z] は位置にある最初の読み込み済み対象、type のみは最初の一致対象です。InfoTile(x,y,map) の第3引数は Z ではなくマップです。

InfoGump() および InfoGump last / Info Gump Last Gump は最後の有効なサーバー画面を読みます。明示 ID は指定画面を選びます。情報画面自体は最後のサーバー gump を置き換えません。InfoGumps は一覧を返し、画面がある場合に表を開きます。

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
