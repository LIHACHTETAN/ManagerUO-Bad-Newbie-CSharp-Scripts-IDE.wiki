# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後にゲーム接続が切れた日時を返します。切断の診断や終了済み接続の時間の見積もりに使い、ログイン試行回数は返しません。

## 正確な構文

```text
UO.DisconnectedTime() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Decimal：1899-12-30からの日数と時刻の小数部。切断後はクライアントが切断を検出した日時、最初の切断前はセッション所有者を作成した日時です。オフラインのフラグやミリ秒ではありません。

## 動作

- 引数はありません。同じセッション所有者の全スクリプトで履歴を共有します。遅いスクリプト開始、一時停止、IDEを閉じる操作では変わりません。所有プロセスを新しくすると履歴も新しくなります。全接続の一覧ではありません。
- 世界へ入らずにログインに失敗した場合は成功した接続に数えません。オフライン状態を繰り返し調べても切断日時は変わりません。現在の状態は日時が0以外かではなくUO.Connected()で調べます。
- コンピューターのローカル時計を使います。差に86400を掛けると暦上の秒数になりますが、時計やタイムゾーンの変更の影響を受けます。制限時間には単調増加のTimer()を使います。別々の呼び出しは原子的なスナップショットではなく、日時は一意な接続IDでもありません。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

### 内部関数：呼び出しから結果まで

実際のC#内部処理です。例に登場するユーザー関数はすべて定義を示しています。

#### 1. EnterWorld

EnterWorldで入場を記録し、Updateで通信喪失を検出します。Clearは世界を消去する前に退出を記録し、接続履歴は残します。

引数はありません。同じセッション所有者の全スクリプトで履歴を共有します。遅いスクリプト開始、一時停止、IDEを閉じる操作では変わりません。所有プロセスを新しくすると履歴も新しくなります。全接続の一覧ではありません。

プロジェクトのソース: `src/ClassicUO.Client/Network/PacketHandlers.cs`; 関数 `EnterWorld`.

#### 2. Update

EnterWorldで入場を記録し、Updateで通信喪失を検出します。Clearは世界を消去する前に退出を記録し、接続履歴は残します。

引数はありません。同じセッション所有者の全スクリプトで履歴を共有します。遅いスクリプト開始、一時停止、IDEを閉じる操作では変わりません。所有プロセスを新しくすると履歴も新しくなります。全接続の一覧ではありません。

プロジェクトのソース: `src/ClassicUO.Client/Game/World.cs`; 関数 `Update`.

#### 3. Clear

EnterWorldで入場を記録し、Updateで通信喪失を検出します。Clearは世界を消去する前に退出を記録し、接続履歴は残します。

世界へ入らずにログインに失敗した場合は成功した接続に数えません。オフライン状態を繰り返し調べても切断日時は変わりません。現在の状態は日時が0以外かではなくUO.Connected()で調べます。

プロジェクトのソース: `src/ClassicUO.Client/Game/World.cs`; 関数 `Clear`.

#### 4. Observe

Observeはオンラインとオフラインの間の遷移時だけ日時を変えます。コンストラクターは初期切断日時を設定し、ログイン日時は空にします。

世界へ入らずにログインに失敗した場合は成功した接続に数えません。オフライン状態を繰り返し調べても切断日時は変わりません。現在の状態は日時が0以外かではなくUO.Connected()で調べます。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; 関数 `Observe`.

#### 5. GetConnectionTimes

ブリッジがセッションスレッドで両日時を読みます。Runtimeは復元された古いスクリプト状態よりもこの履歴を優先し、DateTimeをToOADateで変換します。

引数はありません。同じセッション所有者の全スクリプトで履歴を共有します。遅いスクリプト開始、一時停止、IDEを閉じる操作では変わりません。所有プロセスを新しくすると履歴も新しくなります。全接続の一覧ではありません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `GetConnectionTimes`.

#### 6. UpdateConnectionState

ブリッジがセッションスレッドで両日時を読みます。Runtimeは復元された古いスクリプト状態よりもこの履歴を優先し、DateTimeをToOADateで変換します。

Decimal：1899-12-30からの日数と時刻の小数部。切断後はクライアントが切断を検出した日時、最初の切断前はセッション所有者を作成した日時です。オフラインのフラグやミリ秒ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `UpdateConnectionState`.

コンピューターのローカル時計を使います。差に86400を掛けると暦上の秒数になりますが、時計やタイムゾーンの変更の影響を受けます。制限時間には単調増加のTimer()を使います。別々の呼び出しは原子的なスナップショットではなく、日時は一意な接続IDでもありません。


## 使用例

### 終了済み接続の時間を見積もる

```vb
# 終了済み接続の時間を見積もる
#
# 最後にゲーム接続が切れた日時を返します。切断の診断や終了済み接続の時間の見積もりに使い、ログイン試行回数は返しません。
#
# Decimal：1899-12-30からの日数と時刻の小数部。切断後はクライアントが切断を検出した日時、最初の切断前はセッション所有者を作成した日時です。オフラインのフラグやミリ秒ではありません。

SUB Main()
    # CompletedConnectionSeconds()は秒数を返し、終了済み接続がないか読み取り中に入場が変われば-1です。86400は1日の秒数です。最後の入場と切断の組だけを使い、履歴を合算しません。
    # WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**パラメーターと実行の説明:**

- CompletedConnectionSeconds()は秒数を返し、終了済み接続がないか読み取り中に入場が変われば-1です。86400は1日の秒数です。最後の入場と切断の組だけを使い、履歴を合算しません。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

### 短いオフライン待機後にログインを要求する

```vb
# 短いオフライン待機後にログインを要求する
#
# 最後にゲーム接続が切れた日時を返します。切断の診断や終了済み接続の時間の見積もりに使い、ログイン試行回数は返しません。
#
# Decimal：1899-12-30からの日数と時刻の小数部。切断後はクライアントが切断を検出した日時、最初の切断前はセッション所有者を作成した日時です。オフラインのフラグやミリ秒ではありません。

SUB Main()
    # 自動一時停止が有効ならこの制御スクリプトは終了します。オフラインで実行するには事前に無効化します。WAIT(1000)後にオフラインと切断日時の不変を再確認します。Connectは成功の保証や自動再接続設定の代わりではありません。
    # WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**パラメーターと実行の説明:**

- 自動一時停止が有効ならこの制御スクリプトは終了します。オフラインで実行するには事前に無効化します。WAIT(1000)後にオフラインと切断日時の不変を再確認します。Connectは成功の保証や自動再接続設定の代わりではありません。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

### 確認の間に起きた切断を検出する

```vb
# 確認の間に起きた切断を検出する
#
# 最後にゲーム接続が切れた日時を返します。切断の診断や終了済み接続の時間の見積もりに使い、ログイン試行回数は返しません。
#
# Decimal：1899-12-30からの日数と時刻の小数部。切断後はクライアントが切断を検出した日時、最初の切断前はセッション所有者を作成した日時です。オフラインのフラグやミリ秒ではありません。

SUB Main()
    # previousLossとの比較で再接続後でも切断を検出できます。30秒の監視は実行可能な状態で進み、WAIT(250)でスレッドを解放します。複数の切断を1件の通知にまとめる場合があります。
    # WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**パラメーターと実行の説明:**

- previousLossとの比較で再接続後でも切断を検出できます。30秒の監視は実行可能な状態で進み、WAIT(250)でスレッドを解放します。複数の切断を1件の通知にまとめる場合があります。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
