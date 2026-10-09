# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のキャラクターのスナップショット buff icons を返します。

## 正確な構文

```text
UO.GetBuffBarInfo() -> Any
```

## パラメーター

引数はありません。

## 戻り値

形式 type|graphic|remainingMilliseconds|text の Array 行。 remainingMilliseconds=-1、Timer=uint.MaxValue;それ以外の場合は、max(0、Timer-Time.Ticks)。文字/アイコンなし - 空の配列。

## 動作

- データは、サーバーにリクエストせずに、Player.BuffIcons.Values から取得されます。 remainingMilliseconds 値はクライアント タイマーを参照しているため、期限切れである可能性があります。 -1 は、エラーではなく、無期限のタイマーを示します。 Text には | を含めることができます。したがって、ちょうど 4 つの素数単語が含まれることは期待されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在のキャラクターのスナップショット buff icons を返します。この段階で、`GetBuffBarInfo` が呼び出されます。データは、サーバーにリクエストせずに、Player.BuffIcons.Values から取得されます。 remainingMilliseconds 値はクライアント タイマーを参照しているため、古い可能性があります。 -1 はエラーではなく、無期限タイマーを示します。 Text には | を含めることができます。したがって、ちょうど 4 つの素数単語が含まれることは期待されません。

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `StringArray`.

#### 3. StringArray

`StringArray` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `StringArray`.

#### 4. GetBuffBarInfo

`GetBuffBarInfo` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetBuffBarInfo`.

外部コマンドの結果: type|graphic|remainingMilliseconds|text 形式の Array 行。 remainingMilliseconds=-1、Timer=uint.MaxValue;それ以外の場合は、max(0、Timer-Time.Ticks)。文字/アイコンなし - 空の配列。


## 使用例

### スナップショットを表示 buff bar

```vb
# スナップショットを表示 buff bar
#
# 現在のキャラクターのスナップショット buff icons を返します。
#
# 形式 type|graphic|remainingMilliseconds|text の Array 行。
# remainingMilliseconds=-1、Timer=uint.MaxValue;それ以外の場合は、max(0、Timer-Time.Ticks)。文字/アイコンなし -
# 空の配列。

SUB Main()
    # 各行には、type、graphic、タイマーの残りの部分、およびテキストが含まれます。

    # 各行には、type、graphic、タイマーの残りの部分、およびテキストが含まれます。
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- 各行には、type、graphic、タイマーの残りの部分、およびテキストが含まれます。

### 既知の buffs の数

```vb
# 既知の buffs の数
#
# 現在のキャラクターのスナップショット buff icons を返します。
#
# 形式 type|graphic|remainingMilliseconds|text の Array 行。
# remainingMilliseconds=-1、Timer=uint.MaxValue;それ以外の場合は、max(0、Timer-Time.Ticks)。文字/アイコンなし -
# 空の配列。

SUB Main()
    # サイズは現在のクライアント アイコンを反映しています。

    # サイズは現在のクライアント アイコンを反映しています。
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**パラメーターと実行の説明:**

- サイズは現在のクライアント アイコンを反映しています。

### 休憩後のフレッシュショット

```vb
# 休憩後のフレッシュショット
#
# 現在のキャラクターのスナップショット buff icons を返します。
#
# 形式 type|graphic|remainingMilliseconds|text の Array 行。
# remainingMilliseconds=-1、Timer=uint.MaxValue;それ以外の場合は、max(0、Timer-Time.Ticks)。文字/アイコンなし -
# 空の配列。

SUB Main()
    # 新しい呼び出しは現在のセットを再読み込みします。古いアレイはスナップショットのままです。

    # 新しい呼び出しは現在のセットを再読み込みします。古いアレイはスナップショットのままです。
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**パラメーターと実行の説明:**

- 新しい呼び出しは現在のセットを再読み込みします。古いアレイはスナップショットのままです。

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
