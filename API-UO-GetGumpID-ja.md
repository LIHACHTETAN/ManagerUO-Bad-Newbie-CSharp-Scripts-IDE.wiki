# UO.GetGumpID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーのガンプインデックスからウィンドウタイプ識別子 GumpID を読み取ります。

## 正確な構文

```text
UO.GetGumpID(GumpIndex:Any) -> Integer
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。

## 戻り値

Integer — GumpID ウィンドウ タイプの 32 ビット識別子。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type またはインデックスではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- 一致するペア serial/GumpID の場合、フィールド info[0] および info[1] の 1 つの GetGumpInfo を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

サーバーのガンプインデックスからウィンドウタイプ識別子 GumpID を読み取ります。この段階で、`GetGumpId` が呼び出されます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。一致する serial/GumpID ペアの場合、1 つの GetGumpInfo: フィールド info[0] および info[1] を使用します。

```csharp
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetGumpId

`GetGumpId` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpId`.

外部コマンドの結果: Integer - GumpID ウィンドウ タイプの 32 ビット識別子。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type またはインデックスではありません。


## 使用例

### ID から hex を表示

```vb
# ID から hex を表示
#
# サーバーのガンプインデックスからウィンドウタイプ識別子 GumpID を読み取ります。
#
# Integer — GumpID ウィンドウ タイプの 32 ビット識別子。 0 は無効なインデックスです (ウィンドウ自体に serial=0
# が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type
# またはインデックスではありません。

SUB Main()
    # 0 はサーバー リストの最初のインデックスです。 Hex は、負の Integer のビット表現を格納します。

    # 0 はサーバー リストの最初のインデックスです。 Hex は、負の Integer のビット表現を格納します。
    VAR value = UO.GetGumpID(0)
    UO.Print(Hex(value))
END SUB
```

**パラメーターと実行の説明:**

- 0 はサーバー リストの最初のインデックスです。 Hex は、負の Integer のビット表現を格納します。

### スナップショットからフィールドを読み取る

```vb
# スナップショットからフィールドを読み取る
#
# サーバーのガンプインデックスからウィンドウタイプ識別子 GumpID を読み取ります。
#
# Integer — GumpID ウィンドウ タイプの 32 ビット識別子。 0 は無効なインデックスです (ウィンドウ自体に serial=0
# が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type
# またはインデックスではありません。

SUB Main()
    # [1] フィールドには、ウィンドウ タイプ識別子 GumpID が含まれます。スナップショットには、ID 要素とウィンドウ要素の両方が同時に含まれます。

    # [1] フィールドには、ウィンドウ タイプ識別子 GumpID が含まれます。スナップショットには、ID 要素とウィンドウ要素の両方が同時に含まれます。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[1]
        UO.Print(Hex(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- [1] フィールドには、ウィンドウ タイプ識別子 GumpID が含まれます。スナップショットには、ID 要素とウィンドウ要素の両方が同時に含まれます。

### リストの境界をチェックする

```vb
# リストの境界をチェックする
#
# サーバーのガンプインデックスからウィンドウタイプ識別子 GumpID を読み取ります。
#
# Integer — GumpID ウィンドウ タイプの 32 ビット識別子。 0 は無効なインデックスです (ウィンドウ自体に serial=0
# が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type
# またはインデックスではありません。

SUB Main()
    # 変更されていないリストの場合 count 最後のインデックスの後なので、 missing=0。最後の有効なインデックスは次のとおりです。 count-1.

    # 変更されていないリストの場合 count 最後のインデックスの後なので、 missing=0。最後の有効なインデックスは次のとおりです。 count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpID(count)
    UO.Print(Hex(missing))
END SUB
```

**パラメーターと実行の説明:**

- 変更されていないリストの場合 count 最後のインデックスの後なので、 missing=0。最後の有効なインデックスは次のとおりです。 count-1.

---

[ru](API-UO-GetGumpID) · [en](API-UO-GetGumpID-en) · [uk](API-UO-GetGumpID-uk) · [de](API-UO-GetGumpID-de) · [fr](API-UO-GetGumpID-fr) · [it](API-UO-GetGumpID-it) · [es](API-UO-GetGumpID-es) · [zh-tw](API-UO-GetGumpID-zh-tw) · [ja](API-UO-GetGumpID-ja) · [ko](API-UO-GetGumpID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
