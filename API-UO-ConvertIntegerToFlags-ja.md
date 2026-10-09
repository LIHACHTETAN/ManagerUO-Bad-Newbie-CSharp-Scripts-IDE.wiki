# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

数値マスク tile flags を解析して列挙名の配列 TileFlag を作成します。

## 正確な構文

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## パラメーター

- `Group` — Integer: 1 または 2 のみが変換を有効にします。他の値を指定すると空の配列になります。
- `Value` — Arg が符号付き 32 ビット Integer に変換し、その後 bridge から ulong に至るマスク。高い 64 ビット フラグの場合、この形式では完全なマスクが保存されません。

## 戻り値

ゼロ以外の名前 TileFlag を持つ Array 文字列。そのビットはマスク内に完全に存在します。マスク 0 は空の配列を与えます。

## 動作

- Group 1 と 2 は、異なるディレクトリではなく、同じ Enum.GetValues<TileFlag> を使用します。これはローカル マスク変換です。 tiledata データは要求されません。
- API 登録では Any を使用しますが、ディスパッチャー Arg(1) は int を送信します。 ulong に縮小すると、負の int sign ～ extends。 GetTileFlags は、32 の下位ビットのみを signed Integer として返します。この互換性のあるペアは、tiledata の完全な 64 ビット コントラクトを提供しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

数値マスク tile flags を解析して列挙名の配列 TileFlag を作成します。この段階で、`ConvertTileFlags` が呼び出されます。 Group 1 と 2 は、異なるディレクトリではなく、同じ Enum.GetValues<TileFlag> を使用します。これはローカル マスク変換です。 tiledata データは要求されません。 API登録ではAnyを使用しますが、ディスパッチャーArg(1)はintを送信します。 ulong に縮小すると、負の int sign ～ extends。 GetTileFlags は、32 の下位ビットのみを signed Integer として返します。この互換性のあるペアは、tiledata の完全な 64 ビット コントラクトを提供しません。

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

`ConvertTileFlags` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ConvertTileFlags`.

外部コマンドの結果: ゼロ以外の名前 TileFlag を持つ Array 行。そのビットはマスク内に完全に存在します。マスク 0 は空の配列を与えます。


## 使用例

### ヌルマスク

```vb
# ヌルマスク
#
# 数値マスク tile flags を解析して列挙名の配列 TileFlag を作成します。
#
# ゼロ以外の名前 TileFlag を持つ Array 文字列。そのビットはマスク内に完全に存在します。マスク 0 は空の配列を与えます。

SUB Main()
    # マスク 0 にはゼロ以外の flag が存在しません。

    # マスク 0 にはゼロ以外の flag が存在しません。
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**パラメーターと実行の説明:**

- マスク 0 にはゼロ以外の flag が存在しません。

### 低ビットマスク

```vb
# 低ビットマスク
#
# 数値マスク tile flags を解析して列挙名の配列 TileFlag を作成します。
#
# ゼロ以外の名前 TileFlag を持つ Array 文字列。そのビットはマスク内に完全に存在します。マスク 0 は空の配列を与えます。

SUB Main()
    # 配列には、選択したマスクの実名 TileFlag が含まれます。

    # 配列には、選択したマスクの実名 TileFlag が含まれます。
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- 配列には、選択したマスクの実名 TileFlag が含まれます。

### 間違ったグループ

```vb
# 間違ったグループ
#
# 数値マスク tile flags を解析して列挙名の配列 TileFlag を作成します。
#
# ゼロ以外の名前 TileFlag を持つ Array 文字列。そのビットはマスク内に完全に存在します。マスク 0 は空の配列を与えます。

SUB Main()
    # グループ 0 はこのコマンドでは受け入れられず、空の配列を返します。

    # グループ 0 はこのコマンドでは受け入れられず、空の配列を返します。
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**パラメーターと実行の説明:**

- グループ 0 はこのコマンドでは受け入れられず、空の配列を返します。

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
