# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

MenuPresent は WaitingMenu を直接呼び出します。

## 正確な構文

```text
UO.MenuPresent() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer Boolean: 1 - はい server menu、0 - いいえ。

## 動作

- MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録された hooks はチェックしません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

MenuPresent は WaitingMenu を直接呼び出します。

MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録された hooks はチェックしません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録された hooks はチェックしません。

Integer Boolean: 1 - はい server menu、0 - いいえ。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MenuPresent`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# MenuPresent は WaitingMenu を直接呼び出します。
#
# Integer Boolean: 1 - はい server menu、0 - いいえ。

Sub Main()
    # MenuPresent は WaitingMenu を直接呼び出します。

    # MenuPresent は WaitingMenu を直接呼び出します。
    UO.Print(UO.MenuPresent())
End Sub
```

**パラメーターと実行の説明:**

- MenuPresent は WaitingMenu を直接呼び出します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# MenuPresent は WaitingMenu を直接呼び出します。
#
# Integer Boolean: 1 - はい server menu、0 - いいえ。

Sub Main()
    # MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または
    # hooksを登録しました。

    # MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録された hooks はチェックしません。
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**パラメーターと実行の説明:**

- MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録された hooks はチェックしません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# MenuPresent は WaitingMenu を直接呼び出します。
#
# Integer Boolean: 1 - はい server menu、0 - いいえ。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
