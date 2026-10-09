# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すべてのテキスト フィルター JournalManager を削除します。

## 正確な構文

```text
UO.ClearJournalIgnore() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- フィルターを削除しても、履歴は削除されず、AddChatUserIgnore 名フィルターはキャンセルされません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

すべての JournalManager テキスト フィルターを削除します。この段階で、`ClearJournalIgnore` が呼び出されます。フィルターを削除しても、履歴は削除されず、AddChatUserIgnore 名フィルターはキャンセルされません。

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

`ClearJournalIgnore` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

`ClearYokoIgnoredText` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 機能 `ClearYokoIgnoredText`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# すべてのテキスト フィルター JournalManager を削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # すべてのテキスト フィルター JournalManager を削除します。

    # すべてのテキスト フィルター JournalManager を削除します。
    UO.ClearJournalIgnore()
END SUB
```

**パラメーターと実行の説明:**

- すべてのテキスト フィルター JournalManager を削除します。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# すべてのテキスト フィルター JournalManager を削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # テキスト You see を再度表示できるようにします。

    # テキスト You see を再度表示できるようにします。
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**パラメーターと実行の説明:**

- テキスト You see を再度表示できるようにします。

### 再洗浄

```vb
# 再洗浄
#
# すべてのテキスト フィルター JournalManager を削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
