# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。

## 正確な構文

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## パラメーター

- `UserName` — ログ送信者の名前。空の値またはスペースが含まれる値は無視されます。エッジスペースが削除されます。

## 戻り値

`Unit`。コマンドは正常な追加を返しません。

## 動作

- 送信者名の比較では大文字と小文字は区別されません。一致する名前からのメッセージは、ローカル ログ フィルターによって隠されます。これはサーバー上のプレーヤーをブロックするものではありません。 `UO.ClearChatUserIgnore()` は、ローカルの名前リスト全体をクリアします。フィルタをクリアしても、すでに表示から除外されているレコードは復元されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。この段階で、`AddChatUserIgnore` が呼び出されます。送信者名の比較では大文字と小文字は区別されません。一致する名前からのメッセージは、ローカル ログ フィルターによって隠されます。これはサーバー上のプレーヤーをブロックするものではありません。 `UO.ClearChatUserIgnore()` は、名前のローカル リスト全体をクリアします。フィルタをクリアしても、すでに表示から除外されているレコードは復元されません。

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

`AddChatUserIgnore` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

`AddYokoIgnoredUser` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 機能 `AddYokoIgnoredUser`.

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

外部コマンド結果: `Unit`。コマンドは正常な追加を返しません。


## 使用例

### 現在のテナントでこの名前の新しいログ エントリを非表示にします。

```vb
# 現在のテナントでこの名前の新しいログ エントリを非表示にします。
#
# 送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。
#
# `Unit`。コマンドは正常な追加を返しません。

SUB Main()
    # 現在のテナントでこの名前の新しいログ エントリを非表示にします。

    # 現在のテナントでこの名前の新しいログ エントリを非表示にします。
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**パラメーターと実行の説明:**

- 現在のテナントでこの名前の新しいログ エントリを非表示にします。

### 文字列変数を介して名前を渡します。

```vb
# 文字列変数を介して名前を渡します。
#
# 送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。
#
# `Unit`。コマンドは正常な追加を返しません。

SUB Main()
    # 文字列変数を介して名前を渡します。

    # 文字列変数を介して名前を渡します。
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**パラメーターと実行の説明:**

- 文字列変数を介して名前を渡します。

### ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。

```vb
# ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。
#
# 送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。
#
# `Unit`。コマンドは正常な追加を返しません。

SUB Main()
    # ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。

    # ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**パラメーターと実行の説明:**

- ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
