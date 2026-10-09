# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル テキスト ウィンドウを閉じて、バッファを保存します。

## 正確な構文

```text
UO.TextClose() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 既存の YokoTextWindowGump の _textWindowOpen=false および Dispose を指定します。 _textWindow リストはクリアされません。 TextOpen は再びラインを表示します。
- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. TextClose

ローカル テキスト ウィンドウを閉じて、バッファを保存します。

既存の YokoTextWindowGump の _textWindowOpen=false および Dispose を指定します。 _textWindow リストはクリアされません。 TextOpen は再びラインを表示します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TextClose`.

#### 2. TextClose

既存の YokoTextWindowGump の _textWindowOpen=false および Dispose を指定します。 _textWindow リストはクリアされません。 TextOpen は再びラインを表示します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TextClose`.

アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカル テキスト ウィンドウを閉じて、バッファを保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカル テキスト ウィンドウを閉じて、バッファを保存します。

    # ローカル テキスト ウィンドウを閉じて、バッファを保存します。
    UO.TextClose()
End Sub
```

**パラメーターと実行の説明:**

- ローカル テキスト ウィンドウを閉じて、バッファを保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカル テキスト ウィンドウを閉じて、バッファを保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 既存の YokoTextWindowGump の _textWindowOpen=false および Dispose を指定します。リスト _textWindow ではありません
    # クリアされました。 TextOpen の行が再び表示されます。

    # 既存の YokoTextWindowGump の _textWindowOpen=false および Dispose を指定します。 _textWindow リストはクリアされません。 TextOpen は再びラインを表示します。
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**パラメーターと実行の説明:**

- 既存の YokoTextWindowGump の _textWindowOpen=false および Dispose を指定します。 _textWindow リストはクリアされません。 TextOpen は再びラインを表示します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカル テキスト ウィンドウを閉じて、バッファを保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # アクションはローカル インターフェイス/バッファです。ネットワークメッセージとサーバー
    # 確認はありません。

    # アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**パラメーターと実行の説明:**

- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
