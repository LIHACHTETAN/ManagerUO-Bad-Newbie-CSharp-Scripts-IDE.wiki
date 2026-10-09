# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ゲーム ログ エントリ ClassicUO にローカル テキスト フィルターを追加します。

## 正確な構文

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## パラメーター

- `Str` — ログ エントリのテキスト内を検索するための空ではないテキスト フラグメント。

## 戻り値

`Unit`。このコマンドは一致の数を返しません。

## 動作

- テキストの端が切れています。空行は追加されません。レコードをチェックするとき、部分文字列の検索は大文字と小文字を区別せずに実行されます。一致したエントリはクライアント ログ内でローカルに隠されます。サーバーはフィルターを受信しません。 `UO.ClearJournalIgnore()` は、追加されたすべてのテキスト フィルターをクリアします。すでに表示されているエントリは、消去しても復元されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ClassicUO ゲーム ログ エントリ用のローカル テキスト フィルターを追加します。この段階で、`AddJournalIgnore` が呼び出されます。テキストの端が切れています。空行は追加されません。レコードをチェックするとき、部分文字列の検索は大文字と小文字を区別せずに実行されます。一致したエントリはクライアント ログ内でローカルに隠されます。サーバーはフィルターを受信しません。 `UO.ClearJournalIgnore()` は、追加されたすべてのテキスト フィルターをクリアします。すでに表示されているエントリは、消去しても復元されません。

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

`AddJournalIgnore` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

`AddYokoIgnoredText` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 機能 `AddYokoIgnoredText`.

#### 4. ShouldDisplay

`ShouldDisplay` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 機能 `ShouldDisplay`.

外部コマンド結果: `Unit`。このコマンドは一致の数を返しません。


## 使用例

### このフレーズを含む新しい投稿を非表示にします。

```vb
# このフレーズを含む新しい投稿を非表示にします。
#
# ゲーム ログ エントリ ClassicUO にローカル テキスト フィルターを追加します。
#
# `Unit`。このコマンドは一致の数を返しません。

SUB Main()
    # このフレーズを含む新しい投稿を非表示にします。

    # このフレーズを含む新しい投稿を非表示にします。
    UO.AddJournalIgnore('You see')
END SUB
```

**パラメーターと実行の説明:**

- このフレーズを含む新しい投稿を非表示にします。

### フィルターは、大文字と小文字を区別しない部分文字列を検索します。

```vb
# フィルターは、大文字と小文字を区別しない部分文字列を検索します。
#
# ゲーム ログ エントリ ClassicUO にローカル テキスト フィルターを追加します。
#
# `Unit`。このコマンドは一致の数を返しません。

SUB Main()
    # フィルターは、大文字と小文字を区別しない部分文字列を検索します。

    # フィルターは、大文字と小文字を区別しない部分文字列を検索します。
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**パラメーターと実行の説明:**

- フィルターは、大文字と小文字を区別しない部分文字列を検索します。

### 複数の呼び出しでは、独立したテキスト フィルターが追加されます。

```vb
# 複数の呼び出しでは、独立したテキスト フィルターが追加されます。
#
# ゲーム ログ エントリ ClassicUO にローカル テキスト フィルターを追加します。
#
# `Unit`。このコマンドは一致の数を返しません。

SUB Main()
    # 複数の呼び出しでは、独立したテキスト フィルターが追加されます。

    # 複数の呼び出しでは、独立したテキスト フィルターが追加されます。
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**パラメーターと実行の説明:**

- 複数の呼び出しでは、独立したテキスト フィルターが追加されます。

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
