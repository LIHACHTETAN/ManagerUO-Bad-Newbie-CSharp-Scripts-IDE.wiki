# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存された legacy コマンド UO を繰り返します。

## 正確な構文

```text
UO.UseRec() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと typed 引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。
- replayingLegacyAction フラグはリプレイ自体の書き込みを保護し、エラーが発生した場合でも finally によってクリアされます。繰り返してもエントリは削除されません。UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。
- 記録は Integer、Decimal、String、再帰的な Array、Unit の引数型を保ちます。他の Object は ToString の文字列として記録し、再実行時に元のオブジェクトや handle は復元しません。
- RecordedAction は共有プロファイル状態ですが、recordNextLegacyAction/replayingLegacyAction はこの InjectionApiUO インスタンスの private フィールドです。このインスタンスだけが自身の次の legacy 呼び出しを記録します。他のスクリプトは共有記録を消去・再実行できますが、この待機フラグを消費しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

保存された legacy コマンド UO を繰り返します。

TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと typed 引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと typed 引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

記録は Integer、Decimal、String、再帰的な Array、Unit の引数型を保ちます。他の Object は ToString の文字列として記録し、再実行時に元のオブジェクトや handle は復元しません。

記録は Integer、Decimal、String、再帰的な Array、Unit の引数型を保ちます。他の Object は ToString の文字列として記録し、再実行時に元のオブジェクトや handle は復元しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SerializeRecordedValue`.

replayingLegacyAction フラグはリプレイ自体の書き込みを保護し、エラーが発生した場合でも finally によってクリアされます。繰り返してもエントリは削除されません。UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存された legacy コマンド UO を繰り返します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 保存された legacy コマンド UO を繰り返します。

    # 保存された legacy コマンド UO を繰り返します。
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**パラメーターと実行の説明:**

- 保存された legacy コマンド UO を繰り返します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存された legacy コマンド UO を繰り返します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと typed 引数をチェックします。いいえ/不正解
    # エントリ - ローカル メッセージ、アクションなし。有効なエントリが呼び出す
    # 保存された名前と引数を持つ ExecuteLegacyManualAlias。

    # TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと typed 引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**パラメーターと実行の説明:**

- TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと typed 引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存された legacy コマンド UO を繰り返します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # replayingLegacyAction フラグはリプレイ自体の書き込みを保護し、たとえ場合でも finally によってクリアされます。
    # エラーの場合。繰り返してもエントリは削除されません。UseRec を再度呼び出すことができます。名前/serial
    # 保存されたタイプと現在のワールドに従って解決されます。

    # replayingLegacyAction フラグはリプレイ自体の書き込みを保護し、エラーが発生した場合でも finally によってクリアされます。繰り返してもエントリは削除されません。UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**パラメーターと実行の説明:**

- replayingLegacyAction フラグはリプレイ自体の書き込みを保護し、エラーが発生した場合でも finally によってクリアされます。繰り返してもエントリは削除されません。UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
