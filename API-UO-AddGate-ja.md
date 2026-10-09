# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

渡された値を BASIC runtime 状態の legacy リスト `AddGate` に追加します。現在の実装では、呼び出しはゲートを開いたり、テレポートをトリガーしたりしません。

## 正確な構文

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## パラメーター

- `bookSerial` — 互換性のあるスクリプトが legacy リスト エントリとして保存する識別子の値。現在の runtime では、値は文字列にシリアル化されます。このコマンドは、ワールド内のオブジェクトの存在をチェックしません。

## 戻り値

`Unit`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。

## 動作

- 値は、現在の状態 runtime のリスト `AddGate` に追加されます。 ClassicUO では、この compatibility ～ list はゲーム アクションをトリガーせず、読み取るための文書化されたパブリック getter を持ちません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

渡された値を BASIC runtime 状態の legacy リスト `AddGate` に追加します。現在の実装では、呼び出しはゲートを開いたり、テレポートをトリガーしたりしません。値は、現在の状態 runtime のリスト `AddGate` に追加されます。 ClassicUO では、この compatibility ～ list はゲーム アクションをトリガーせず、読み取るための文書化されたパブリック getter を持ちません。

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンド結果: `Unit`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。


## 使用例

### ゲートを開かずにIDをlegacyデータとして保存します。

```vb
# ゲートを開かずにIDをlegacyデータとして保存します。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddGate` に追加します。現在の実装では、呼び出しはゲートを開いたり、テレポートをトリガーしたりしません。
#
# `Unit`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。

SUB Main()
    # ゲートを開かずにIDをlegacyデータとして保存します。

    # ゲートを開かずにIDをlegacyデータとして保存します。
    UO.AddGate('0x40012345')
END SUB
```

**パラメーターと実行の説明:**

- ゲートを開かずにIDをlegacyデータとして保存します。

### 互換性のあるスクリプトに渡された文字列の値を使用します。

```vb
# 互換性のあるスクリプトに渡された文字列の値を使用します。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddGate` に追加します。現在の実装では、呼び出しはゲートを開いたり、テレポートをトリガーしたりしません。
#
# `Unit`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。

SUB Main()
    # 互換性のあるスクリプトに渡された文字列の値を使用します。

    # 互換性のあるスクリプトに渡された文字列の値を使用します。
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**パラメーターと実行の説明:**

- 互換性のあるスクリプトに渡された文字列の値を使用します。

### 値を runtime リスト AddGate に書き込みます。

```vb
# 値を runtime リスト AddGate に書き込みます。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddGate` に追加します。現在の実装では、呼び出しはゲートを開いたり、テレポートをトリガーしたりしません。
#
# `Unit`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。

SUB RememberGateBook(bookSerial AS String)
    # 値を runtime リスト AddGate に書き込みます。
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # 値を runtime リスト AddGate に書き込みます。
    # この呼び出しでは、compatibility データが保存されます。彼は世界中でその本を使いません。

    # この呼び出しでは、compatibility データが保存されます。彼は世界中でその本を使いません。
    RememberGateBook('0x40012345')
END SUB
```

**パラメーターと実行の説明:**

- 値を runtime リスト AddGate に書き込みます。
- この呼び出しでは、compatibility データが保存されます。彼は世界中でその本を使いません。

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
