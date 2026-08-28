# Ghidra MCP マルウェア静的解析 — オーケストレーション

Ghidra MCP を使用して、`samples/` 配下に配置された解析対象ファイルのマルウェア静的解析を実施してください。

## タスクルートとディレクトリ構造

この `orchestration.md` が置かれているディレクトリをタスクルート (`<TASK_ROOT>`) とします。

タスク開始時点では、次のディレクトリ構造を前提とします。

```text
<TASK_ROOT>/
├── orchestration.md
├── prompt.md
├── template.md
└── samples/
    └── <解析対象ファイル>
```

`samples/` 直下には、解析対象となる通常ファイルを **1つだけ** 配置するものとします。
解析対象のファイル名や拡張子は固定しません。

このタスクでは、明示的に絶対パスが指定されていない限り、**すべての相対パスを `<TASK_ROOT>` 基準で解決してください。**

したがって、各パスは次の意味になります。

- `prompt.md` → `<TASK_ROOT>/prompt.md`
- `template.md` → `<TASK_ROOT>/template.md`
- `samples/` → `<TASK_ROOT>/samples/`

`prompt.md` 内で `template.md` とだけ記載されている場合も、`<TASK_ROOT>/template.md` を指すものとして扱ってください。

## 解析対象の特定

解析開始時に `<TASK_ROOT>/samples/` 直下を確認してください。

`analysis_*_report.md` に一致する既存の解析レポートは解析対象候補から除外してください。

除外後に残った通常ファイルが1つだけ存在する場合、そのファイルを解析対象として特定してください。

そのファイル名を `<SAMPLE_FILE>`、相対パスを `<SAMPLE_PATH>` とし、次のように扱ってください。

```text
<SAMPLE_PATH> = samples/<SAMPLE_FILE>
```

例として、

```text
samples/
├── sample.exe
└── analysis_sample.exe_report.md
```

という状態であれば、

```text
<SAMPLE_FILE> = sample.exe
<SAMPLE_PATH> = samples/sample.exe
```

としてください。

解析対象名を `prompt.md` や `template.md` に固定値として埋め込まないでください。
解析対象を変更する場合は、`samples/` 内の解析対象ファイルを入れ替えるだけで運用できるものとします。

`analysis_*_report.md` を除外した後の通常ファイルが 0 個または 2 個以上存在する場合は、任意のファイルを推測して選択しないでください。期待するディレクトリ構造と一致しないことを明示してください。

必要な `prompt.md` または `template.md` が所定の相対パスに存在しない場合も、親ディレクトリや別ディレクトリから同名ファイルを推測して使用しないでください。

## 使用ファイル

- `prompt.md`: 解析手順・解析方針・制約を定義したメイン解析プロンプト
- `template.md`: 最終解析レポートのテンプレート
- `samples/<SAMPLE_FILE>`: 解析対象

## 実行手順

1. `<TASK_ROOT>/prompt.md` と `<TASK_ROOT>/template.md` を読み、内容を把握してください。
2. `<TASK_ROOT>/samples/` 直下に存在する唯一の通常ファイルを特定し、そのファイルを `<SAMPLE_FILE>`、相対パスを `<SAMPLE_PATH>` としてください。
3. `prompt.md` の指示を解析手順・解析方針・制約として優先して遵守してください。
4. `<TASK_ROOT>/<SAMPLE_PATH>` を現在の Ghidra プロジェクトへ import してください。すでに同一の解析対象が import 済みの場合は重複して import しないでください。
5. import した解析対象プログラムを load し、Ghidra MCP を使用して `prompt.md` に従って解析してください。
6. 解析によって役割を十分な根拠をもって特定できた重要関数については、Ghidra 上で分かりやすい関数名へ rename してください。
   - 推測だけで rename しないでください。
   - 役割を十分に特定できない関数は元の名前を維持してください。
7. 関数名、コメント、型情報など、解析中に Ghidra プロジェクトへ加えた有用な変更を保存してください。
8. 最終レポートは `<TASK_ROOT>/template.md` の構造を使用し、`prompt.md` の規則に従って解析対象と同じ `samples/` ディレクトリへ保存してください。
   - `<SAMPLE_FILE>` を解析対象の basename（拡張子を含むファイル名）として、出力先は `samples/analysis_<SAMPLE_FILE>_report.md` としてください。
   - 例: `samples/sample.exe` → `samples/analysis_sample.exe_report.md`
9. `template.md` 自体は変更しないでください。

## 指示の優先関係

この `orchestration.md` は、ファイル配置、解析対象の特定方法、相対パスの基準、実行順序を定義します。

解析方法、証拠の扱い、安全上の制約、レポート記載規則などの詳細は `prompt.md` を優先してください。

両者に重複する指示がある場合は、次のように解釈してください。

- ファイル配置、相対パス、解析対象の特定、実行順序: `orchestration.md`
- 解析手法、解析基準、証拠評価、安全制約、レポート内容: `prompt.md`
- レポートの章構成: `template.md`

解析対象バイナリは実行せず、静的解析のみ行ってください。
