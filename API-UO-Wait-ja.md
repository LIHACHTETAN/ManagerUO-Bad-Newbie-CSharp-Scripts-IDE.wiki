# UO.Wait

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のスクリプトを指定ミリ秒待機させます。状態確認の間に入れ、休止のないループを避けるために使います。

## 正確な構文

```text
UO.Wait(WaitTimeMS:Any) -> Unit
```

## パラメーター

- `WaitTimeMS` — 整数のミリ秒です。1000 は1秒で、0..2147483647 を使用してください。歩数、秒数、サーバー確認のタイムアウトではありません。

## 戻り値

Unit：戻り値はありません。独立した行で呼びます。待機終了はアイテム移動、詠唱終了、接続成功を証明しません。状態を別途確認してください。

## 動作

- 現在のプロシージャが待機する間もゲームループと他のスクリプトは動作します。スクリプトの取り消しは取消トークンで待機を中断します。システムのスケジューリングやハンドラーにより時間が延びるため、正確なフレーム間隔は保証しません。非同期処理には Basic の Delay と Await も使えます。
- UO.Wait は正の時間を最大25ミリ秒ずつに分け、その間に UO イベントを確認します。組み込み wait と sleep は同じ Basic 関数で、存在するエンジンタイマーや callback を処理しますが、旧 UO イベントを直接ディスパッチしません。UO.SetEvent 使用時は完全には置き換えられません。
- ゼロは実際の待機を作らず、高速ループの間隔調整には不向きです。負数は無限待機ではありません。UO.Wait は0に丸めます。wait/sleep は callback が有効なら負数を拒否する場合があり、そうでなければクライアント側では待ちません。非負の値だけを使ってください。
- [Basic.WaitUntil](API-Basic-WaitUntil) · [Basic.Timers](API-Basic-Timers) · [Delay](API-Delay)

### 内部関数：呼び出しから結果まで

現在のスクリプトを指定ミリ秒待機させます。状態確認の間に入れ、休止のないループを避けるために使います。

#### 1. WaitWithEvents

整数のミリ秒です。1000 は1秒で、0..2147483647 を使用してください。歩数、秒数、サーバー確認のタイムアウトではありません。

UO.Wait は正の時間を最大25ミリ秒ずつに分け、その間に UO イベントを確認します。組み込み wait と sleep は同じ Basic 関数で、存在するエンジンタイマーや callback を処理しますが、旧 UO イベントを直接ディスパッチしません。UO.SetEvent 使用時は完全には置き換えられません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `WaitWithEvents`.

#### 2. Wait

整数のミリ秒です。1000 は1秒で、0..2147483647 を使用してください。歩数、秒数、サーバー確認のタイムアウトではありません。

UO.Wait は正の時間を最大25ミリ秒ずつに分け、その間に UO イベントを確認します。組み込み wait と sleep は同じ Basic 関数で、存在するエンジンタイマーや callback を処理しますが、旧 UO イベントを直接ディスパッチしません。UO.SetEvent 使用時は完全には置き換えられません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `Wait`.

#### 3. WaitWithTimers

現在のプロシージャが待機する間もゲームループと他のスクリプトは動作します。スクリプトの取り消しは取消トークンで待機を中断します。システムのスケジューリングやハンドラーにより時間が延びるため、正確なフレーム間隔は保証しません。非同期処理には Basic の Delay と Await も使えます。

