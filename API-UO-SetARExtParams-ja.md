# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

同じアカウントで次にログインするサーバー一覧の項目とキャラクターを指定します。

## 正確な構文

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## パラメーター

- `ShardName` — 省略可能なサーバー表示名です。IPやポートではありません。空または省略時は現在の ShardName を使い、前後の空白を除きます。
- `CharName` — 省略可能な既存キャラクター名です。空または省略時は判明していれば self の名前を使います。スロット番号や serial ではなく、非空の名前はプロファイルのスロット指定に優先します。
- `UseAtEveryConnect` — 省略可能なフラグです。既定の FALSE/0 は成功したログイン一回、TRUE/1 または他の非ゼロ整数は同じセッションの後続ログインでも選択を保持します。

## 戻り値

Unit：戻り値なし。次のログイン設定であり、接続成功やキャラクターの存在を証明しません。

## 動作

- マネージャーの一回限りの選択は通信失敗でも保持され、ワールドへ入った時点で消費されます。その次はプロファイルの設定に戻ります。継続選択は変更またはセッション所有者終了まで有効で、保存プロファイルを書き換えません。ログイン途中の新しい指定も次回用に保持されます。
- 単独のグラフィカルクライアントではサーバーを LastServerName として保存し、キャラクターは LastCharacterManager が扱います。成功すると最後に使用したキャラクターも更新されるため、一回限りでも前のキャラクターへ自動で戻りません。継続 override はそのプロセス内で有効です。
- 自動再接続の有効化や切断はしません。SetARStatus、Connect、Disconnect は別の呼び出しです。名前はサーバー一覧に必要で、大文字小文字を区別しません。マネージャーでキャラクター自動入場を無効にすると手動選択が必要です。オフラインでは self が不明な場合があるため名前を指定してください。アカウント、パスワード、IP、ポート、Encryption は変わらず、現在名が不明な空値で過去の選択は消去しません。

### 内部関数：呼び出しから結果まで

同じアカウントで次にログインするサーバー一覧の項目とキャラクターを指定します。

#### 1. ExecuteClientApiCompatibility

省略可能なサーバー表示名です。IPやポートではありません。空または省略時は現在の ShardName を使い、前後の空白を除きます。 省略可能な既存キャラクター名です。空または省略時は判明していれば self の名前を使います。スロット番号や serial ではなく、非空の名前はプロファイルのスロット指定に優先します。 省略可能なフラグです。既定の FALSE/0 は成功したログイン一回、TRUE/1 または他の非ゼロ整数は同じセッションの後続ログインでも選択を保持します。

Unit：戻り値なし。次のログイン設定であり、接続成功やキャラクターの存在を証明しません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

マネージャーの一回限りの選択は通信失敗でも保持され、ワールドへ入った時点で消費されます。その次はプロファイルの設定に戻ります。継続選択は変更またはセッション所有者終了まで有効で、保存プロファイルを書き換えません。ログイン途中の新しい指定も次回用に保持されます。 単独のグラフィカルクライアントではサーバーを LastServerName として保存し、キャラクターは LastCharacterManager が扱います。成功すると最後に使用したキャラクターも更新されるため、一回限りでも前のキャラクターへ自動で戻りません。継続 override はそのプロセス内で有効です。

自動再接続の有効化や切断はしません。SetARStatus、Connect、Disconnect は別の呼び出しです。名前はサーバー一覧に必要で、大文字小文字を区別しません。マネージャーでキャラクター自動入場を無効にすると手動選択が必要です。オフラインでは self が不明な場合があるため名前を指定してください。アカウント、パスワード、IP、ポート、Encryption は変わらず、現在名が不明な空値で過去の選択は消去しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `SetReconnectSelection`.

#### 3. BeginAttempt

マネージャーの一回限りの選択は通信失敗でも保持され、ワールドへ入った時点で消費されます。その次はプロファイルの設定に戻ります。継続選択は変更またはセッション所有者終了まで有効で、保存プロファイルを書き換えません。ログイン途中の新しい指定も次回用に保持されます。

省略可能な既存キャラクター名です。空または省略時は判明していれば self の名前を使います。スロット番号や serial ではなく、非空の名前はプロファイルのスロット指定に優先します。

プロジェクトのソース: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; 関数 `BeginAttempt`.

#### 4. CompleteLogin

マネージャーの一回限りの選択は通信失敗でも保持され、ワールドへ入った時点で消費されます。その次はプロファイルの設定に戻ります。継続選択は変更またはセッション所有者終了まで有効で、保存プロファイルを書き換えません。ログイン途中の新しい指定も次回用に保持されます。

Unit：戻り値なし。次のログイン設定であり、接続成功やキャラクターの存在を証明しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; 関数 `CompleteLogin`.

自動再接続の有効化や切断はしません。SetARStatus、Connect、Disconnect は別の呼び出しです。名前はサーバー一覧に必要で、大文字小文字を区別しません。マネージャーでキャラクター自動入場を無効にすると手動選択が必要です。オフラインでは self が不明な場合があるため名前を指定してください。アカウント、パスワード、IP、ポート、Encryption は変わらず、現在名が不明な空値で過去の選択は消去しません。


## 使用例

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# 同じアカウントで次にログインするサーバー一覧の項目とキャラクターを指定します。
#
# Unit：戻り値なし。次のログイン設定であり、接続成功やキャラクターの存在を証明しません。

SUB Main()
    # 例1はオンライン専用です。空文字列で現在名、TRUE で保持、SetARStatus(TRUE) で自動再接続を有効にします。直ちには再接続しません。

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**パラメーターと実行の説明:**

- 例1はオンライン専用です。空文字列で現在名、TRUE で保持、SetARStatus(TRUE) で自動再接続を有効にします。直ちには再接続しません。

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# 同じアカウントで次にログインするサーバー一覧の項目とキャラクターを指定します。
#
# Unit：戻り値なし。次のログイン設定であり、接続成功やキャラクターの存在を証明しません。

SUB Main()
    # 例2は実際の GetCharsListForShard から Example Character
    # を検索します。添字は0から、LCaseで大小文字を無視します。FALSEは一回の成功を指定し、その後再接続を有効化して Disconnect
    # を呼びます。名前は置換してください。該当名がなければ接続を維持します。自動停止により RETURN が再接続後まで遅れる場合があります。

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**パラメーターと実行の説明:**

- 例2は実際の GetCharsListForShard から Example Character を検索します。添字は0から、LCaseで大小文字を無視します。FALSEは一回の成功を指定し、その後再接続を有効化して Disconnect を呼びます。名前は置換してください。該当名がなければ接続を維持します。自動停止により RETURN が再接続後まで遅れる場合があります。

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# 同じアカウントで次にログインするサーバー一覧の項目とキャラクターを指定します。
#
# Unit：戻り値なし。次のログイン設定であり、接続成功やキャラクターの存在を証明しません。

SUB Main()
    # 例3は実行中のオフラインスクリプト用です。Example Shard と Example Character
    # を置換します。TRUEで保持、SetARStatus(FALSE)で自動再試行を無効化し、Connectが保存済み資格情報で一回のログインを要求します。ワールド準備完了は待ちません。自動停止中なら先に再開が必要です。

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**パラメーターと実行の説明:**

- 例3は実行中のオフラインスクリプト用です。Example Shard と Example Character を置換します。TRUEで保持、SetARStatus(FALSE)で自動再試行を無効化し、Connectが保存済み資格情報で一回のログインを要求します。ワールド準備完了は待ちません。自動停止中なら先に再開が必要です。

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
