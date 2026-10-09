# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。

## 正確な構文

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## パラメーター

- `state` — Legacy 引数は署名に保存されますが、使用されません。すべての呼び出しがブロックされます。

## 戻り値

正常な結果なし: NativeSubrutineException メッセージ "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## 動作

- ExecuteLegacyManualAlias はすぐに例外をスローします。シャットダウン、再起動、または外部プロセスの起動は実行されません。
- 3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。これらは、正常にシャットダウンするための条件として使用することはできません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。

正常な結果なし: NativeSubrutineException メッセージ "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。これらは、正常にシャットダウンするための条件として使用することはできません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。
#
# 正常な結果はありません: NativeSubrutineException とメッセージ「shutdownwindows is」
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。

    # スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。
    UO.ShutdownWindows(0)
End Sub
```

**パラメーターと実行の説明:**

- スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。
#
# 正常な結果はありません: NativeSubrutineException とメッセージ「shutdownwindows is」
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias はすぐに例外をスローします。シャットダウンなし、再起動なし、起動なし
    # 外部プロセスは実行されていません。

    # ExecuteLegacyManualAlias はすぐに例外をスローします。シャットダウン、再起動、または外部プロセスの起動は実行されません。
    UO.ShutdownWindows(1)
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias はすぐに例外をスローします。シャットダウン、再起動、または外部プロセスの起動は実行されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# スクリプトから Windows をシャットダウンしようとする試みは常に拒否されます。
#
# 正常な結果はありません: NativeSubrutineException とメッセージ「shutdownwindows is」
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # 3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。彼らの
    # 正常にシャットダウンするための条件として使用することはできません。

    # 3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。これらは、正常にシャットダウンするための条件として使用することはできません。
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**パラメーターと実行の説明:**

- 3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。これらは、正常にシャットダウンするための条件として使用することはできません。

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
