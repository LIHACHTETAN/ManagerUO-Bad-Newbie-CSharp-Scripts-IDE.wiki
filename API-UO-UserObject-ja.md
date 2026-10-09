# UO.UserObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、graphic/type という名前ではありません。

## 正確な構文

```text
UO.UserObject(serialOrName:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- UO.UseWorldObject と同じ使用パス。このコマンドはカスタム オブジェクトを作成せず、AddObject という名前を追加しません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. UserObject

serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、graphic/type という名前ではありません。

UO.UseWorldObject と同じ使用パス。このコマンドはカスタム オブジェクトを作成せず、AddObject という名前を追加しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UserObject`.

#### 2. UseObject

UO.UseWorldObject と同じ使用パス。このコマンドはカスタム オブジェクトを作成せず、AddObject という名前を追加しません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスではなく、
# 名前はgraphic/type。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスではなく、
    # 名前はgraphic/type。

    # serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、graphic/type という名前ではありません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、graphic/type という名前ではありません。

### 明示的なオプション

```vb
# 明示的なオプション
#
# serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスではなく、
# 名前はgraphic/type。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # UO.UseWorldObject と同じ使用パス。このコマンドはカスタム オブジェクトを作成しません。
    # AddObject という名前は追加されません。

    # UO.UseWorldObject と同じ使用パス。このコマンドはカスタム オブジェクトを作成せず、AddObject という名前を追加しません。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- UO.UseWorldObject と同じ使用パス。このコマンドはカスタム オブジェクトを作成せず、AddObject という名前を追加しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# serialOrName から GetObject を解決し、UseObject を呼び出します。文字列名はオブジェクトのエイリアスではなく、
# 名前はgraphic/type。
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
        UO.UserObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-UserObject) · [en](API-UO-UserObject-en) · [uk](API-UO-UserObject-uk) · [de](API-UO-UserObject-de) · [fr](API-UO-UserObject-fr) · [it](API-UO-UserObject-it) · [es](API-UO-UserObject-es) · [zh-tw](API-UO-UserObject-zh-tw) · [ja](API-UO-UserObject-ja) · [ko](API-UO-UserObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
