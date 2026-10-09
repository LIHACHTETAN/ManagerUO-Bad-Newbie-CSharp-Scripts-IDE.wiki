# UO.GetTooltipRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

オブジェクトの構造化プロパティを読み取り、各項目の cliloc ID と置換パラメーターを返します。

## 正確な構文

```text
UO.GetTooltipRec(ObjID:Any) -> Array
```

## パラメーター

- `ObjID` — 必須のオブジェクト serial。graphic/type や cliloc ID ではありません。整数、十進数・十六進数文字列、self、backpack、lasttarget、finditem、AddObject 名を指定できます。0 は対象なしです。

## 戻り値

Array<Array>：各行は [clilocID:Integer, parameters:Array<String>] です。rows[i][0] はメッセージ ID、rows[i][1] はパラメーター配列です。GetArrayLength(rows) はプロパティ数です。未受信または ObjID=0 なら空配列を返します。オブジェクトの serial 一覧ではありません。

## 動作

- キャッシュは即座に返します。OPL がなければ要求を送信し、最大 120 ミリ秒待機します。プロシージャのキャンセルで待機を終了します。既知の空 OPL は即座に返します。
- BASIC 配列で TClilocRec を表します。Count は GetArrayLength(rows)、Items は各行です。先頭の通信用タブは除去し、途中の空パラメーターの位置は保持します。#数値は翻訳用の文字列として残します。パラメーターがなければ空配列です。返されたデータを変更してもキャッシュは変わりません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

構造化プロパティ: cliloc ID および各レコードのパラメータ OPL を読み取ります。

登録フォーム:
```text
UO.GetTooltipRec(ObjID:Any) -> Array
```

外部ディレクトリからのデータ TClilocRec は、文字列の配列である BASIC によって表されます。 Count は、GetArrayLength(rows)、Items[i].ClilocID - rows[i][0]、Items[i].Params - に対応します。 rows[i][1]。

テストされたフラグメント C#:
```csharp
case "gettooltiprec":
                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>
                        new InjectionValue(new[]
                        {
                            new InjectionValue(entry.ClilocID),
                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())
                        })).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Array<Array> は、敷地境界線の別のスナップショットです。各行は [clilocID:Integer, parameters:Array<String>] と等しくなります。 rows[i][0] はローカライズされたメッセージ番号、rows[i][1] はパラメーターの配列です。 GetArrayLength(rows) — プロパティの数。 GetArrayLength(parameters) — 1 つのプロパティのパラメーターの数。 ObjID=0 の場合、またはレコードを受信しなかった場合は空の配列。これは、ID 項目のリストや完成したテキストではありません。


## 使用例

### プロパティ ID を列挙する

```vb
# プロパティ ID を列挙する
#
# オブジェクトの構造化プロパティを読み取り、各項目の cliloc ID と置換パラメーターを返します。
#
# Array<Array>：各行は [clilocID:Integer, parameters:Array<String>] です。rows[i][0] はメッセージ
# ID、rows[i][1] はパラメーター配列です。GetArrayLength(rows) はプロパティ数です。未受信または ObjID=0 なら空配列を返します。オブジェクトの
# serial 一覧ではありません。

SUB Main()
    # ObjID=lasttarget は対象を選びます。i は 0 から始まり、row[0] は cliloc ID です。空配列ではループを実行しません。

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        UO.Print('Cliloc: ' + STR(row[0]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- ObjID=lasttarget は対象を選びます。i は 0 から始まり、row[0] は cliloc ID です。空配列ではループを実行しません。

### 各プロパティを翻訳する

```vb
# 各プロパティを翻訳する
#
# オブジェクトの構造化プロパティを読み取り、各項目の cliloc ID と置換パラメーターを返します。
#
# Array<Array>：各行は [clilocID:Integer, parameters:Array<String>] です。rows[i][0] はメッセージ
# ID、rows[i][1] はパラメーター配列です。GetArrayLength(rows) はプロパティ数です。未受信または ObjID=0 なら空配列を返します。オブジェクトの
# serial 一覧ではありません。

SUB Main()
    # GetClilocByID に ClilocID=row[0] と Params=row[1] を順序どおり渡します。行全体を Params に渡さないでください。

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        VAR text = UO.GetClilocByID(row[0], row[1])
        UO.Print(text)
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- GetClilocByID に ClilocID=row[0] と Params=row[1] を順序どおり渡します。行全体を Params に渡さないでください。

### 数値パラメーターを読む

```vb
# 数値パラメーターを読む
#
# オブジェクトの構造化プロパティを読み取り、各項目の cliloc ID と置換パラメーターを返します。
#
# Array<Array>：各行は [clilocID:Integer, parameters:Array<String>] です。rows[i][0] はメッセージ
# ID、rows[i][1] はパラメーター配列です。GetArrayLength(rows) はプロパティ数です。未受信または ObjID=0 なら空配列を返します。オブジェクトの
# serial 一覧ではありません。

SUB Main()
    # wanted=1060401 は例の ID です。必要な ID に置き換えてください。args[0] は String です。Val の前に長さと IsNumeric
    # を確認します。文字列や #cliloc の場合もあります。

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR wanted = 1060401
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        VAR args = row[1]
        IF row[0] = wanted AND GetArrayLength(args) > 0 THEN
            IF IsNumeric(args[0]) THEN
                UO.Print('Value: ' + STR(Val(args[0])))
            END IF
        END IF
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- wanted=1060401 は例の ID です。必要な ID に置き換えてください。args[0] は String です。Val の前に長さと IsNumeric を確認します。文字列や #cliloc の場合もあります。

---

[ru](API-UO-GetTooltipRec) · [en](API-UO-GetTooltipRec-en) · [uk](API-UO-GetTooltipRec-uk) · [de](API-UO-GetTooltipRec-de) · [fr](API-UO-GetTooltipRec-fr) · [it](API-UO-GetTooltipRec-it) · [es](API-UO-GetTooltipRec-es) · [zh-tw](API-UO-GetTooltipRec-zh-tw) · [ja](API-UO-GetTooltipRec-ja) · [ko](API-UO-GetTooltipRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
