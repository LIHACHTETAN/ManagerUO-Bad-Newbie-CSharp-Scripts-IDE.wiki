# UO.GetGumpTextLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベルの空でないテキストを返します。

## 正確な構文

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。

## 戻り値

Array<String> - ラベル、HTML、入力フィールド、ラジオ ボタン ラベルの空でないテキスト。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- テキストのみ。 ButtonID、寸法および構造は含まれません。余計なものは印刷しません。
- GetGumpTextLines はテキスト ウィンドウを開きません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベルの空でないテキストを返します。この段階で、`GetGumpTextLines` が呼び出されます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。テキストのみ。 ButtonID、寸法および構造は含まれません。余計なものは印刷しません。 GetGumpTextLines はテキスト ウィンドウを開きません。

```csharp
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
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

#### 4. GetGumpTextLines

`GetGumpTextLines` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpTextLines`.

外部コマンドの結果: Array<String> - ラベル、HTML、入力フィールド、およびスイッチ ラベルの空でないテキスト。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。


## 使用例

### 最初の行を読む

```vb
# 最初の行を読む
#
# ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベルの空でないテキストを返します。
#
# Array<String> - ラベル、HTML、入力フィールド、ラジオ ボタン ラベルの空でないテキスト。 [] -
# インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

SUB Main()
    # 0 — ウィンドウインデックス。 GetArrayLength は、lines[0] を呼び出す前に文字列の存在を確認します。

    # 0 — ウィンドウインデックス。 GetArrayLength は、lines[0] を呼び出す前に文字列の存在を確認します。
    VAR lines = UO.GetGumpTextLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 — ウィンドウインデックス。 GetArrayLength は、lines[0] を呼び出す前に文字列の存在を確認します。

### 自動ウィンドウなしで全行を通過

```vb
# 自動ウィンドウなしで全行を通過
#
# ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベルの空でないテキストを返します。
#
# Array<String> - ラベル、HTML、入力フィールド、ラジオ ボタン ラベルの空でないテキスト。 [] -
# インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

SUB Main()
    # SetSilentMode(1) は追加のテキスト ウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
    # i — 配列インデックス。対応する説明から目的のボタン/スイッチの ID を取得します。

    # SetSilentMode(1) は追加のテキスト ウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpTextLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- SetSilentMode(1) は追加のテキスト ウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
- i — 配列インデックス。対応する説明から目的のボタン/スイッチの ID を取得します。

### 1 つのスナップショットで同じデータを読み取る

```vb
# 1 つのスナップショットで同じデータを読み取る
#
# ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベルの空でないテキストを返します。
#
# Array<String> - ラベル、HTML、入力フィールド、ラジオ ボタン ラベルの空でないテキスト。 [] -
# インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

SUB Main()
    # GetGumpInfo は、一致した ID と 3 つの配列を返します。 [4] フィールドには完全な説明が含まれています。 [2] - テキスト、[3] - ボタン。

    # GetGumpInfo は、一致した ID と 3 つの配列を返します。 [4] フィールドには完全な説明が含まれています。 [2] - テキスト、[3] - ボタン。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetGumpInfo は、一致した ID と 3 つの配列を返します。 [4] フィールドには完全な説明が含まれています。 [2] - テキスト、[3] - ボタン。

---

[ru](API-UO-GetGumpTextLines) · [en](API-UO-GetGumpTextLines-en) · [uk](API-UO-GetGumpTextLines-uk) · [de](API-UO-GetGumpTextLines-de) · [fr](API-UO-GetGumpTextLines-fr) · [it](API-UO-GetGumpTextLines-it) · [es](API-UO-GetGumpTextLines-es) · [zh-tw](API-UO-GetGumpTextLines-zh-tw) · [ja](API-UO-GetGumpTextLines-ja) · [ko](API-UO-GetGumpTextLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
