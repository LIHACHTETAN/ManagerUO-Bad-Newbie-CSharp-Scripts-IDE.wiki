# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルオーディオファイルを再生します。

## 正確な構文

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## パラメーター

- `file` — 音声ファイルへのパス。絶対パスは保持され、相対パスは CUOEnviroment.ExecutablePath から解決されます。拡張子自体はチェックされません。ファイルは SoundEffect.FromStream となります。
- `FileName` — 音声ファイルへのパス。絶対パスは保持され、相対パスは CUOEnviroment.ExecutablePath から解決されます。拡張子自体はチェックされません。ファイルは SoundEffect.FromStream となります。

## 戻り値

Integer Boolean: 1 - sound.Play() は受け入れられました、0 - ファイルがありません、再生失敗またはエラーが捕捉されました。これで再生は終了ではありません。

## 動作

- Bridge は、読み取り用にファイルを開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限付きリスト _sounds に保存し、制限に達すると古いサウンドを削除/Dispose します。
- ファイルまたはエラーが存在しない場合は、メッセージが表示され、結果は 0 になります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. PlayWav

ローカルオーディオファイルを再生します。

Bridge は、読み取り用にファイルを開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限付きリスト _sounds に保存し、制限に達すると古いサウンドを削除/Dispose します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `PlayWav`.

#### 2. PlayWav

Bridge は、読み取り用にファイルを開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限付きリスト _sounds に保存し、制限に達すると古いサウンドを削除/Dispose します。

Integer Boolean: 1 - sound.Play() は受け入れられました、0 - ファイルがありません、再生失敗またはエラーが捕捉されました。これで再生は終了ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PlayWav`.

ファイルまたはエラーが存在しない場合は、メッセージが表示され、結果は 0 になります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカルオーディオファイルを再生します。
#
# Integer Boolean: 1 - sound.Play() は受け入れられました、0 - ファイルがありません、再生失敗またはキャッチされました
# エラー。これで再生は終了ではありません。

Sub Main()
    # ローカルオーディオファイルを再生します。

    # ローカルオーディオファイルを再生します。
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**パラメーターと実行の説明:**

- ローカルオーディオファイルを再生します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカルオーディオファイルを再生します。
#
# Integer Boolean: 1 - sound.Play() は受け入れられました、0 - ファイルがありません、再生失敗またはキャッチされました
# エラー。これで再生は終了ではありません。

Sub Main()
    # Bridge は読み取り用にファイルを開き、SoundEffect.FromStream をデコードし、受信したサウンドを保存します
    # _sounds リストは制限されており、制限に達すると古いリストは削除/Dispose されます。

    # Bridge は、読み取り用にファイルを開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限付きリスト _sounds に保存し、制限に達すると古いサウンドを削除/Dispose します。
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、読み取り用にファイルを開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限付きリスト _sounds に保存し、制限に達すると古いサウンドを削除/Dispose します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカルオーディオファイルを再生します。
#
# Integer Boolean: 1 - sound.Play() は受け入れられました、0 - ファイルがありません、再生失敗またはキャッチされました
# エラー。これで再生は終了ではありません。

Sub Main()
    # ファイルまたはエラーが存在しない場合は、メッセージが表示され、結果は 0 になります。チームは終わりを待たない
    # 音が出ますが、ファイルはサーバーに転送されません。

    # ファイルまたはエラーが存在しない場合は、メッセージが表示され、結果は 0 になります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**パラメーターと実行の説明:**

- ファイルまたはエラーが存在しない場合は、メッセージが表示され、結果は 0 になります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
