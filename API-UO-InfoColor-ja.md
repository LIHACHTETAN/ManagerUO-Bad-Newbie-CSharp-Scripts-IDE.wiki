# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

既知のオブジェクト hue を出力します。

## 正確な構文

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## パラメーター

- `object` — オプションの serial/エイリアス。引数なし - self ではなく、bridge.LastTarget。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は bridge.GetColor を読み取り、X4 から 0x をフォーマットし、SystemMessage を介して出力します。値 Integer には、GetColor を使用します。このコマンドの結果は hue を返しません。
- ローカルカラーは判読可能です。未知のオブジェクトは、ルール bridge (通常は 0) に従って値 GetColor を与えます。 hue がゼロであること自体は、オブジェクトが存在しないことを証明するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

既知のオブジェクト hue を出力します。

ExecuteLegacyManualAlias は bridge.GetColor を読み取り、X4 から 0x をフォーマットし、SystemMessage を介して出力します。値 Integer には、GetColor を使用します。このコマンドの結果は hue を返しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias は bridge.GetColor を読み取り、X4 から 0x をフォーマットし、SystemMessage を介して出力します。値 Integer には、GetColor を使用します。このコマンドの結果は hue を返しません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetColor`.

ローカルカラーは判読可能です。未知のオブジェクトは、ルール bridge (通常は 0) に従って値 GetColor を与えます。 hue がゼロであること自体は、オブジェクトが存在しないことを証明するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 既知のオブジェクト hue を出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 既知のオブジェクト hue を出力します。

    # 既知のオブジェクト hue を出力します。
    UO.InfoColor()
End Sub
```

**パラメーターと実行の説明:**

- 既知のオブジェクト hue を出力します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 既知のオブジェクト hue を出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は bridge.GetColor を読み取り、X4 から 0x をフォーマットし、経由で出力します。
    # SystemMessage。値 Integer には、GetColor を使用します。このコマンドは結果を返しません
    # hue.

    # ExecuteLegacyManualAlias は bridge.GetColor を読み取り、X4 から 0x をフォーマットし、SystemMessage を介して出力します。値 Integer には、GetColor を使用します。このコマンドの結果は hue を返しません。
    UO.InfoColor("self")
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は bridge.GetColor を読み取り、X4 から 0x をフォーマットし、SystemMessage を介して出力します。値 Integer には、GetColor を使用します。このコマンドの結果は hue を返しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 既知のオブジェクト hue を出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカルカラーは判読可能です。未知のオブジェクトは、ルール bridge に従って値 GetColor を与えます (通常は
    # 0）。 hue がゼロであること自体は、オブジェクトが存在しないことを証明するものではありません。

    # ローカルカラーは判読可能です。未知のオブジェクトは、ルール bridge (通常は 0) に従って値 GetColor を与えます。 hue がゼロであること自体は、オブジェクトが存在しないことを証明するものではありません。
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**パラメーターと実行の説明:**

- ローカルカラーは判読可能です。未知のオブジェクトは、ルール bridge (通常は 0) に従って値 GetColor を与えます。 hue がゼロであること自体は、オブジェクトが存在しないことを証明するものではありません。

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
