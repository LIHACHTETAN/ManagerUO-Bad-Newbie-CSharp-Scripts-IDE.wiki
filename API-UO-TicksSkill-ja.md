# UO.TicksSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存されたマーク TicksSkill を読み取ります。

## 正確な構文

```text
UO.TicksSkill() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer — runtime の開始から 10 分の 1 秒で UO.Timer をマークします。 0 - マークがまだ設定されていないか、イベントが最初の 10 分の 1 秒以内に発生しました。ミリ秒やカレンダー時間ではありません。

## 動作

- フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。
- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なる runtime 間ではマークは比較されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. TicksSkill

保存されたマーク TicksSkill を読み取ります。

フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TicksSkill`.

#### 2. Timer

フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。

Integer — runtime の開始から 10 分の 1 秒で UO.Timer をマークします。 0 - マークがまだ設定されていないか、イベントが最初の 10 分の 1 秒以内に発生しました。ミリ秒やカレンダー時間ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Timer`.

UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なる runtime 間ではマークは比較されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存されたマーク TicksSkill を読み取ります。
#
# Integer — runtime の開始から 10 分の 1 秒で UO.Timer をマークします。 0 - まだマークされていません
# セットされたか、イベントが最初の 10 分の 1 秒以内に発生しました。これはミリ秒でもカレンダーでもありません
# 時間。

Sub Main()
    # 保存されたマーク TicksSkill を読み取ります。

    # 保存されたマーク TicksSkill を読み取ります。
    Dim stamp = UO.TicksSkill()
    UO.Print(stamp)
End Sub
```

**パラメーターと実行の説明:**

- 保存されたマーク TicksSkill を読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存されたマーク TicksSkill を読み取ります。
#
# Integer — runtime の開始から 10 分の 1 秒で UO.Timer をマークします。 0 - まだマークされていません
# セットされたか、イベントが最初の 10 分の 1 秒以内に発生しました。これはミリ秒でもカレンダーでもありません
# 時間。

Sub Main()
    # フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。そうではありません
    # すべての手動/サーバーアクションの自動監視。コマンド自体はマークを変更しません。

    # フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。
    Dim stamp = UO.TicksSkill()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**パラメーターと実行の説明:**

- フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存されたマーク TicksSkill を読み取ります。
#
# Integer — runtime の開始から 10 分の 1 秒で UO.Timer をマークします。 0 - まだマークされていません
# セットされたか、イベントが最初の 10 分の 1 秒以内に発生しました。これはミリ秒でもカレンダーでもありません
# 時間。

Sub Main()
    # UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるruntimeの間にマークはありません
    # が比較されます。

    # UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なる runtime 間ではマークは比較されません。
    Dim before = UO.TicksSkill()
    UO.Wait(250)
    Dim after = UO.TicksSkill()
    UO.Print(before = after)
End Sub
```

**パラメーターと実行の説明:**

- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なる runtime 間ではマークは比較されません。

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-TicksSkill) · [en](API-UO-TicksSkill-en) · [uk](API-UO-TicksSkill-uk) · [de](API-UO-TicksSkill-de) · [fr](API-UO-TicksSkill-fr) · [it](API-UO-TicksSkill-it) · [es](API-UO-TicksSkill-es) · [zh-tw](API-UO-TicksSkill-zh-tw) · [ja](API-UO-TicksSkill-ja) · [ko](API-UO-TicksSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
