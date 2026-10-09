# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Synthesizes a single mouse click: right button.

## 正確な構文

```text
UO.RClick(x:Integer, y:Integer) -> Unit
```

## パラメーター

- `x` — Integer ウィンドウ ピクセル ClassicUO の X。世界座標ではありません。
- `y` — Integer ウィンドウ ピクセル ClassicUO の Y。世界座標ではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 1 回更新します。ダブルクリックの間に一時停止はありません。
- 入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. RClick

Synthesizes a single mouse click: right button.

Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 1 回更新します。ダブルクリックの間に一時停止はありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RClick`.

#### 2. RClick

Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 1 回更新します。ダブルクリックの間に一時停止はありません。

入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RClick`.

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
# Synthesizes a single mouse click: right button.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Synthesizes a single mouse click: right button.

    # Synthesizes a single mouse click: right button.
    UO.RClick(100, 100)
End Sub
```

**パラメーターと実行の説明:**

- Synthesizes a single mouse click: right button.

### 明示的なオプション

```vb
# 明示的なオプション
#
# Synthesizes a single mouse click: right button.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、その後 1 つを更新します
    # MouseButton down/up の倍。 There is no pause between double clicks.

    # Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 1 回更新します。ダブルクリックの間に一時停止はありません。
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton down/up を 1 回更新します。ダブルクリックの間に一時停止はありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Synthesizes a single mouse click: right button.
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
    UO.RClick(x, y)
End Sub
```

**パラメーターと実行の説明:**

- 入力フォーカスのある開いたグラフィックス ウィンドウ ClassicUO が必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 mouse_event is available on Windows.ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
