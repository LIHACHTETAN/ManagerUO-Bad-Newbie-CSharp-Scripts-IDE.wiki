# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ユーザー static レコードに ID が存在するかどうかを確認します。

## 正確な構文

```text
UO.UserStaticExists(id:Any) -> Integer
```

## パラメーター

- `id` — Integer ID AddUserStatic; graphic/typeやserialではありません。

## 戻り値

Integer Boolean: 1 - キーは state.UserStatics、0 にあります - 見つかりません。

## 動作

- runtime 辞書では ContainsKey のみがチェックされます。マップ上のオブジェクトの可視性、bridge オブジェクトの正常な作成、およびサーバー ワールドはチェックされません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. UserStaticExists

ユーザー static レコードに ID が存在するかどうかを確認します。

Integer Boolean: 1 - キーは state.UserStatics、0 にあります - 見つかりません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UserStaticExists`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ユーザー static レコードに ID が存在するかどうかを確認します。
#
# Integer Boolean: 1 - キーは state.UserStatics、0 にあります - 見つかりません。

Sub Main()
    # ユーザー static レコードに ID が存在するかどうかを確認します。

    # ユーザー static レコードに ID が存在するかどうかを確認します。
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**パラメーターと実行の説明:**

- ユーザー static レコードに ID が存在するかどうかを確認します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ユーザー static レコードに ID が存在するかどうかを確認します。
#
# Integer Boolean: 1 - キーは state.UserStatics、0 にあります - 見つかりません。

Sub Main()
    # runtime 辞書では ContainsKey のみがチェックされます。マップ上のオブジェクトの表示、成功
    # bridge オブジェクトの作成とサーバー ワールドはチェックされません。

    # runtime 辞書では ContainsKey のみがチェックされます。マップ上のオブジェクトの可視性、bridge オブジェクトの正常な作成、およびサーバー ワールドはチェックされません。
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**パラメーターと実行の説明:**

- runtime 辞書では ContainsKey のみがチェックされます。マップ上のオブジェクトの可視性、bridge オブジェクトの正常な作成、およびサーバー ワールドはチェックされません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ユーザー static レコードに ID が存在するかどうかを確認します。
#
# Integer Boolean: 1 - キーは state.UserStatics、0 にあります - 見つかりません。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
