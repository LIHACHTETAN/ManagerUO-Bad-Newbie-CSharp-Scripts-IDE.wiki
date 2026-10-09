# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

自身の Gargoyle のフライトを切り替えるリクエスト: 地上からフライト、フライトから地上。これはアクションであり、UO.Flying() は状態をチェックするだけです。このコマンドは、特定のモードを必要とするルートの前に役立ちます。

## 正確な構文

```text
UO.ToggleFly() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。これは TRUE/FALSE やサーバーの確認ではありません。サーバー応答を処理した後、UO.Flying()を使用して実際の結果を確認します。

## 動作

- 唯一の形式は、ID、座標、パラメータ TRUE/FALSE を含まない UO.ToggleFly() です。あなたのキャラクターに関連します。別のmobileのフライトは変更できません。
- サブコマンド 0x0032 を使用してリクエスト 0xBF を送信します。呼び出し自体は、競合、プロトコル バージョン、サーバーのアクセス許可、または現在のモードをチェックしません。フライト サポートを備えたサーバー上の独自の Gargoyle に選択してください。
- サーバーに障害が発生する可能性があり、ステータスの更新は後で行われます。待機ループ内で ToggleFly を呼び出さないでください。再度呼び出すと、前の切り替えがキャンセルされる可能性があります。リクエストを 1 つ送信し、タイムアウトになるまで Flying を読み取ります。
- Zの高さと飛行標識は別データです。 UO.Flying() は、Integer 1/TRUE または 0/FALSE を返します。文字がない場合や旧プロトコルの場合はFALSEも可能です。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ブランチ togglefly は bridge.ToggleFly を呼び出します。

モードの確認を待たずに、すぐに Unit を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Invoke 経由でゲーム ストリームに送信されます。

新しいフラグ Flying をローカルに割り当てません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

パッケージ 0xBF / 0x0032 を生成します。

受け入れと新しいステータスはサーバーによって決定されます。 API は確認応答を返しません。

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

以下の EnsureFlight は完全な関数 BASIC です。初期モードをチェックし、1 つのコマンドを送信し、一定時間その状態を待ちます。


## 使用例

### 必要に応じてフライトを有効にし、結果を確認します

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**パラメーターと実行の説明:**

- この例は、フライトをサポートするサーバー上の Gargoyle を対象としています。 EnsureFlight(timeoutMs) は、飛行が観察された場合は 1/TRUE を返し、そうでない場合は 0/FALSE を返します。 2000 — ミリ秒単位の待機制限。 50 ミリ秒ごとにチェックします。すでに飛行している場合、ToggleFly は呼び出されません。最大 1 つのリクエストが送信され、その後、応答ステータスがチェックされます。スクリプトの一時停止/スケジューラの遅延により、リアルタイム時間が増加する可能性があります。

### 飛行中のみ搭乗をリクエストする

```vb
SUB Main()
    # フライトがすでにオフになっている場合、またはキャラクターが見つからない場合は、モードを変更しません。
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 40 が 50 ミリ秒待機するまで、リクエストは 1 つだけです。 Connected チェックにより、シャットダウンが正常な着陸として受け入れられなくなります。スクリプトを一時停止すると、実際の時間が長くなる可能性があります。

### ホットキーの手動切り替えコマンド

```vb
SUB Main()
    # 意識のあるtoggle: 状態は反対方向に変化します。
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 つの切り替えリクエストのキーに Main を割り当てます。これは EnsureFlight ではありません。飛行中にもう一度押すと着陸が要求されます。キーの繰り返しまたは 2 つの並列スクリプトで複数のリクエストを送信できます。ここにはリミッターは設置されていません。

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
