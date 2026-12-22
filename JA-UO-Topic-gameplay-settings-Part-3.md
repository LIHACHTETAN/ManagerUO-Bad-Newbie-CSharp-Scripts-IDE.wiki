[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# 実行状態とゲーム設定 — 3

[Home](JA-Home) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [実行状態とゲーム設定](JA-Script-Gameplay-Settings)

[1](JA-UO-Topic-gameplay-settings) · [2](JA-UO-Topic-gameplay-settings-Part-2) · [3](JA-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — 起動ファイルの選択.
- [UO.KeepGumpOpen](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — ゲームウィンドウの表示維持.
- [UO.CommandPrefix](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — チャットコマンドの接頭辞.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C# シグネチャ

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 起動ファイルの選択.

<a name="uo-autoloadfile-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `path` | `string` | 現在のセッションの Autoload フォルダーに存在する、対応形式のファイル名。管理機能の既存セレクターで検証・保存します。選択しても実行や再起動はしません。 |

パラメーターはありません。 → getter.

<a name="uo-autoloadfile-returns"></a>
### 戻り値

`string` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### 有効範囲

現在のキャラクター／セッションで共有するホスト設定です。実行ごとの設定に対する明示的な例外であり、スクリプトとチャットは同じ検証済みホスト設定を変更します。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autoloadfile-behavior"></a>
### 実際の動作

管理機能の Autoload 名前空間に存在する `.csx`、`.cs`、`.csproj`、`.cse`、`.dll`、`.exe` に対応します。選択は起動設定を保存するだけで実行中のスクリプトは再起動しません。ファイルがなければエラーです。

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C# シグネチャ

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### 用途

ゲームウィンドウの表示維持.

<a name="uo-keepgumpopen-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `selector` | `object` | `"last"` は最後のサーバー gump を選び、存在しない場合は最後の論理コンテナを選びます。`"all"` は該当する全ウィンドウ、0 以外の数値は gump ID またはコンテナの serial です。不明なウィンドウはエラーになります。 |
| `enabled` | `bool` | `true` はクライアントの距離による自動終了だけを止め、`false` は再び有効にします。省略時は `true` です。 |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### 戻り値

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### 有効範囲

この方針はゲームセッションと個々のサーバーウィンドウに属し、GUI の Profile には属しません。スクリプト終了や UI の切り離し後も保持され、対応するコマンド、ウィンドウの終了、ワールドの初期化で解除されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-keepgumpopen-behavior"></a>
### 実際の動作

セッションの論理ウィンドウ方針が実際の距離終了チェックを制御します。`all` は以後の該当ウィンドウにも適用され、個別の false は all の例外にできます。

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

サーバーによる終了、オブジェクトの削除、ユーザーによる明示的な終了は有効です。保持したウィンドウでも、サーバーの規則を超えた操作や最新データへのアクセスはできません。

<a name="uo-keepgumpopen-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

---

<a name="uo-commandprefix"></a>
## UO.CommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="uo-commandprefix-signatures"></a>
### C# シグネチャ

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="uo-commandprefix-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — チャットコマンドの接頭辞.

<a name="uo-commandprefix-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `string` | 1～8 文字。空白のみは不可で、CR／LF／TAB は含められません。新しい接頭辞は次のチャット入力から適用されます。 |

パラメーターはありません。 → getter.

<a name="uo-commandprefix-returns"></a>
### 戻り値

`string` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `","`.

<a name="uo-commandprefix-ownership"></a>
### 有効範囲

現在のキャラクター／セッションで共有するホスト設定です。実行ごとの設定に対する明示的な例外であり、スクリプトとチャットは同じ検証済みホスト設定を変更します。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-commandprefix-behavior"></a>
### 実際の動作

接頭辞は既存のチャットコマンド解析を選びます。変更してもサーバーへ発言せず、通常の文章を C# コードに変換しません。

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-commandprefix-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="uo-commandprefix-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="uo-commandprefix-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
