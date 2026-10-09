# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルテキストウィンドウを開きます。

## 正確な構文

```text
UO.TextOpen() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- _textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。
- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. TextOpen

ローカルテキストウィンドウを開きます。

_textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TextOpen`.

#### 2. TextOpen

_textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TextOpen`.

アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカルテキストウィンドウを開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカルテキストウィンドウを開きます。

    # ローカルテキストウィンドウを開きます。
    UO.TextOpen()
End Sub
```

**パラメーターと実行の説明:**

- ローカルテキストウィンドウを開きます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカルテキストウィンドウを開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # _textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファー
    # 掃除されていない。再度開くと、蓄積された行が表示されます。

    # _textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**パラメーターと実行の説明:**

- _textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカルテキストウィンドウを開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # アクションはローカル インターフェイス/バッファです。ネットワークメッセージとサーバー
    # 確認はありません。

    # アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**パラメーターと実行の説明:**

- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
