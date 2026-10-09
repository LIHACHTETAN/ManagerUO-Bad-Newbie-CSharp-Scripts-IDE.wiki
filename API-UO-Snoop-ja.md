# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。

## 正確な構文

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## パラメーター

- `container` — オプションの serial/エイリアス。デフォルトはbridge.LastTargetです。このコマンドは、IsContainer または所属をチェックしません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double-click リクエストであり、Snooping スキルの個別のクライアント アルゴリズムではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。

ExecuteLegacyManualAlias は bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double-click リクエストであり、Snooping スキルの個別のクライアント アルゴリズムではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias は bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double-click リクエストであり、Snooping スキルの個別のクライアント アルゴリズムではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。

    # コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。
    UO.Snoop()
End Sub
```

**パラメーターと実行の説明:**

- コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは正常です
    # double-click はリクエストであり、Snooping スキルの個別のクライアント アルゴリズムではありません。

    # ExecuteLegacyManualAlias は bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double-click リクエストであり、Snooping スキルの個別のクライアント アルゴリズムではありません。
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double-click リクエストであり、Snooping スキルの個別のクライアント アルゴリズムではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
