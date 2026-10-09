# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保持されるクライアント ログ履歴の制限を変更します。

## 正確な構文

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## パラメーター

- `newLength` — Integer に変換するレコードの数。 Runtime は下から 1 までに制限します。 JournalManager は Constants.MAX_JOURNAL_HISTORY_COUNT を超えて制限されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- state.JournalLength を保存してから、SetJournalLength を呼び出します。 JournalManager は、新しい制限まで最も古いエントリを削除することで、既存の履歴を減らします。フィルタリングされたエントリとログ表示は別のメカニズムです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

保持されるクライアント ログ履歴の制限を変更します。この段階で、`SetJournalLength` が呼び出されます。 `JournalLength` のステータスが読み取られるか変更されます。 state.JournalLength を保存してから、SetJournalLength を呼び出します。 JournalManager は、新しい制限まで最も古いエントリを削除することで、既存の履歴を減らします。フィルタリングされたエントリとログ表示は別のメカニズムです。

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

`SetJournalLength` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`SetJournalLength` が呼び出されます。

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetJournalLength`.

#### 3. SetYokoHistoryLimit

`SetYokoHistoryLimit` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 機能 `SetYokoHistoryLimit`.

#### 4. SetJournalLength

`SetJournalLength` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `SetJournalLength`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 100 レコードの履歴

```vb
# 100 レコードの履歴
#
# 保持されるクライアント ログ履歴の制限を変更します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 新しい制限により、保存されるレコードの数が制限されます。

    # 新しい制限により、保存されるレコードの数が制限されます。
    UO.ChangeJournalLength(100)
END SUB
```

**パラメーターと実行の説明:**

- 新しい制限により、保存されるレコードの数が制限されます。

### 最小限の歴史

```vb
# 最小限の歴史
#
# 保持されるクライアント ログ履歴の制限を変更します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 制限が減少すると、古いエントリは削除されます。

    # 制限が減少すると、古いエントリは削除されます。
    UO.ChangeJournalLength(1)
END SUB
```

**パラメーターと実行の説明:**

- 制限が減少すると、古いエントリは削除されます。

### ゼロ入力

```vb
# ゼロ入力
#
# 保持されるクライアント ログ履歴の制限を変更します。
#
# Unit - 戻り値はありません。

SUB Main()
    # ゼロはログをクリアするのではなく、1 に正規化されます。

    # ゼロはログをクリアするのではなく、1 に正規化されます。
    UO.ChangeJournalLength(0)
END SUB
```

**パラメーターと実行の説明:**

- ゼロはログをクリアするのではなく、1 に正規化されます。

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