ゼロは実際の待機を作らず、高速ループの間隔調整には不向きです。負数は無限待機ではありません。UO.Wait は0に丸めます。wait/sleep は callback が有効なら負数を拒否する場合があり、そうでなければクライアント側では待ちません。非負の値だけを使ってください。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/Interpreter.Timers.cs`; 関数 `WaitWithTimers`.

#### 4. Wait

整数のミリ秒です。1000 は1秒で、0..2147483647 を使用してください。歩数、秒数、サーバー確認のタイムアウトではありません。

現在のプロシージャが待機する間もゲームループと他のスクリプトは動作します。スクリプトの取り消しは取消トークンで待機を中断します。システムのスケジューリングやハンドラーにより時間が延びるため、正確なフレーム間隔は保証しません。非同期処理には Basic の Delay と Await も使えます。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `Wait`.




## 使用例

### UO.Wait — 1

```vb
# UO.Wait — 1
#
# 現在のスクリプトを指定ミリ秒待機させます。状態確認の間に入れ、休止のないループを避けるために使います。
#
# Unit：戻り値はありません。独立した行で呼びます。待機終了はアイテム移動、詠唱終了、接続成功を証明しません。状態を別途確認してください。

SUB Main()
    # 250 は4分の1秒です。次の命令は待機後に実行されます。Delay complete は例の文字列で、戻り値ではありません。

    UO.Wait(250)
    UO.Print("Delay complete")
END SUB
```

**パラメーターと実行の説明:**

- 250 は4分の1秒です。次の命令は待機後に実行されます。Delay complete は例の文字列で、戻り値ではありません。

### UO.Wait — 2

```vb
# UO.Wait — 2
#
# 現在のスクリプトを指定ミリ秒待機させます。状態確認の間に入れ、休止のないループを避けるために使います。
#
# Unit：戻り値はありません。独立した行で呼びます。待機終了はアイテム移動、詠唱終了、接続成功を証明しません。状態を別途確認してください。

SUB Main()
    # WaitForOnline はここで完全に定義されています。20 は250ミリ秒の待機を最大20回許可します。各待機の前と最後の待機後に接続を確認します。補助関数は
    # Connected（1/0）を返しますが、待機命令自体に戻り値や接続処理はありません。

    RETURN WaitForOnline(20)
END SUB

SUB WaitForOnline(checks)
    WHILE checks > 0
        IF UO.Connected() THEN
            RETURN 1
        END IF
        UO.Wait(250)
        checks = checks - 1
    WEND
    RETURN UO.Connected()
END SUB
```

**パラメーターと実行の説明:**

- WaitForOnline はここで完全に定義されています。20 は250ミリ秒の待機を最大20回許可します。各待機の前と最後の待機後に接続を確認します。補助関数は Connected（1/0）を返しますが、待機命令自体に戻り値や接続処理はありません。

### UO.Wait — 3

```vb
# UO.Wait — 3
#
# 現在のスクリプトを指定ミリ秒待機させます。状態確認の間に入れ、休止のないループを避けるために使います。
#
# Unit：戻り値はありません。独立した行で呼びます。待機終了はアイテム移動、詠唱終了、接続成功を証明しません。状態を別途確認してください。

SUB Main()
    # ループは重量をちょうど3回読み、間に500ミリ秒の待機が2回あります。最後の待機はありません。最初と重量変更時だけ表示します。previous
    # は比較用の値であり、ゲーム内の重量を設定しません。

    VAR previous = -1
    VAR checks = 0
    WHILE checks < 3
        VAR weight = UO.Weight()
        IF weight <> previous THEN
            UO.Print("Weight: " + CStr(weight))
            previous = weight
        END IF
        checks = checks + 1
        IF checks < 3 THEN
            UO.Wait(500)
        END IF
    WEND
END SUB
```

**パラメーターと実行の説明:**

- ループは重量をちょうど3回読み、間に500ミリ秒の待機が2回あります。最後の待機はありません。最初と重量変更時だけ表示します。previous は比較用の値であり、ゲーム内の重量を設定しません。

[Русский](API-UO-Wait) · [English](API-UO-Wait-en) · [Українська](API-UO-Wait-uk) · [Deutsch](API-UO-Wait-de) · [Français](API-UO-Wait-fr) · [Italiano](API-UO-Wait-it) · [Español](API-UO-Wait-es) · [繁體中文](API-UO-Wait-zh-tw) · [日本語](API-UO-Wait-ja) · [한국어](API-UO-Wait-ko)
