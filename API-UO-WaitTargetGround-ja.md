# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

graphic/hue で項目を検索し、次のターゲットのキューに入れます。

## 正確な構文

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## パラメーター

- `type` — Graphic/type Integer、hex-文字列、または type という名前でインストールされます。これはserialの商品ではありません。
- `color` — オプションの Integer hue;デフォルトでは、-1 は任意の色です。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- リージョン: ground/container selector 1 再帰検索なし。 Bridge.FindType は、見つかった serial を返します。 serial>0の場合はbridge.WaitTargetObjectと呼ばれます。これらのメソッドは、runtime TicksTarget を直接更新しません。
- 項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。チームは見つかったアイテムを使用せず、cursor を待ちません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitTargetGround

graphic/hue で項目を検索し、次のターゲットのキューに入れます。

リージョン: ground/container selector 1 再帰検索なし。 Bridge.FindType は、見つかった serial を返します。 serial>0の場合はbridge.WaitTargetObjectと呼ばれます。これらのメソッドは、runtime TicksTarget を直接更新しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetGround`.

#### 2. FindType

リージョン: ground/container selector 1 再帰検索なし。 Bridge.FindType は、見つかった serial を返します。 serial>0の場合はbridge.WaitTargetObjectと呼ばれます。これらのメソッドは、runtime TicksTarget を直接更新しません。

項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。チームは見つかったアイテムを使用せず、cursor を待ちません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindType`.

#### 3. WaitTargetObject

項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。チームは見つかったアイテムを使用せず、cursor を待ちません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。チームは見つかったアイテムを使用せず、cursor を待ちません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# graphic/hue で項目を検索し、次のターゲットのキューに入れます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # graphic/hue で項目を検索し、次のターゲットのキューに入れます。

    # graphic/hue で項目を検索し、次のターゲットのキューに入れます。
    UO.WaitTargetGround("0x0E21")
End Sub
```

**パラメーターと実行の説明:**

- graphic/hue で項目を検索し、次のターゲットのキューに入れます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# graphic/hue で項目を検索し、次のターゲットのキューに入れます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # リージョン: ground/container selector 1 (再帰検索なし)。 Bridge.FindType が戻ります
    # serial が見つかりました。 serial>0 の場合、bridge.WaitTargetObject と呼ばれます。これらのメソッドは直接的なものではありません。
    # runtime TicksTarget を更新します。

    # リージョン: ground/container selector 1 再帰検索なし。 Bridge.FindType は、見つかった serial を返します。 serial>0の場合はbridge.WaitTargetObjectと呼ばれます。これらのメソッドは、runtime TicksTarget を直接更新しません。
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**パラメーターと実行の説明:**

- リージョン: ground/container selector 1 再帰検索なし。 Bridge.FindType は、見つかった serial を返します。 serial>0の場合はbridge.WaitTargetObjectと呼ばれます。これらのメソッドは、runtime TicksTarget を直接更新しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# graphic/hue で項目を検索し、次のターゲットのキューに入れます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。
    # チームは見つかったアイテムを使用せず、cursor を待ちません。

    # 項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。チームは見つかったアイテムを使用せず、cursor を待ちません。
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**パラメーターと実行の説明:**

- 項目なし - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される可能性があります。チームは見つかったアイテムを使用せず、cursor を待ちません。

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
