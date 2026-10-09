# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。

## 正確な構文

```text
UO.GetUserCodepage() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

現在のプロセスの Integer - Encoding.Default.CodePage。これは、選択した UO 音声エンコーディングではなく、.NET エンコーディングです。

## 動作

- プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。値は環境によって異なります。NET; Windows ANSI が保証されているとは見なされません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetUserCodepage

プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。

現在のプロセスの Integer - Encoding.Default.CodePage。これは、選択した UO 音声エンコーディングではなく、.NET エンコーディングです。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetUserCodepage`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。
#
# 現在のプロセスの Integer - Encoding.Default.CodePage。これは .NET エンコーディングであり、選択したものではありません
# 音声エンコーディング UO。

Sub Main()
    # プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。

    # プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。
    UO.Print(UO.GetUserCodepage())
End Sub
```

**パラメーターと実行の説明:**

- プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。
#
# 現在のプロセスの Integer - Encoding.Default.CodePage。これは .NET エンコーディングであり、選択したものではありません
# 音声エンコーディング UO。

Sub Main()
    # プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。価値は環境に依存する
    # .NET; Windows ANSI が保証されているとは見なされません。

    # プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。値は環境によって異なります。NET; Windows ANSI が保証されているとは見なされません。
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**パラメーターと実行の説明:**

- プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。値は環境によって異なります。NET; Windows ANSI が保証されているとは見なされません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。
#
# 現在のプロセスの Integer - Encoding.Default.CodePage。これは .NET エンコーディングであり、選択したものではありません
# 音声エンコーディング UO。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
