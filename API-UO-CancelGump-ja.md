# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバー gump を閉じます。

## 正確な構文

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## パラメーター

- `gumpId` — オプションの Integer/数値。リゾルバーは、まず一致する server/local serial を検索し、次にサーバー gump のインデックスを検索します。引数なしでは、-1 が渡され、最後の gump が選択されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- gumpId という名前の引数は、ID のみを検索することを保証しません。サーバー gump の CloseGumpUnsafe はボタン 0 を送信し、ローカル ウィンドウを削除します。 gump が見つからない場合、アクションはありません。これは CancelMenu ではなく、保留中の WaitGump をクリアするものでもありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

互換性のある CloseSimpleGump リゾルバーを介して、選択したサーバー gump を閉じます。この段階で、`CloseSimpleGump` が呼び出されます。 gumpId という名前の引数は、ID のみを検索することを保証しません。サーバー gump の CloseGumpUnsafe はボタン 0 を送信し、ローカル ウィンドウを削除します。 gump が見つからない場合、アクションはありません。これは CancelMenu ではなく、保留中の WaitGump をクリアするものでもありません。

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

`CloseSimpleGump` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

`ResolveGumpUnsafe` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

`CloseGumpUnsafe` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CloseGumpUnsafe`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 最後を閉じる gump

```vb
# 最後を閉じる gump
#
# 互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバー gump を閉じます。
#
# Unit - 戻り値はありません。

SUB Main()
    # 引数のないフォームでは、最後に使用可能なサーバー gump が選択されます。

    # 引数のないフォームでは、最後に使用可能なサーバー gump が選択されます。
    UO.CancelGump()
END SUB
```

**パラメーターと実行の説明:**

- 引数のないフォームでは、最後に使用可能なサーバー gump が選択されます。

### 既知の ID によって gump を閉じる

```vb
# 既知の ID によって gump を閉じる
#
# 互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバー gump を閉じます。
#
# Unit - 戻り値はありません。

SUB Main()
    # 最初の gump の実際の ID が使用されます。リストは通話の間に変更される場合があります。

    # 最初の gump の実際の ID が使用されます。リストは通話の間に変更される場合があります。
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の gump の実際の ID が使用されます。リストは通話の間に変更される場合があります。

### 明示的な最後のインデックス

```vb
# 明示的な最後のインデックス
#
# 互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバー gump を閉じます。
#
# Unit - 戻り値はありません。

SUB Main()
    # 値 -1 は、リゾルバー内の最後の gump を明示的に選択します。

    # 値 -1 は、リゾルバー内の最後の gump を明示的に選択します。
    UO.CancelGump(-1)
END SUB
```

**パラメーターと実行の説明:**

- 値 -1 は、リゾルバー内の最後の gump を明示的に選択します。

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
