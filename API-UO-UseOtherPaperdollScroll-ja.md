# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。

## 正確な構文

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ObjID は、ID スクロール ボタンではなく、文字を指します。この呼び出しは、paperdoll 構造体を読み取らず、それが開かれるのを待ちません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。

ObjID は、ID スクロール ボタンではなく、文字を指します。この呼び出しは、paperdoll 構造体を読み取らず、それが開かれるのを待ちません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID は、ID スクロール ボタンではなく、文字を指します。この呼び出しは、paperdoll 構造体を読み取らず、それが開かれるのを待ちません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。

    # 指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ObjID は、ID スクロール ボタンではなく、文字を指します。この呼び出しは構造 paperdoll を読み取らず、
    # 開くのを待ちません。

    # ObjID は、ID スクロール ボタンではなく、文字を指します。この呼び出しは、paperdoll 構造体を読み取らず、それが開かれるのを待ちません。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- ObjID は、ID スクロール ボタンではなく、文字を指します。この呼び出しは、paperdoll 構造体を読み取らず、それが開かれるのを待ちません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 指定された serial から bridge.UseObject を使用し、通常は paperdoll キャラクターのロックを解除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists はローカル オブジェクトの読み込みのみをチェックします
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
