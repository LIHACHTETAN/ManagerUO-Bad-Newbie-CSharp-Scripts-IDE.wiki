# UO.RDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Synthesizes a double mouse click: right button.

## 正確な構文

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
```

## パラメーター

- `x` — Integer ウィンドウ ピクセル ClassicUO の X。世界座標ではありません。
- `y` — Integer ウィンドウ ピクセル ClassicUO の Y。世界座標ではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 2 回更新します。 There is no pause between double clicks.
- 入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. RDblClick

Synthesizes a double mouse click: right button.

Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 2 回更新します。 There is no pause between double clicks.

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RDblClick`.

#### 2. RDblClick

Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 2 回更新します。 There is no pause between double clicks.

入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RDblClick`.

#### 3. WarpMouse

入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WarpMouse`.

#### 4. RequireGameInput

入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequireGameInput`.

入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Synthesizes a double mouse click: right button.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Synthesizes a double mouse click: right button.

    # Synthesizes a double mouse click: right button.
    UO.RDblClick(100, 100)
End Sub
```

**パラメーターと実行の説明:**

- Synthesizes a double mouse click: right button.

### 明示的なオプション

```vb
# 明示的なオプション
#
# Synthesizes a double mouse click: right button.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、その後 2 つを更新します
    # times MouseButton down/up.ダブルクリックの間に一時停止はありません。

    # Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 2 回更新します。 There is no pause between double clicks.
    Dim x = 120
    Dim y = 140
    UO.RDblClick(x, y)
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 2 回更新します。 There is no pause between double clicks.

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Synthesizes a double mouse click: right button.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合は、RequireGameInput がスローされます
    # InvalidOperationException。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクト
    # depends on the current interface.

    # 入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - ウィンドウ ピクセル、適切なポイントを設定します
    UO.RDblClick(x, y)
End Sub
```

**パラメーターと実行の説明:**

- 入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

---

[ru](API-UO-RDblClick) · [en](API-UO-RDblClick-en) · [uk](API-UO-RDblClick-uk) · [de](API-UO-RDblClick-de) · [fr](API-UO-RDblClick-fr) · [it](API-UO-RDblClick-it) · [es](API-UO-RDblClick-es) · [zh-tw](API-UO-RDblClick-zh-tw) · [ja](API-UO-RDblClick-ja) · [ko](API-UO-RDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
