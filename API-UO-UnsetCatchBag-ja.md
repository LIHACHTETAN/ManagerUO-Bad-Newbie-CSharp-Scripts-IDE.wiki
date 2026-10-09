# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Grab の受信コンテナをクリアします。

## 正確な構文

```text
UO.UnsetCatchBag() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。 bridge は ReceivingContainer=0 を割り当てます。後続のGrabはバックパックを使用します。これはバッグの取り外しではありません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

Grab の受信コンテナをクリアします。

ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。 bridge は ReceivingContainer=0 を割り当てます。後続のGrabはバックパックを使用します。これはバッグの取り外しではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。 bridge は ReceivingContainer=0 を割り当てます。後続のGrabはバックパックを使用します。これはバッグの取り外しではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UnsetReceivingContainer`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Grab の受信コンテナをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Grab の受信コンテナをクリアします。

    # Grab の受信コンテナをクリアします。
    UO.UnsetCatchBag()
End Sub
```

**パラメーターと実行の説明:**

- Grab の受信コンテナをクリアします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# Grab の受信コンテナをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。 bridge が割り当てる
    # ReceivingContainer=0。後続のGrabはバックパックを使用します。これはバッグの取り外しではありません。

    # ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。 bridge は ReceivingContainer=0 を割り当てます。後続のGrabはバックパックを使用します。これはバッグの取り外しではありません。
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。 bridge は ReceivingContainer=0 を割り当てます。後続のGrabはバックパックを使用します。これはバッグの取り外しではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Grab の受信コンテナをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
