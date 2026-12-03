[Українська](Home) · [English](EN-Home) · [Русский](RU-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · 完全版の API リファレンスは Manager と Full Client のアーカイブ内の API Manual フォルダーにあります。

[ゲームセッションと再接続](JA-Sessions-and-Reconnect) · [エラー番号と対処方法](JA-Errors)

## Manager UO

Manager UO はゲームのプロファイルとセッションを管理します。プロファイルにサーバー、キャラクター、Full Client の実行ファイルを設定します。Manager でプロファイルを接続し、マップやジャーナルを見たり、スクリプトを開始・停止したり、選択中のプロファイルのゲーム画面を開いたりできます。

[プロファイルと設定](JA-Settings-and-Profiles) · [作業領域、マップ、ジャーナル](JA-Manager-Workspace-and-Journals) · [AutoLoad とマクロ](JA-AutoLoad-and-Macros)

## Full Client

Full Client は ClassicUO をベースとした BadNewbie 搭載の Ultima Online グラフィカルクライアントです。ゲームウィンドウ、マップ、設定、ホットキー、自動化機能を利用できます。Manager から起動した場合、グラフィカルウィンドウを閉じてもセッションと実行中のスクリプトは維持されます。単独で起動することもできます。

[BadNewbie とゲームインターフェース](JA-Bad-Newbie-Features) · [インストールと起動](JA-Installation)

## C# Scripts IDE

C# Scripts IDE では C# スクリプトを作成、編集、検証、実行できます。Manager と Full Client の両方から開けます。AutoLoad は選択したプロファイルごとに設定します。

[C# Scripts IDE の使い方](JA-CSharp-IDE)

## はじめる

- [インスタレーションと構成](JA-Installation)
- [最初の C#-スクリプト](JA-CSharp-Quick-Start)
- [編集者とヒント](JA-CSharp-IDE)
- [C# 言語と標準ライブラリ](JA-CSharp-Language-Manual)
- [AutoLoadとマネージャー](JA-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [目的別の UO コマンド](JA-UO-API-by-Topic) — 移動、ターゲット選択、ジャーナルなどの操作。
- [UO コマンドのアルファベット索引](JA-Runtime-API-Alphabetical-Index) — コマンドの正確な名前で検索できます。
- [例](JA-Examples-and-Recipes)

## クライアントとゲームの世界

- [BadNewbie](JA-Bad-Newbie-Features)
- [プロフィールと設定](JA-Settings-and-Profiles)
- [カタログとディレクトリ](JA-Reference-Catalogs)
- [多言語ゲームガイド](JA-Languages)

## デザインの完全なリファレンスブック

[C#](JA-CSharp-Complete-Reference) 構成要素 - キーワード、演算子、ディレクティブと個別の完全な例。

- [EnhancedMap：サーバー、参加者、共有マップ](JA-Settings-Enhanced-Map)

## Age of Power

- [シャードガイド](JA-Age-of-Power)


[Info / Hide / Mount / Global](JA-Information-and-Shared-Globals)

[コマンドのモードとオフライン IDE](JA-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## 実行状態とゲーム設定

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

GUI の C# IDE チェックボックスはエディターを制御し、エンジン実行は制御しません。Manager による明示的なセッションモジュール許可は別の制御です。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

[Manager：ウィンドウ、ログ、マップ](JA-Manager-Workspace-and-Journals)

[Manager・クライアント・スクリプトのエラー](JA-Errors)
Manager のセッションを使う
