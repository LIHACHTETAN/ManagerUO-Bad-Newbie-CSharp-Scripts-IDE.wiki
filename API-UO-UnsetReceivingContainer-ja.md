# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存されている受信コンテナをクリアします。

## 正確な構文

```text
UO.UnsetReceivingContainer() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- UnsetReceivingContainer は ReceivingContainer=0 を割り当てます。後続のGrabは、明確な目的なしにバックパックを使用します。アイテムは転送されません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. UnsetReceivingContainer

保存されている受信コンテナをクリアします。

UnsetReceivingContainer は ReceivingContainer=0 を割り当てます。後続のGrabは、明確な目的なしにバックパックを使用します。アイテムは転送されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer は ReceivingContainer=0 を割り当てます。後続のGrabは、明確な目的なしにバックパックを使用します。アイテムは転送されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UnsetReceivingContainer`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存されている受信コンテナをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 保存されている受信コンテナをクリアします。

    # 保存されている受信コンテナをクリアします。
    UO.UnsetReceivingContainer()
End Sub
```

**パラメーターと実行の説明:**

- 保存されている受信コンテナをクリアします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存されている受信コンテナをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # UnsetReceivingContainer は ReceivingContainer=0 を割り当てます。明示的な指定のない後続の Grab
    # 目的地はバックパックを使用します。アイテムは転送されません。

    # UnsetReceivingContainer は ReceivingContainer=0 を割り当てます。後続のGrabは、明確な目的なしにバックパックを使用します。アイテムは転送されません。
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**パラメーターと実行の説明:**

- UnsetReceivingContainer は ReceivingContainer=0 を割り当てます。後続のGrabは、明確な目的なしにバックパックを使用します。アイテムは転送されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存されている受信コンテナをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
