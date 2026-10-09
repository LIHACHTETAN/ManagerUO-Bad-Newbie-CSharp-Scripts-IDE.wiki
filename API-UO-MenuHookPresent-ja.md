# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

登録されている menu hooks の存在を読み取ります。

## 正確な構文

```text
UO.MenuHookPresent() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer Boolean: 1 - _manager.HasMenuHooks、0 - hooksメニュー自体がまだ存在しない可能性があります。

## 動作

- 登録されている menu hooks の存在を読み取ります。メニューを待機せず、サーバー gump の存在をチェックせず、hook を消費しません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

登録されている menu hooks の存在を読み取ります。

登録されている menu hooks の存在を読み取ります。メニューを待機せず、サーバー gump の存在をチェックせず、hook を消費しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

登録されている menu hooks の存在を読み取ります。メニューを待機せず、サーバー gump の存在をチェックせず、hook を消費しません。

Integer Boolean: 1 - _manager.HasMenuHooks、0 - hooksメニュー自体がまだ存在しない可能性があります。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MenuHookPresent`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 登録されている menu hooks の存在を読み取ります。
#
# Integer Boolean: 1 - _manager.HasMenuHooks、0 - hooksメニュー自体がまだ存在しない可能性があります。

Sub Main()
    # 登録されている menu hooks の存在を読み取ります。

    # 登録されている menu hooks の存在を読み取ります。
    UO.Print(UO.MenuHookPresent())
End Sub
```

**パラメーターと実行の説明:**

- 登録されている menu hooks の存在を読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 登録されている menu hooks の存在を読み取ります。
#
# Integer Boolean: 1 - _manager.HasMenuHooks、0 - hooksメニュー自体がまだ存在しない可能性があります。

Sub Main()
    # 登録されている menu hooks の存在を読み取ります。メニューを待たず、サーバーの可用性をチェックしません
    # gump であり、hook を消費しません。

    # 登録されている menu hooks の存在を読み取ります。メニューを待機せず、サーバー gump の存在をチェックせず、hook を消費しません。
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**パラメーターと実行の説明:**

- 登録されている menu hooks の存在を読み取ります。メニューを待機せず、サーバー gump の存在をチェックせず、hook を消費しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 登録されている menu hooks の存在を読み取ります。
#
# Integer Boolean: 1 - _manager.HasMenuHooks、0 - hooksメニュー自体がまだ存在しない可能性があります。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
