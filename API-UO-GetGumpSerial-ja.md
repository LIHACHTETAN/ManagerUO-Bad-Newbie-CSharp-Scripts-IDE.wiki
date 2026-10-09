# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーガンプインデックスによってウィンドウインスタンス/所有者のserialを読み取ります。

## 正確な構文

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。

## 戻り値

Integer - ウィンドウ インスタンス/所有者の 32 ビット serial。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type またはインデックスではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- 一致するペア serial/GumpID の場合、フィールド info[0] および info[1] の 1 つの GetGumpInfo を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

サーバーガンプインデックスによってウィンドウインスタンス/所有者のserialを読み取ります。この段階で、`GetGumpSerial` が呼び出されます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。一致する serial/GumpID ペアの場合、1 つの GetGumpInfo: フィールド info[0] および info[1] を使用します。

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

`GetGumpSerial` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpSerial`.

外部コマンドの結果: Integer - ウィンドウ インスタンス/所有者の 32 ビット serial。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type またはインデックスではありません。


## 使用例

### ID から hex を表示

```vb
# ID から hex を表示
#
# サーバーガンプインデックスによってウィンドウインスタンス/所有者のserialを読み取ります。
#
# Integer - ウィンドウ インスタンス/所有者の 32 ビット serial。 0 は無効なインデックスです (ウィンドウ自体に serial=0
# が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type
# またはインデックスではありません。

SUB Main()
    # 0 はサーバー リストの最初のインデックスです。 Hex は、負の Integer のビット表現を格納します。

    # 0 はサーバー リストの最初のインデックスです。 Hex は、負の Integer のビット表現を格納します。
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**パラメーターと実行の説明:**

- 0 はサーバー リストの最初のインデックスです。 Hex は、負の Integer のビット表現を格納します。

### スナップショットからフィールドを読み取る

```vb
# スナップショットからフィールドを読み取る
#
# サーバーガンプインデックスによってウィンドウインスタンス/所有者のserialを読み取ります。
#
# Integer - ウィンドウ インスタンス/所有者の 32 ビット serial。 0 は無効なインデックスです (ウィンドウ自体に serial=0
# が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type
# またはインデックスではありません。

SUB Main()
    # [0] フィールドには、ウィンドウ インスタンス/所有者の serial が含まれます。スナップショットには、ID 要素とウィンドウ要素の両方が同時に含まれます。

    # [0] フィールドには、ウィンドウ インスタンス/所有者の serial が含まれます。スナップショットには、ID 要素とウィンドウ要素の両方が同時に含まれます。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- [0] フィールドには、ウィンドウ インスタンス/所有者の serial が含まれます。スナップショットには、ID 要素とウィンドウ要素の両方が同時に含まれます。

### リストの境界をチェックする

```vb
# リストの境界をチェックする
#
# サーバーガンプインデックスによってウィンドウインスタンス/所有者のserialを読み取ります。
#
# Integer - ウィンドウ インスタンス/所有者の 32 ビット serial。 0 は無効なインデックスです (ウィンドウ自体に serial=0
# が存在する可能性もあります)。最上位ビットが設定されている場合、Integer は負になります。表示には Hex(value) を使用します。これは項目の type
# またはインデックスではありません。

SUB Main()
    # 変更されていないリストの場合 count 最後のインデックスの後なので、 missing=0。最後の有効なインデックスは次のとおりです。 count-1.

    # 変更されていないリストの場合 count 最後のインデックスの後なので、 missing=0。最後の有効なインデックスは次のとおりです。 count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**パラメーターと実行の説明:**

- 変更されていないリストの場合 count 最後のインデックスの後なので、 missing=0。最後の有効なインデックスは次のとおりです。 count-1.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
