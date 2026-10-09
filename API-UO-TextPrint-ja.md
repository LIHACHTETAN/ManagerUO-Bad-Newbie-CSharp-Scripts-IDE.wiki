# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル テキスト ウィンドウに行を追加して開きます。

## 正確な構文

```text
UO.TextPrint(text:String) -> Unit
```

## パラメーター

- `text` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 制限が MaxTextWindowLines=2000 の場合、古い行を削除し、text または空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これは日記の UO.Print ではなく、サーバーに向けたスピーチでもありません。
- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. TextPrint

ローカル テキスト ウィンドウに行を追加して開きます。

制限が MaxTextWindowLines=2000 の場合、古い行を削除し、text または空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これは日記の UO.Print ではなく、サーバーに向けたスピーチでもありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TextPrint`.

#### 2. TextPrint

制限が MaxTextWindowLines=2000 の場合、古い行を削除し、text または空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これは日記の UO.Print ではなく、サーバーに向けたスピーチでもありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TextPrint`.

アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカル テキスト ウィンドウに行を追加して開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカル テキスト ウィンドウに行を追加して開きます。

    # ローカル テキスト ウィンドウに行を追加して開きます。
    UO.TextPrint("Example")
End Sub
```

**パラメーターと実行の説明:**

- ローカル テキスト ウィンドウに行を追加して開きます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカル テキスト ウィンドウに行を追加して開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 制限が MaxTextWindowLines=2000 の場合、古い行を削除し、text または空を追加します。
    # 行で、_textWindowOpen=true を設定し、ウィンドウを表示します。これは雑誌の UO.Print ではなく、スピーチでもありません
    # サーバー。

    # 制限が MaxTextWindowLines=2000 の場合、古い行を削除し、text または空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これは日記の UO.Print ではなく、サーバーに向けたスピーチでもありません。
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**パラメーターと実行の説明:**

- 制限が MaxTextWindowLines=2000 の場合、古い行を削除し、text または空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これは日記の UO.Print ではなく、サーバーに向けたスピーチでもありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカル テキスト ウィンドウに行を追加して開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # アクションはローカル インターフェイス/バッファです。ネットワークメッセージとサーバー
    # 確認はありません。

    # アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**パラメーターと実行の説明:**

- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
