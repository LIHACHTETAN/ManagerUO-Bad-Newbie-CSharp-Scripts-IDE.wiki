# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルフラグ SilentMode runtime を変更します。

## 正確な構文

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## パラメーター

- `Value` — 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ローカルフラグ SilentMode runtime を変更します。

SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GumpLinesResult`.

SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。


## 使用例

### 直接電話

```vb

Sub Main()
    # SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1
    # ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

    UO.SetSilentMode(1)
End Sub
```

**パラメーターと実行の説明:**

- SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

### 明示的なオプション

```vb

Sub Main()
    # SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1
    # ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

    UO.SetSilentMode(0)
End Sub
```

**パラメーターと実行の説明:**

- SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

### 完全なヘルパー機能

```vb

Sub Main()
    # SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1
    # ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**パラメーターと実行の説明:**

- SilentMode を 0/1 で保存します。GumpLinesResult はこのフラグを読み、0 なら GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription の空でない結果をテキストウィンドウにも表示して開き、1 ならこの追加表示を抑えます。返す配列は変わりません。他の Print、音、サーバーメッセージには影響しません。

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
