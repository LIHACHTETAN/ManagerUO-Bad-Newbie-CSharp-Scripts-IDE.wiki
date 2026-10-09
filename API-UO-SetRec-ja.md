# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

次の legacy コマンド UO の記録を準備します。

## 正確な構文

```text
UO.SetRec() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は state.RecordedAction をクリアし、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く同じ legacy ～ dispatcher への次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。
- これは、すべてのマウス操作、UO getters、またはサーバー イベントを記録するわけではありません。サポートされている legacy ～ dispatcher のコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。
- 記録は Integer、Decimal、String、再帰的な Array、Unit の引数型を保ちます。他の Object は ToString の文字列として記録し、再実行時に元のオブジェクトや handle は復元しません。
- RecordedAction は共有プロファイル状態ですが、recordNextLegacyAction/replayingLegacyAction はこの InjectionApiUO インスタンスの private フィールドです。このインスタンスだけが自身の次の legacy 呼び出しを記録します。他のスクリプトは共有記録を消去・再実行できますが、この待機フラグを消費しません。
- 登録されているのは引数なしの SetRec() だけです。直ちに RecordedAction を消去するため、このインスタンスが次の legacy 操作を記録するまで remain() は 0 です。記録待機だけでは保存済み操作は作られません。remain() は読むだけで待機フラグを消費しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

次の legacy コマンド UO の記録を準備します。

ExecuteLegacyManualAlias は state.RecordedAction をクリアし、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く同じ legacy ～ dispatcher への次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias は state.RecordedAction をクリアし、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く同じ legacy ～ dispatcher への次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

記録は Integer、Decimal、String、再帰的な Array、Unit の引数型を保ちます。他の Object は ToString の文字列として記録し、再実行時に元のオブジェクトや handle は復元しません。

記録は Integer、Decimal、String、再帰的な Array、Unit の引数型を保ちます。他の Object は ToString の文字列として記録し、再実行時に元のオブジェクトや handle は復元しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SerializeRecordedValue`.

#### 4. RecordedActionRemain

登録されているのは引数なしの SetRec() だけです。直ちに RecordedAction を消去するため、このインスタンスが次の legacy 操作を記録するまで remain() は 0 です。記録待機だけでは保存済み操作は作られません。remain() は読むだけで待機フラグを消費しません。

登録されているのは引数なしの SetRec() だけです。直ちに RecordedAction を消去するため、このインスタンスが次の legacy 操作を記録するまで remain() は 0 です。記録待機だけでは保存済み操作は作られません。remain() は読むだけで待機フラグを消費しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RecordedActionRemain`.

これは、すべてのマウス操作、UO getters、またはサーバー イベントを記録するわけではありません。サポートされている legacy ～ dispatcher のコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 次の legacy コマンド UO の記録を準備します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 次の legacy コマンド UO の記録を準備します。

    # 次の legacy コマンド UO の記録を準備します。
    UO.SetRec()
    UO.Light(15)
End Sub
```

**パラメーターと実行の説明:**

- 次の legacy コマンド UO の記録を準備します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 次の legacy コマンド UO の記録を準備します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は state.RecordedAction をクリアし、recordNextLegacyAction=true を設定します。
    # 同じ legacy ～ dispatcher への次の呼び出し (SetRec/UseRec を除く) は、名前と引数を次のようにシリアル化します。
    # コマンドを実行し、フラグをクリアします。

    # ExecuteLegacyManualAlias は state.RecordedAction をクリアし、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く同じ legacy ～ dispatcher への次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は state.RecordedAction をクリアし、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く同じ legacy ～ dispatcher への次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 次の legacy コマンド UO の記録を準備します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これは、すべてのマウス操作、UO getters、またはサーバー イベントを記録するわけではありません。リピートのみ
    # legacy ～ dispatcher でサポートされる 1 つのコマンド。古い保存はすぐに消去されます。

    # これは、すべてのマウス操作、UO getters、またはサーバー イベントを記録するわけではありません。サポートされている legacy ～ dispatcher のコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**パラメーターと実行の説明:**

- これは、すべてのマウス操作、UO getters、またはサーバー イベントを記録するわけではありません。サポートされている legacy ～ dispatcher のコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
