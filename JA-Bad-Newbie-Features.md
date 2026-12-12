[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie: 機能の概要




**[オプション] → [BadNewbie]** セクションでは、インターフェイス、ワールド表示、動き、自動化の詳細設定を組み合わせています。変更は **適用** によって適用され、プロファイルに保存されます。

## 能力の本からショートカットを作成

スペルブック、戦闘能力の本、種族能力の本から、使用可能なアイコンをマウスの左ボタンでドラッグします。切り離されたボタンはカーソルの下に表示され、そのまま動きます。ボタンを離すと配置できます。

本を移動するには、枠をドラッグするか、`Alt` を押しながらドラッグします。ウィンドウの移動に `Alt` が必要な設定を使っている場合は、枠をドラッグする際も押してください。

## 動きと視認性

- スタミナチェックを無視する。
- タイル単位の可視範囲。
- 半径、太さ、色が変化する領土線。
- 自動障害物回避。
- トラバース `1–5` を計算するための追加セルの供給。

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## ドアを自動で閉じる

**Options → BadNewbie → 移動と表示** で **Close doors behind me** を有効にし、**Close-door delay (ms)** を 0～5,000 ミリ秒に設定します。クライアントは移動中に自分で開いたドアを追跡し、キャラクターが出入口を通過した後で閉じる要求を送ります。サーバーがドアの開いた状態を知らせるまで待機し、開いた扉が別のマスに移動する場合も考慮します。キャラクターが離れすぎると、閉じる処理が見送られることがあります。既定の遅延は 0 ミリ秒です。

スクリプトによる移動には [UO.AutoCloseDoors](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) と [UO.AutoCloseDoorDelayMs](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) を参照してください。

**実装** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## キャストインジケーター

- キャラクターの個別の設定。
- 他のプレイヤー用に個別の設定。
- NPC とモンスターの個別設定。
- 左、右、上または下に配置します。
- `0–200` ピクセルの長さと調整可能な厚さ;
- 個別の色、フォント、署名のサイズ。
- Magery サークルと追加の学校のタイミング。

## タイポグラフィ

インターフェースのテキストグループ、ジャーナル、チャット、ワールド、名前、ダメージ、ツールチップ、カーストのフォント、サイズ、色を個別に設定できます。カスタム `.ttf`/`.otf` は `Fonts` からロードされます。

## ワールドホバー

ホバー カードには、サーバー名、ローカル キャプション、serial、graphic/body、hue、数量、座標、コンテナ、レイヤー、および使用可能なオブジェクト プロパティを表示できます。調整可能な遅延、レイアウト、背景、透明度、テキスト。

## Info バー

25 キャラクターゲームパラメータがサポートされています。セルは内容ごとに測定され、区切り文字で区切られ、幅が小さくなるにつれて折り返されます。武器の場合、利用可能なダメージ範囲が表示されます。利用可能なデータがない場合は、架空の値ではなく `N/A` が使用されます。

## アイテムの自動化

- AutoLoot;
- AutoBuy;
- AutoSell;
- graphic、hue、数量、価格、名前のルール。
- ゲームターゲットを通じてオブジェクトを選択します。

## 実験設定

フラグの保存は **適用** によって行われます。このグループには、標準のホットキー、自動オープン ドア、クリック自動移動、その他の追加のクライアント機能の管理も含まれています。

詳細:

- [フォントと色](JA-Typography-and-Fonts)
- [ホバーカードと Info Bar](JA-Hover-Cards-and-Info-Bar)
- [キャストと移動のインジケーター](JA-Cast-Indicators-and-Movement)
- [設定とプロファイル](JA-Settings-and-Profiles)

[ホーム](JA-Home) · [C#](JA-CSharp-Language-Manual) ​​· [IDE](JA-CSharp-IDE) · [API](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes)

## 包帯とポーションのインジケーター

Options → BadNewbie → 包帯とポーションのインジケーターで有効化、色、表示時間を設定します。共通の位置は上の詠唱インジケーター → 自分の表示位置で左右上下から選択します。長さ 0 はすべてのバーを非表示にします。有効なバーとラベルは重ならずに表示されます。

包帯は治療相手を選択した後に推定治療時間の計測を開始します。ポーションは設定された時間、アイテムの使用を表示します。詠唱中でなくても両方を個別に表示できます。Manager の BadNewbie 設定でも同じ項目を選択したプロフィールに保存できます。

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
各スライダーの範囲は 100～20,000 ミリ秒です。新しいプロフィールの既定値は包帯が 6,000 ミリ秒、ポーションが 1,000 ミリ秒です。設定が変えるのはバーの表示時間です。サーバーが治療時間と再使用までの時間を決定します。

**実装** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## 地図上のプレイヤーの家

クライアントの地図メニューで Loaded house footprints、または Manager で読み込み済みの家を有効にします。サーバーから受信した通常の家とカスタムの家の輪郭、内部の空間、形状変更を表示します。両方の地図で同じ家の情報を使用します。

サーバーがまだ送信していない遠くの家は表示できません。EnhancedMap 接続は対応する参加者情報を交換しますが、世界中のすべての家を自動取得するものではありません。
