[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API トピック別

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

行いたい操作に合わせてトピックを選んでください。各コマンドのページに引数、戻り値、使用例があります。

[エンジンの呼び出しと内部関数](JA-Runtime-Call-Flow)

[UO コマンドの使いどころ](JA-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [キャラクター・装備・生き物](JA-UO-API-by-Topic#uo-task-character)
- [アイテム・容器・取引](JA-UO-API-by-Topic#uo-task-items)
- [移動・マップ・ゲーム世界](JA-UO-API-by-Topic#uo-task-movement)
- [ターゲット・戦闘・魔法](JA-UO-API-by-Topic#uo-task-targeting)
- [会話とジャーナル](JA-UO-API-by-Topic#uo-task-journal)
- [クライアントの画面と操作](JA-UO-API-by-Topic#uo-task-client-ui)
- [セッション・プロファイル・スクリプト](JA-UO-API-by-Topic#uo-task-client-connection)
- [データ・連携・診断](JA-UO-API-by-Topic#uo-task-http)

<a name="uo-task-character"></a>

## キャラクター・装備・生き物

|セクション |目的地 |
| --- | --- |
| [キャラクター](JA-UO-Topic-character) |キャラクターの状態、特性、耐性、装備。特定のエンティティの場合、コマンド カード上にある場合は、serial でオーバーロードを使用します。 [UO.Equipt](JA-UO-Topic-character#uo-equipt-integer). |
| [キャラクターと生物](JA-UO-Topic-mobiles) |クライアントがすでに知っているキャラクター、NPC、モンスター、ペット。シリアルは特定のクリーチャー、body/type のグラフィックを定義します。これらは異なる意味です。 [UO.IsNPC](JA-UO-Topic-mobiles#uo-isnpc-explicit). |
| [バフと効果](JA-UO-Topic-buffs-effects) |効果とステータス確認パネル。ステータスチェックが否定的であっても、考えられるすべての影響が存在しないことを意味するわけではありません。 |
| [スキル](JA-UO-Topic-skills) |スキルの適用、値の読み取り、スキルロックの管理。スキルの名前とアクションの可用性は、クライアント/サーバーがサポートするデータによって異なります。 |

<a name="uo-task-items"></a>

## アイテム・容器・取引

|セクション |目的地 |
| --- | --- |
| [アイテム](JA-UO-Topic-items) |オブジェクトのプロパティ、使用、譲渡。シリアルは特定のアイテムを選択します。 type/graphic はビューを選択します。スタックユニットの転送と転送されるアイテムの数には異なるパラメータがあります。 |
| [コンテナ](JA-UO-Topic-containers) |内容を読み、宛先コンテナを開いて選択します。閉じられたコンテナまたはまだロードされていないコンテナは、クライアントにアイテムの完全なリストを提供しません。 |
| [検索](JA-UO-Topic-search) |検索領域とフィルターの選択、結果の処理、見つかった項目と例外のリスト。コマンド カードの値「見つかりません」を確認します: serial、数量およびリスト - 異なる結果。 |
| [ショップ＆ベンダー](JA-UO-Topic-shops-vendors) |購入、販売、ストアの掲載、遅延、個人販売者の価格。 AllPrice と MassPriceMove は、オプションで指定されているアイテムの type を使用します。 |
| [貿易](JA-UO-Topic-trade) |プレイヤー間の安全な交換のためのウィンドウ: 参加者、コンテナ、ステータス、確認、キャンセル。 |

<a name="uo-task-movement"></a>

## 移動・マップ・ゲーム世界

|セクション |目的地 |
| --- | --- |
| [移動](JA-UO-Topic-movement) |キャラクターの動き、パスの構築、ドア、障害物、ステップの遅延。物を動かすためのコマンドはアイテム→Movingアイテムにあります。 [UO.LimitMove](JA-API-UO-LimitMove) — 移動距離の上限. |
| [世界と幾何学](JA-UO-Topic-world-geometry) |座標、距離、視線、横断能力、および地図データ。ルートの取得については移動で別途説明します。 |
| [マルチ＆ハウス](JA-UO-Topic-multis-houses) |世界の複合オブジェクト: 家やその他のマルチ、それらの部分と地図上の位置。 |
| [ボート](JA-UO-Topic-boats) |ボートの移動と停止を制御します。チームの空き状況は、現在のボートとサーバーによって決まります。 |

<a name="uo-task-targeting"></a>

## ターゲット・戦闘・魔法

|セクション |目的地 |
| --- | --- |
| [Targeting](JA-UO-Topic-targeting) |ターゲットカーソルとプリセット応答WaitTargetによる手動応答。期待される目標の設定とアクションの実行は別の操作です。 |
| [戦闘](JA-UO-Topic-combat) |攻撃、戦闘モード、武器の能力、包帯の回復。クライアントのリクエストとサーバーが実行するアクションは異なります。 |
| [魔法](JA-UO-Topic-magic) |魔法による呪文、能力、移動。対象を絞ったアクションについては、事前に対象を設定し、適用条件を確認してください。 |


<a name="uo-task-journal"></a>

## 会話とジャーナル

|セクション |目的地 |
| --- | --- |
| [Journal](JA-UO-Topic-journal) |メッセージ、行インデックス、時間、色、serial 作成者を検索して待ちます。アクション後に予期されるメッセージから古いログ行を分離します。 |
| [スピーチ&チャット](JA-UO-Topic-speech-chat) |キャラクターのスピーチ、感情、チャットチャンネル、フィルター。クライアントでのローカル メッセージ印刷は、クライアント UI にあります。 |
| [パーティー](JA-UO-Topic-party) |グループの招待状、メンバー、終了、メッセージ。これらの取引は、一般的な言論や商業取引とは異なります。 |
| [書籍](JA-UO-Topic-books) |ゲームブックの読み取りと編集: タイトル、ページ、テキスト。有効なページ番号と記録効果については、カードを参照してください。 |

<a name="uo-task-client-ui"></a>

## クライアントの画面と操作

|セクション |目的地 |
| --- | --- |
| [クライアント UI](JA-UO-Topic-client-ui) |メッセージ、サービスウィンドウの表示、オブジェクトの表示、および IDE の開きます。これらの手順は、サーバーへの音声の送信に代わるものではありません。 |
| [Gump ウィンドウ](JA-UO-Topic-gumps) |サーバー ウィンドウの読み取りと応答の送信: ボタン、チェックボックス、ラジオ ボタン、フィールド。 ID ウィンドウ、serial オーナー、および開いているウィンドウ インデックスは交換できません。 |
| [メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus) |古いメニュー、コンテキスト メニュー、テキスト入力。これらは別個のメカニズムです。ご希望のメニューの回答から商品番号を取得します。 |
| [マウスとキーボード](JA-UO-Topic-mouse-keyboard) |マウスとキーボードの入力。画面座標、ワールドセル、ガンプ内の座標は意味が異なります。 |
| [Sound & 視覚環境](JA-UO-Topic-sound-visual-environment) |音、照明、季節、クライアントの天候の影響。 |

<a name="uo-task-client-connection"></a>

## セッション・プロファイル・スクリプト

|セクション |目的地 |
| --- | --- |
| [クライアントと接続](JA-UO-Topic-client-connection) |接続、ワールドエントリーステータス、レイテンシー、サーバーアドレス、キャラクターリスト。 |
| [プロキシ](JA-UO-Topic-proxy) |プロキシの互換性のある名前 API。レジストリに名前が存在するだけでは、トランスポートのサポートが証明されるわけではありません。実際の制限は各カードに示されています。 |
| [プロファイルと構成](JA-UO-Topic-profiles-configuration) |プロファイル、設定の保存、グローバル値、ホットキー。グローバル ランタイム値とローカル プロシージャ変数の有効期間は異なります。 [UO.GetGlobalShared](JA-API-UO-GetGlobalShared) · [UO.SetGlobalShared](JA-API-UO-SetGlobalShared). |
| [スクリプトとランタイム](JA-UO-Topic-scripts-runtime) |スクリプトとプロシージャ、インスタンス情報、イベントを開始、一時停止、停止し、待機します。 Terminate と StopScript は異なる実行レベルで動作します。 |
| [録音/再生](JA-UO-Topic-record-playback) |サポートされているアクションを記録して繰り返します。記録および再生制限の構成は、コマンドの実装によって決まります。 |

<a name="uo-task-http"></a>

## データ・連携・診断

|セクション |目的地 |
| --- | --- |
| [HTTP](JA-UO-Topic-http) | HTTP - クエリと応答の読み取り。ステータスコード、ヘッダー、レスポンスボディは別のデータです。 [UO.Messenger](JA-UO-Topic-http#uo-messenger) ​​- Telegram、Discord、Viber のテキスト メッセージ。 |
| [ファイル/JSON/データ](JA-UO-Topic-files-json-data) |ファイル、JSON、C# 配列とコレクション、および互換性のある UO ヘルパー。組み込み関数 C# は UO なしで記述されます。 |
| [変換と互換性](JA-UO-Topic-conversion-compatibility) |数値、serial、および従来のスクリプト形式を変換します。互換性のある名前には制限または明示的に禁止された操作がある場合があります。これはカードに示されています。 |
| [ローカリゼーション](JA-UO-Topic-localization) |ローカライズされた cliloc テキストとエンコード情報を取得します。コマンド名 API は、言語を変更するときに翻訳されません。 |
| [診断と内省](JA-UO-Topic-diagnostics-introspection) |オブジェクト、タイル、ガンプの検査、名前、パラメータ、署名のチェック API。署名の存在は、現在の状態でゲームアクションの可能性を確認するものではありません。 [Info / Hide / Mount / Global](JA-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## 実行状態とゲーム設定

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

GUI の C# IDE チェックボックスはエディターを制御し、エンジン実行は制御しません。Manager による明示的なセッションモジュール許可は別の制御です。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
