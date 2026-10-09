# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ユーザー Windows registry EasyUO からの行を読み取ります。

## 正確な構文

```text
UO.GetEasyUO(number:Any) -> String
```

## パラメーター

- `number` — Integer/NumberConversions.ToIntで変換された値。 10 進数名 registry value を形成します。

## 戻り値

String - 値 HKCU\Software\EasyUO\<number>;存在しない場合は、名前 *<number> がチェックされます。キー/値がない場合、または Windows の外側にある場合は、空の文字列が返されます。

## 動作

- 読んでもキーが作成されたり、ゲーム世界にアクセスされたりすることはありません。従来の registry インターフェイスは、GetGlobal とは異なります。システム アクセス エラー registry が広がる可能性があります。 bridge には個別の catch はありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetEasyUO

ユーザー Windows registry EasyUO からの行を読み取ります。この段階で、`GetEasyUO` が呼び出されます。読んでもキーが作成されたり、ゲーム世界にアクセスされたりすることはありません。従来の registry インターフェイスは、GetGlobal とは異なります。システム アクセス エラー registry が広がる可能性があります。 bridge には個別の catch はありません。

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetEasyUO`.

#### 2. GetEasyUO

`GetEasyUO` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetEasyUO`.

外部コマンドの結果: String - 値 HKCU\Software\EasyUO\<number>;存在しない場合は、名前 *<number> がチェックされます。キー/値がない場合、または Windows の外側にある場合は、空の文字列が返されます。


## 使用例

### エントリーを読む 1

```vb
# エントリーを読む 1
#
# ユーザー Windows registry EasyUO からの行を読み取ります。
#
# String - 値 HKCU\Software\EasyUO\<number>;存在しない場合は、名前 *<number> がチェックされます。キー/値がない場合、または Windows
# の外側にある場合は、空の文字列が返されます。

SUB Main()
    # 名前 1 が最初に読み取られ、次に *1 が読み取られます。

    # 名前 1 が最初に読み取られ、次に *1 が読み取られます。
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**パラメーターと実行の説明:**

- 名前 1 が最初に読み取られ、次に *1 が読み取られます。

### 空の結果を確認する

```vb
# 空の結果を確認する
#
# ユーザー Windows registry EasyUO からの行を読み取ります。
#
# String - 値 HKCU\Software\EasyUO\<number>;存在しない場合は、名前 *<number> がチェックされます。キー/値がない場合、または Windows
# の外側にある場合は、空の文字列が返されます。

SUB Main()
    # 空の文字列には値がないことも、空のテキストを格納することもできます。

    # 空の文字列には値がないことも、空のテキストを格納することもできます。
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の文字列には値がないことも、空のテキストを格納することもできます。

### 保存された番号

```vb
# 保存された番号
#
# ユーザー Windows registry EasyUO からの行を読み取ります。
#
# String - 値 HKCU\Software\EasyUO\<number>;存在しない場合は、名前 *<number> がチェックされます。キー/値がない場合、または Windows
# の外側にある場合は、空の文字列が返されます。

SUB Main()
    # この番号は、オブジェクトの serial ではなく、registry value を識別します。

    # この番号は、オブジェクトの serial ではなく、registry value を識別します。
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**パラメーターと実行の説明:**

- この番号は、オブジェクトの serial ではなく、registry value を識別します。

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
