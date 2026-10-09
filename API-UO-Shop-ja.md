# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

貿易ラインのローカルリストを出力します。

## 正確な構文

```text
UO.Shop() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は bridge.GetShopList を読み取り、" | " を介して行を SystemMessage に連結します。出品者メニューが開かず、売買も行われません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

貿易ラインのローカルリストを出力します。

ExecuteLegacyManualAlias は bridge.GetShopList を読み取り、" | " を介して行を SystemMessage に連結します。出品者メニューが開かず、売買も行われません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias は bridge.GetShopList を読み取り、" | " を介して行を SystemMessage に連結します。出品者メニューが開かず、売買も行われません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetShopList`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 貿易ラインのローカルリストを出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 貿易ラインのローカルリストを出力します。

    # 貿易ラインのローカルリストを出力します。
    UO.Shop()
End Sub
```

**パラメーターと実行の説明:**

- 貿易ラインのローカルリストを出力します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 貿易ラインのローカルリストを出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は bridge.GetShopList を読み取り、" | " を介して行を連結します。
    # SystemMessage。出品者メニューが開かず、売買も行われません。

    # ExecuteLegacyManualAlias は bridge.GetShopList を読み取り、" | " を介して行を SystemMessage に連結します。出品者メニューが開かず、売買も行われません。
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は bridge.GetShopList を読み取り、" | " を介して行を SystemMessage に連結します。出品者メニューが開かず、売買も行われません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 貿易ラインのローカルリストを出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
