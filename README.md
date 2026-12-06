# AI Text Summarizer (CLI)

OpenAI APIを使用して、テキストファイルの内容を要約するPython製のCLIツールです。

コマンドラインから入力ファイルと要約モードを指定することで、用途に応じた要約結果を取得できます。

PythonとAI APIの学習を目的として作成しました。

## 機能

- テキストファイルを入力として要約を生成
- 複数の要約モードに対応
  - `normal`：通常の要約
  - `short`：一文要約
  - `long`：丁寧な要約
  - `bullet`：箇条書き
  - `emoji`：絵文字付き
- 要約結果を標準出力に表示し、ファイルにも保存
- 出力ファイル名の指定
- エラー発生時のログ出力
- デバッグモード

## 使用技術

- Python
- OpenAI API
- argparse
- logging
- python-dotenv

## セットアップ

### 1. 仮想環境を作成して有効化する

Windowsの場合：

```powershell
python -m venv venv
venv\Scripts\activate
```

### 2. 必要なパッケージをインストールする

```powershell
python -m pip install -r requirements.txt
```

### 3. OpenAI APIキーを設定する

プロジェクトフォルダに `.env` ファイルを作成し、次の内容を記載してください。

```env
OPENAI_API_KEY=your_api_key
```

`your_api_key` の部分には、自分のOpenAI APIキーを入力してください。

`.env` ファイルはGitHubに公開しないでください。

## 使い方

### 通常の要約

```powershell
python main.py input.txt
```

### 要約モードを指定する

```powershell
python main.py input.txt --mode short
python main.py input.txt --mode long
python main.py input.txt --mode bullet
python main.py input.txt --mode emoji
```

### 出力ファイル名を指定する

```powershell
python main.py input.txt -o summary.txt
```

出力ファイル名を指定しない場合は、入力ファイル名をもとに `_summary.txt` が付いたファイルが自動で作成されます。

同名のファイルがすでにある場合は、上書きしないよう連番が付けられます。

### デバッグモードで実行する

```powershell
python main.py input.txt --debug
```

## 出力例

```text
--- 要約結果 ---
今日はAIエンジニアを目指して勉強を始め、PythonでOpenAIのAPIを使って
AIと対話できた。エラーもあったが、一つずつ原因を調べて解決した。
```

## 学習ポイント

- PythonによるCLIツールの作成
- argparseを用いたコマンドライン引数処理
- OpenAI APIの基本的な使い方
- loggingを用いたログ出力
- try / exceptを用いた例外処理
- CLI処理と要約ロジックの責務分離

## 学習ログ

### Day 1

- Python環境構築（venv）
- OpenAI APIキーの設定
- 最初のAPI呼び出し

### Day 2

- テキストファイル入力
- 要約モードの切り替え
- 関数化

### Day 3

- sys.argvによるCLI対応
- モード指定（short / long / bullet / emoji）

### Day 4

- argparse対応
- `--help` の自動生成
- 関数の責任分離
- 実行順・スコープの理解

### Day 5

- loggingによるログ出力（INFO / ERROR）
- try / exceptを用いた例外処理
- ファイル未存在・API失敗時のエラーハンドリング
- 要約結果のファイル保存
- 実務を意識したCLIツール改善

### Day 6

- if文が何を確認しているかの理解
- `if x:` は `bool(x)` を見ていると理解
- `None` は `False` 扱いになることを確認
- 空文字 `""` も `False` 扱いになることを確認
- `if x is None` と `if x` の違いを理解

### Day 7

- `OPENAI_API_KEY` の存在チェックを追加（未設定時はエラー終了）
- 入力ファイルが空の場合のエラーハンドリングを追加
- 出力ファイル名を自動生成（`input_summary.txt` 形式）
- `os.path.splitext` を使用してファイル名と拡張子を分離

### Day 8

- 入力ファイル読み込み処理を `read_input_file` 関数に分離
- mainの処理フローを整理（処理と実行部分を分離）
- 関数化後の動作確認とエラー修正

### Day 9

- `-o` / `--output` オプションを追加し、出力ファイル名を指定可能に
- 出力ファイルが未指定の場合、自動で `_summary.txt` を付与する処理を実装
- 既存ファイルがある場合に上書きしないよう、`os.path.exists()` と whileを用いた連番付与処理を追加
- 保存処理の動作確認（複数回実行テスト）

### Day 10

- `--debug` オプションを追加し、デバッグモードを実装
- loggingレベルを動的に切り替える処理を追加（INFO / DEBUG）
- `summarize_text()` 内にdebugログを追加
- try / except構造とインデントの重要性を再確認
- 命名規則（snake_case / PascalCase / UPPER_CASE）について理解
