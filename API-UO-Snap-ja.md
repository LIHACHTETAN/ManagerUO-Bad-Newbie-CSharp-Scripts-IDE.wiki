# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントのグラフィックス ウィンドウのスナップショットを保存します。

## 正確な構文

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## パラメーター

- `name` — オプションのファイル名。 .jpg/.jpeg は JPEG、その他/なし – PNG を選択します。名前からディレクトリが削除されます。ベース名のみが使用されます。
- `file` — オプションのファイル名。 .jpg/.jpeg は JPEG、その他/なし – PNG を選択します。名前からディレクトリが削除されます。ベース名のみが使用されます。
- `quality` — オプションの Integer、デフォルトは 100、1..100 に限定されます。 JPEG に影響します。 PNG は lossy quality を使用しません。
- `includeUI` — オプションの Boolean、デフォルトは TRUE。 FALSE は UI を使用せずに世界/照明を描画します。

## 戻り値

Integer Boolean: 1 - イメージ ファイルが保存されました、0 - キャプチャ/書き込みエラー。グラフィックス ウィンドウがないと、RequireGameView は TakeScreenshot の前にエラーをスローします。

## 動作

- TakeScreenshot は、ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、名前が空の場合は日付によって自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。
- UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG はリカバリ付きで FNA_GRAPHICS_JPEG_SAVE_QUALITY を一時的に設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として表示されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Snap

クライアントのグラフィックス ウィンドウのスナップショットを保存します。

TakeScreenshot は、ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、名前が空の場合は日付によって自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Snap`.

#### 2. Snap

TakeScreenshot は、ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、名前が空の場合は日付によって自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。

UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG はリカバリ付きで FNA_GRAPHICS_JPEG_SAVE_QUALITY を一時的に設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として表示されます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Snap`.

#### 3. TakeScreenshot

UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG はリカバリ付きで FNA_GRAPHICS_JPEG_SAVE_QUALITY を一時的に設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として表示されます。

Integer Boolean: 1 - イメージ ファイルが保存されました、0 - キャプチャ/書き込みエラー。グラフィックス ウィンドウがないと、RequireGameView は TakeScreenshot の前にエラーをスローします。

プロジェクトソース: `src/ClassicUO.Client/GameController.cs`; 機能 `TakeScreenshot`.

UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG はリカバリ付きで FNA_GRAPHICS_JPEG_SAVE_QUALITY を一時的に設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として表示されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# クライアントのグラフィックス ウィンドウのスナップショットを保存します。
#
# Integer Boolean: 1 - イメージ ファイルが保存されました、0 - キャプチャ/書き込みエラー。グラフィックウィンドウなし
# RequireGameView は TakeScreenshot の前にエラーをスローします。

Sub Main()
    # クライアントのグラフィックス ウィンドウのスナップショットを保存します。

    # クライアントのグラフィックス ウィンドウのスナップショットを保存します。
    UO.Print(UO.Snap())
End Sub
```

**パラメーターと実行の説明:**

- クライアントのグラフィックス ウィンドウのスナップショットを保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# クライアントのグラフィックス ウィンドウのスナップショットを保存します。
#
# Integer Boolean: 1 - イメージ ファイルが保存されました、0 - キャプチャ/書き込みエラー。グラフィックウィンドウなし
# RequireGameView は TakeScreenshot の前にエラーをスローします。

Sub Main()
    # TakeScreenshot は ExecutablePath/Data/Client/Screenshots に書き込み、無効な文字をクリアします
    # name。空の場合は日付によって名前が自動的に選択され、既存のファイルがある場合は _2/_3 が追加されます。
    # 任意の絶対パスは使用しません。

    # TakeScreenshot は、ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、名前が空の場合は日付によって自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**パラメーターと実行の説明:**

- TakeScreenshot は、ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、名前が空の場合は日付によって自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# クライアントのグラフィックス ウィンドウのスナップショットを保存します。
#
# Integer Boolean: 1 - イメージ ファイルが保存されました、0 - キャプチャ/書き込みエラー。グラフィックウィンドウなし
# RequireGameView は TakeScreenshot の前にエラーをスローします。

Sub Main()
    # UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG 一時的に設定
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY 修復あり。 PNG SaveAsPng。 TakeScreenshot 内のエラー
    # ログに記録し、0 を入力してください。

    # UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG はリカバリ付きで FNA_GRAPHICS_JPEG_SAVE_QUALITY を一時的に設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として表示されます。
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**パラメーターと実行の説明:**

- UI から backbuffer を読み取ります。 UI がない場合は、RenderTarget2D を作成し、ワールドをレンダリングします。 JPEG はリカバリ付きで FNA_GRAPHICS_JPEG_SAVE_QUALITY を一時的に設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として表示されます。

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
