# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

UO.GetGlobal で読み取る名前付き設定を書き込みます。同じキーへの再書き込みは値を置き換えます。

## 正確な構文

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## パラメーター

- `name` — 短い形式の名前です。大文字と小文字を区別するため、"Loot" と "loot" は別のキーです。ファイルパスではありません。
- `GlobalRegion` — GlobalRegion は任意の領域名、VarName はそのキーです。両方とも文字列に変換され、この形式では大文字と小文字を区別しません。0 と 1 も使えますが、プロファイル間共有やサーバー保存を有効にする値ではありません。名前に区切り文字 U+001F を含めないでください。
- `VarName` — GlobalRegion は任意の領域名、VarName はそのキーです。両方とも文字列に変換され、この形式では大文字と小文字を区別しません。0 と 1 も使えますが、プロファイル間共有やサーバー保存を有効にする値ではありません。名前に区切り文字 U+001F を含めないでください。
- `value` — 保存する値です。短い形式は String、Integer、Decimal を受け付けますが、文字列として保存します。数値のオーバーロードは現在の .NET カルチャを使います。移植可能な数値文字列には CStr(number) を渡してください。領域付き形式の VarValue も文字列になります。
- `VarValue` — 保存する値です。短い形式は String、Integer、Decimal を受け付けますが、文字列として保存します。数値のオーバーロードは現在の .NET カルチャを使います。移植可能な数値文字列には CStr(number) を渡してください。領域付き形式の VarValue も文字列になります。

## 戻り値

Unit：戻り値はありません。独立した文として呼び出し、結果を代入したり TRUE と比較したりしないでください。

## 動作

- 短い形式と領域付き形式は、現在の実行状態にある独立した保存領域です。SetGlobal("x", value) は GetGlobal(0, "x") に書き込みません。状態スナップショットには両方が含まれますが、呼び出し自体はファイルを保存しません。ディスクへの保存はプロファイル保存機構が行います。他のプロファイルには自動で共有されません。グローバル VAR/Dim と GList も別の機構です。
- GetGlobal だけでは、短い形式に保存した "N/A" や領域付き形式に保存した "" を、キーの不在と区別できません。不在マーカーをデータとして使わないか、存在確認用の別キーを用意してください。数値変換の前に文字列を確認します。
- 保存する値です。短い形式は String、Integer、Decimal を受け付けますが、文字列として保存します。数値のオーバーロードは現在の .NET カルチャを使います。移植可能な数値文字列には CStr(number) を渡してください。領域付き形式の VarValue も文字列になります。
- [UO.GetGlobal](API-UO-GetGlobal-ja) · [UO.SetGlobal](API-UO-SetGlobal-ja) · [UO.GListGet](API-UO-GListGet-ja)
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数：呼び出しから結果まで

UO.GetGlobal で読み取る名前付き設定を書き込みます。同じキーへの再書き込みは値を置き換えます。

#### 1. SetGlobal

name, value

Globals は辞書をロックします。SetGlobal は数値を文字列に変換して完全一致するキーに書き込みます。GetGlobal は同じキーを検索し、なければ "N/A" を返します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; 関数 `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility は Text で引数を変換し、領域と名前を U+001F で結合します。GlobalVariables は大文字と小文字を区別しません。書き込みは値を置換し、キーがない読み取りは空文字列を返します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture は両方の辞書をスナップショットへコピーします。Restore は短い名前に Globals.Replace を呼び出し、領域の GlobalVariables を置換します。短い名前の大小文字の違いは保持され、このコード自体はファイルを書き込みません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; 関数 `Capture`.

GetGlobal だけでは、短い形式に保存した "N/A" や領域付き形式に保存した "" を、キーの不在と区別できません。不在マーカーをデータとして使わないか、存在確認用の別キーを用意してください。数値変換の前に文字列を確認します。


## 使用例

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# UO.GetGlobal で読み取る名前付き設定を書き込みます。同じキーへの再書き込みは値を置き換えます。
#
# Unit：戻り値はありません。独立した文として呼び出し、結果を代入したり TRUE と比較したりしないでください。

SUB Main()
    # 待ち時間：manual.delay は名前、350/600 はミリ秒です。Val の前に IsNumeric で確認します。WAIT
    # はこのスクリプトだけを一時停止し、通信速度は変えません。

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 待ち時間：manual.delay は名前、350/600 はミリ秒です。Val の前に IsNumeric で確認します。WAIT はこのスクリプトだけを一時停止し、通信速度は変えません。

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# UO.GetGlobal で読み取る名前付き設定を書き込みます。同じキーへの再書き込みは値を置き換えます。
#
# Unit：戻り値はありません。独立した文として呼び出し、結果を代入したり TRUE と比較したりしないでください。

SUB Main()
    # モード：manual と gather は別の領域、mode はキーです。MANUAL/MODE で manual/mode を取得できます。hide のときだけ Hiding
    # を要求します。SetGlobal 自体はゲーム操作をしません。

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- モード：manual と gather は別の領域、mode はキーです。MANUAL/MODE で manual/mode を取得できます。hide のときだけ Hiding を要求します。SetGlobal 自体はゲーム操作をしません。

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# UO.GetGlobal で読み取る名前付き設定を書き込みます。同じキーへの再書き込みは値を置き換えます。
#
# Unit：戻り値はありません。独立した文として呼び出し、結果を代入したり TRUE と比較したりしないでください。

SUB Main()
    # ReadDelay(name, fallback) の全体を示しています。値がない、数値でない、または 50–5000 の範囲外なら 350
    # ミリ秒を使います。ループは三回の待機で終わり、無限に再試行しません。

    UO.SetGlobal("manual.delay", "invalid")
    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**パラメーターと実行の説明:**

- ReadDelay(name, fallback) の全体を示しています。値がない、数値でない、または 50–5000 の範囲外なら 350 ミリ秒を使います。ループは三回の待機で終わり、無限に再試行しません。

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
