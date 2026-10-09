# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

渡された値を BASIC runtime 状態の legacy リスト `AddRecall` に追加します。現在の実装では、呼び出しでは本は使用されず、テレポートもトリガーされません。

## 正確な構文

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## パラメーター

- `bookSerial` — 互換性のあるスクリプトが legacy リスト エントリとして保存する識別子の値。 Runtime は、渡された値を文字列にシリアル化します。

## 戻り値

`Unit`。この呼び出しは結果を返さず、本の存在を確認しません。

## 動作

- 値は、現在の状態 runtime のリスト `AddRecall` に追加されます。 ClassicUO では、この compatibility ～ list 自体はゲーム コマンドを送信せず、読み取るための文書化されたパブリック getter を持ちません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

渡された値を BASIC runtime 状態の legacy リスト `AddRecall` に追加します。現在の実装では、呼び出しでは本は使用されず、テレポートもトリガーされません。値は、現在の状態 runtime のリスト `AddRecall` に追加されます。 ClassicUO では、この compatibility ～ list 自体はゲーム コマンドを送信せず、読み取るための文書化されたパブリック getter を持ちません。

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンド結果: `Unit`。この呼び出しは結果を返さず、本の存在を確認しません。


## 使用例

### 値を compatibility データとして保存し、Recall を実行しないでください。

```vb
# 値を compatibility データとして保存し、Recall を実行しないでください。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddRecall` に追加します。現在の実装では、呼び出しでは本は使用されず、テレポートもトリガーされません。
#
# `Unit`。この呼び出しは結果を返さず、本の存在を確認しません。

SUB Main()
    # 値を compatibility データとして保存し、Recall を実行しないでください。

    # 値を compatibility データとして保存し、Recall を実行しないでください。
    UO.AddRecall('0x40012345')
END SUB
```

**パラメーターと実行の説明:**

- 値を compatibility データとして保存し、Recall を実行しないでください。

### 文字列変数を介して識別子を渡します。

```vb
# 文字列変数を介して識別子を渡します。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddRecall` に追加します。現在の実装では、呼び出しでは本は使用されず、テレポートもトリガーされません。
#
# `Unit`。この呼び出しは結果を返さず、本の存在を確認しません。

SUB Main()
    # 文字列変数を介して識別子を渡します。

    # 文字列変数を介して識別子を渡します。
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**パラメーターと実行の説明:**

- 文字列変数を介して識別子を渡します。

### 呼び出しごとに、現在の runtime の AddRecall に個別のエントリが追加されます。

```vb
# 呼び出しごとに、現在の runtime の AddRecall に個別のエントリが追加されます。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddRecall` に追加します。現在の実装では、呼び出しでは本は使用されず、テレポートもトリガーされません。
#
# `Unit`。この呼び出しは結果を返さず、本の存在を確認しません。

SUB Main()
    # 呼び出しごとに、現在の runtime の AddRecall に個別のエントリが追加されます。

    # 呼び出しごとに、現在の runtime の AddRecall に個別のエントリが追加されます。
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**パラメーターと実行の説明:**

- 呼び出しごとに、現在の runtime の AddRecall に個別のエントリが追加されます。

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
