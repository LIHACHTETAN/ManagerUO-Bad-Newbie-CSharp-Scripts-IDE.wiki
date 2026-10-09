# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

_world.ServerMenus.Snapshot().Length != 0 を読み取ります。

## 正確な構文

```text
UO.WaitingMenu() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer Boolean: 1 - ServerMenus には少なくとも 1 つのメニューがありますが、0 にはメニューがありません。これはスクリプトを待つのではなく、メニューを持っています。

## 動作

- _world.ServerMenus.Snapshot().Length != 0 を読み取ります。 Legacy server menus は、通常のサーバー gumps およびコンテキスト メニューから分離されています。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitingMenu

_world.ServerMenus.Snapshot().Length != 0 を読み取ります。

_world.ServerMenus.Snapshot().Length != 0 を読み取ります。 Legacy server menus は、通常のサーバー gumps およびコンテキスト メニューから分離されています。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitingMenu`.

#### 2. WaitingMenu

_world.ServerMenus.Snapshot().Length != 0 を読み取ります。 Legacy server menus は、通常のサーバー gumps およびコンテキスト メニューから分離されています。

Integer Boolean: 1 - ServerMenus には少なくとも 1 つのメニューがありますが、0 にはメニューがありません。これはスクリプトを待つのではなく、メニューを持っています。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitingMenu`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# _world.ServerMenus.Snapshot().Length != 0 を読み取ります。
#
# Integer Boolean: 1 - ServerMenus には少なくとも 1 つのメニューがありますが、0 にはメニューがありません。これはメニューの存在ではなく、
# スクリプトを待っています。

Sub Main()
    # _world.ServerMenus.Snapshot().Length != 0 を読み取ります。

    # _world.ServerMenus.Snapshot().Length != 0 を読み取ります。
    UO.Print(UO.WaitingMenu())
End Sub
```

**パラメーターと実行の説明:**

- _world.ServerMenus.Snapshot().Length != 0 を読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# _world.ServerMenus.Snapshot().Length != 0 を読み取ります。
#
# Integer Boolean: 1 - ServerMenus には少なくとも 1 つのメニューがありますが、0 にはメニューがありません。これはメニューの存在ではなく、
# スクリプトを待っています。

Sub Main()
    # _world.ServerMenus.Snapshot().Length != 0 を読み取ります。 Legacy server menus は通常とは分離されています
    # サーバー gumps とコンテキスト メニュー。

    # _world.ServerMenus.Snapshot().Length != 0 を読み取ります。 Legacy server menus は、通常のサーバー gumps およびコンテキスト メニューから分離されています。
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**パラメーターと実行の説明:**

- _world.ServerMenus.Snapshot().Length != 0 を読み取ります。 Legacy server menus は、通常のサーバー gumps およびコンテキスト メニューから分離されています。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# _world.ServerMenus.Snapshot().Length != 0 を読み取ります。
#
# Integer Boolean: 1 - ServerMenus には少なくとも 1 つのメニューがありますが、0 にはメニューがありません。これはメニューの存在ではなく、
# スクリプトを待っています。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
