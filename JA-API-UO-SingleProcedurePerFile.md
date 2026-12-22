<a name="uo-singleprocedureperfile"></a>
# UO.SingleProcedurePerFile

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-singleprocedureperfile)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
## C# シグネチャ

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
## 用途

引数なしで読み取り、引数を1つ指定して変更 — 同じファイルのプロシージャの直列実行.

<a name="uo-singleprocedureperfile-parameters"></a>
## パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-singleprocedureperfile-returns"></a>
## 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
## 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

これらの API オプションはスクリプトの実行コンテキストに属します。画面の 3 つのチェックボックスには別の [AutoLoad の起動ルール](JA-AutoLoad-and-Macros#autoload-launch-rules) が適用されます。

<a name="uo-singleprocedureperfile-behavior"></a>
## 実際の動作

同じファイルの管理対象プロシージャは取り消し可能な受付キューを使います。待機はゲームスレッドを止めません。通常の直接 C# メソッド呼び出しの意味は変わりません。

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
## 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
## チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
## 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
