# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後にゲーム世界へ正常に入った日時を返します。待機やスクリプトの一時停止後、同じ接続で処理を続けてよいか判断するために使います。

## 正確な構文

```text
UO.ConnectedTime() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Decimal：1899-12-30からの日数。小数部は時刻です（OLE Automation date）。0は、このセッション所有プロセスがまだ世界に入っていないことを表します。切断後も最後のログイン日時は残ります。Booleanでも経過秒数でもありません。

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

Decimal：1899-12-30からの日数。小数部は時刻です（OLE Automation date）。0は、このセッション所有プロセスがまだ世界に入っていないことを表します。切断後も最後のログイン日時は残ります。Booleanでも経過秒数でもありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `UpdateConnectionState`.

コンピューターのローカル時計を使います。差に86400を掛けると暦上の秒数になりますが、時計やタイムゾーンの変更の影響を受けます。制限時間には単調増加のTimer()を使います。別々の呼び出しは原子的なスナップショットではなく、日時は一意な接続IDでもありません。


## 使用例

### 最初のログインを要求する

```vb
# 最初のログインを要求する
#
# 最後にゲーム世界へ正常に入った日時を返します。待機やスクリプトの一時停止後、同じ接続で処理を続けてよいか判断するために使います。
#
# Decimal：1899-12-30からの日数。小数部は時刻です（OLE Automation
# date）。0は、このセッション所有プロセスがまだ世界に入っていないことを表します。切断後も最後のログイン日時は残ります。Booleanでも経過秒数でもありません。

SUB Main()
    # 0でこのプロセスにまだ入場履歴がないことを調べます。Connectは保存されたプロファイルでログインを要求するだけです。この例は終了済みの接続の再接続は行いません。
    # WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**パラメーターと実行の説明:**

- 0でこのプロセスにまだ入場履歴がないことを調べます。Connectは保存されたプロファイルでログインを要求するだけです。この例は終了済みの接続の再接続は行いません。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

### 再ログイン後に保留中のターゲットを解除する

```vb
# 再ログイン後に保留中のターゲットを解除する
#
# 最後にゲーム世界へ正常に入った日時を返します。待機やスクリプトの一時停止後、同じ接続で処理を続けてよいか判断するために使います。
#
# Decimal：1899-12-30からの日数。小数部は時刻です（OLE Automation
# date）。0は、このセッション所有プロセスがまだ世界に入っていないことを表します。切断後も最後のログイン日時は残ります。Booleanでも経過秒数でもありません。

SUB Main()
    # 30.0はTimerによる監視時間の秒数、250はWAITのミリ秒です。入場日時が変わったらCancelWaitTargetで古い保留ターゲットを解除します。新たな入場がなければ解除せず終了します。
    # WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**パラメーターと実行の説明:**

- 30.0はTimerによる監視時間の秒数、250はWAITのミリ秒です。入場日時が変わったらCancelWaitTargetで古い保留ターゲットを解除します。新たな入場がなければ解除せず終了します。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

### 続行前に接続を確認する

```vb
# 続行前に接続を確認する
#
# 最後にゲーム世界へ正常に入った日時を返します。待機やスクリプトの一時停止後、同じ接続で処理を続けてよいか判断するために使います。
#
# Decimal：1899-12-30からの日数。小数部は時刻です（OLE Automation
# date）。0は、このセッション所有プロセスがまだ世界に入っていないことを表します。切断後も最後のログイン日時は残ります。Booleanでも経過秒数でもありません。

SUB Main()
    # SameConnection(login)はBooleanを返します。日時を保存して500ミリ秒待ち、オフラインまたは別の入場なら続行しません。再確認であり、今後のサーバー可用性を保証しません。
    # WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**パラメーターと実行の説明:**

- SameConnection(login)はBooleanを返します。日時を保存して500ミリ秒待ち、オフラインまたは別の入場なら続行しません。再確認であり、今後のサーバー可用性を保証しません。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
