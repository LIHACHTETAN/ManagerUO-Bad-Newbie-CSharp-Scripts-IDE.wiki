# UO.Press

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

1 つまたは複数のプレス virtual ～ key を合成します。

## 正確な構文

```text
UO.Press(key:Integer) -> Unit
UO.Press(key:Integer, count:Integer) -> Unit
UO.Press(key:Integer, count:Integer, delay:Integer) -> Unit
```

## パラメーター

- `key` — Integer virtual-key Windows、byte に減少します。これは文字列ではなく、ID targetでもありません。
- `count` — Optional number of repetitions, default 1. 0/ネガティブ - 押すことも待つこともありません。
- `delay` — 最後のボタンを含め、各ボタンを押すたびにオプションでミリ秒単位の一時停止が行われます。デフォルトは105。この機能によるさらなる制限はなく、bridge.Wait によって送信されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Press はすべてのフォームを KeyPress に転送します。 KeyPress は、サイクル count>0: bridge.KeyPress(key)、bridge.Wait(delay)、count-- を実行します。 Bridge は user32 keybd_event をダウン/アップに送信します。
- 入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Press

1 つまたは複数のプレス virtual ～ key を合成します。

Press はすべてのフォームを KeyPress に転送します。 KeyPress は、サイクル count>0: bridge.KeyPress(key)、bridge.Wait(delay)、count-- を実行します。 Bridge は user32 keybd_event をダウン/アップに送信します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Press`.

#### 2. KeyPress

Press はすべてのフォームを KeyPress に転送します。 KeyPress は、サイクル count>0: bridge.KeyPress(key)、bridge.Wait(delay)、count-- を実行します。 Bridge は user32 keybd_event をダウン/アップに送信します。

入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `KeyPress`.

#### 3. KeyPress

入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `KeyPress`.

#### 4. RequireGameInput

入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequireGameInput`.

入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 1 つまたは複数のプレス virtual ～ key を合成します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 1 つまたは複数のプレス virtual ～ key を合成します。

    # 1 つまたは複数のプレス virtual ～ key を合成します。
    UO.Press(0x70)
End Sub
```

**パラメーターと実行の説明:**

- 1 つまたは複数のプレス virtual ～ key を合成します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 1 つまたは複数のプレス virtual ～ key を合成します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Press はすべてのフォームを KeyPress に転送します。 KeyPress はサイクル count>0: bridge.KeyPress(key) を実行します。
    # bridge.Wait(delay)、count--。 Bridge は user32 keybd_event をダウン/アップに送信します。

    # Press はすべてのフォームを KeyPress に転送します。 KeyPress は、サイクル count>0: bridge.KeyPress(key)、bridge.Wait(delay)、count-- を実行します。 Bridge は user32 keybd_event をダウン/アップに送信します。
    UO.Press(0x70, 2, 250)
End Sub
```

**パラメーターと実行の説明:**

- Press はすべてのフォームを KeyPress に転送します。 KeyPress は、サイクル count>0: bridge.KeyPress(key)、bridge.Wait(delay)、count-- を実行します。 Bridge は user32 keybd_event をダウン/アップに送信します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 1 つまたは複数のプレス virtual ～ key を合成します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合は、RequireGameInput がスローされます
    # エラー。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は反映されません。
    # 戻ります。

    # 入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。
    UO.Press(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**パラメーターと実行の説明:**

- 入力フォーカスのある開いたグラフィック ClassicUO が必要です。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

---

[ru](API-UO-Press) · [en](API-UO-Press-en) · [uk](API-UO-Press-uk) · [de](API-UO-Press-de) · [fr](API-UO-Press-fr) · [it](API-UO-Press-it) · [es](API-UO-Press-es) · [zh-tw](API-UO-Press-zh-tw) · [ja](API-UO-Press-ja) · [ko](API-UO-Press-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
