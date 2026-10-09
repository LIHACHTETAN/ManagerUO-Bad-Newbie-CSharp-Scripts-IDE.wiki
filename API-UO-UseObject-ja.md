# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。この項目は type では検索されません。

## 正確な構文

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- GetObject はエイリアスを解決します。不明な名前は -1 を与えます。 runtime を呼び出した後、TicksUse を UO.Timer の値で更新します。これはリクエストの瞬間であり、サーバーの確認ではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. UseObject

serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。この項目は type では検索されません。

GetObject はエイリアスを解決します。不明な名前は -1 を与えます。 runtime を呼び出した後、TicksUse を UO.Timer の値で更新します。これはリクエストの瞬間であり、サーバーの確認ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UseObject`.

#### 2. UseObject

GetObject はエイリアスを解決します。不明な名前は -1 を与えます。 runtime を呼び出した後、TicksUse を UO.Timer の値で更新します。これはリクエストの瞬間であり、サーバーの確認ではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。件名
# type は検索されませんでした。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。件名
    # type は検索されませんでした。

    # serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。この項目は type では検索されません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。この項目は type では検索されません。

### 明示的なオプション

```vb
# 明示的なオプション
#
# serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。件名
# type は検索されませんでした。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # GetObject はエイリアスを解決します。不明な名前は -1 を与えます。 runtime を呼び出した後、TicksUse が更新されます
    # 値UO.Timer;これはリクエストの瞬間であり、サーバーの確認ではありません。

    # GetObject はエイリアスを解決します。不明な名前は -1 を与えます。 runtime を呼び出した後、TicksUse を UO.Timer の値で更新します。これはリクエストの瞬間であり、サーバーの確認ではありません。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- GetObject はエイリアスを解決します。不明な名前は -1 を与えます。 runtime を呼び出した後、TicksUse を UO.Timer の値で更新します。これはリクエストの瞬間であり、サーバーの確認ではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# serial によるオブジェクトの使用を要求します。 Bridge は GameActions.DoubleClick を呼び出します。件名
# type は検索されませんでした。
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
        UO.UseObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
