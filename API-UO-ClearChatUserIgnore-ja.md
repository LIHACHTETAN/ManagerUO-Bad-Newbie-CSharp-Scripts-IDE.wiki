# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。

## 正確な構文

```text
UO.ClearChatUserIgnore() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- フィルターを削除しても、履歴エントリは削除されず、AddJournalIgnore テキスト フィルターもキャンセルされません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。この段階で、`ClearChatUserIgnore` が呼び出されます。フィルターを削除しても、履歴エントリは削除されず、AddJournalIgnore テキスト フィルターもキャンセルされません。

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

`ClearChatUserIgnore` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

`ClearYokoIgnoredUsers` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 機能 `ClearYokoIgnoredUsers`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。

    # 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。
    UO.ClearChatUserIgnore()
END SUB
```

**パラメーターと実行の説明:**

- 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # Vendor に代わってメッセージを再度表示できるようにします。

    # Vendor に代わってメッセージを再度表示できるようにします。
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**パラメーターと実行の説明:**

- Vendor に代わってメッセージを再度表示できるようにします。

### 再洗浄

```vb
# 再洗浄
#
# 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
