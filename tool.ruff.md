## `required-version`

実行時に要求するRuffのバージョン(`>=0.0.193`のような書き方)。条件を満たさない場合、Ruffはエラーで終了する。

本プロジェクトでは、デフォルト値を書き換えない。Ruffのバージョンは`[dependency-groups]`の`ruff==0.17.*`と`uv.lock`で固定済みであり、ここでも指定すると二重管理になってしまう。

- 型: `str`
- デフォルト値: `null`
- 本プロジェクト: 変更しない

> [!TIP]
> `uv run ruff`ではなく、グローバルにインストールしたRuffを使うと、バージョンがずれることがある。
> 本プロジェクトでは、必ず`uv run ruff`で実行する。

## `target-version`

対象とするPythonの最小バージョン。Ruffは、このバージョンで使えない機能を使った修正を提案しない。

本プロジェクトでは、`"py315"`を指定する。`[project]`の`requires-python = "==3.15.*"`に合わせるためである。

- 型: `"py37" | "py38" | "py39" | "py310" | "py311" | "py312" | "py313" | "py314" | "py315"`
- デフォルト値: `"py311"`
- 本プロジェクト: `"py315"`

> [!TIP]
> 未指定の場合、Ruffは`[project]`の`requires-python`から推測する。
> 公式では`requires-python`の利用が推奨されている。
> しかし、テンプレートとして明示したほうが分かりやすいと判断した。

> [!CAUTION]
> 両方指定した場合は`target-version`が優先される。Pythonのバージョンを上げる際は、両方を書き換えること。

## `per-file-target-version`

ファイルごとに、対象とするPythonのバージョンを指定する。

本プロジェクトでは、デフォルト値を書き換えない。Pythonのバージョンは`==3.15.*`に固定しており、ファイルごとに分ける必要がない。

- 型: `dict[str, PythonVersion]`
- デフォルト値: `{}`
- 本プロジェクト: 変更しない


## `cache-dir`

キャッシュディレクトリのパス。以下の順で優先される。

1. ユーザ設定値(設定ファイルの`cache-dir`)
2. 環境変数(`RUFF_CACHE_DIR`)
3. デフォルト値(`.ruff_cache`)

本プロジェクトでは、`".dev_cache/.ruff_cache"`を指定する。開発関連のキャッシュを`.dev_cache/`に集約するためである。

- 型: `str`
- デフォルト値: `".ruff_cache"`
- 本プロジェクト: `".dev_cache/.ruff_cache"`

> [!CAUTION]
> 本設定は環境変数`RUFF_CACHE_DIR`よりも優先される。環境変数でキャッシュの場所を変えたい場合は、本設定を消す必要がある。

## `indent-width`

インデント1段あたりのスペースの数。フォーマッタのほか、`E501`(長すぎる行)の判定でタブの幅を測るのにも使われる。

本プロジェクトでは、`4`を指定する。Blackに合わせるためである。デフォルト値と同じだが、テンプレートとして明示した。

- 型: `int`
- デフォルト値: `4`
- 本プロジェクト: `4`

> [!TIP]
> PEP 8でも4スペースが推奨されている。

## `line-length`

1行の最大文字数。フォーマッタが改行する位置や、`E501`(長すぎる行)の判定に使われる。

本プロジェクトでは、`88`を指定する。Blackに合わせるためである。デフォルト値と同じだが、テンプレートとして明示した。

- 型: `int`
- デフォルト値: `88`
- 本プロジェクト: `88`

> [!CAUTION]
> 日本語(全角文字)や絵文字を含む行は、文字の表示幅で数える。全角文字は1文字を2文字分として数える。


## `src`

自作モジュールを探すディレクトリ。ここで見つかったモジュールは、import文の並べ替えなどで「自作(first-party)」として扱われる。

本プロジェクトでは、デフォルト値を書き換えない。srcレイアウトを前提としており、デフォルト値に`src`が含まれているので、変更する必要がない。

- 型: `list[str]`
- デフォルト値: `[".", "src"]`
- 本プロジェクト: 変更しない

> [!CAUTION]
> `lib/`など、`src/`以外にモジュールを置くと、自作モジュールとして扱われない。

## `namespace-packages`

指定したディレクトリを、`__init__.py`があるものとして扱う。

本プロジェクトでは、デフォルト値を書き換えない。`__init__.py`を置く通常のパッケージを前提としている。

- 型: `list[str]`
- デフォルト値: `[]`
- 本プロジェクト: 変更しない

## `builtins`

Pythonの組み込み関数に加えて、定義済みとして扱う名前。

本プロジェクトでは、デフォルト値を書き換えない。独自の組み込み名を追加する必要がない。

- 型: `list[str]`
- デフォルト値: `[]`
- 本プロジェクト: 変更しない

## `extend`

指定した設定ファイルを土台として読み込み、その上に自分の設定を重ねる。

本プロジェクトでは、デフォルト値を書き換えない。設定は`pyproject.toml`に集約しており、他の設定ファイルを土台にしない。

- 型: `str`
- デフォルト値: `null`
- 本プロジェクト: 変更しない

> [!CAUTION]
> 多くの設定は自分の値で「上書き」されるが、ルールの選択は特殊で扱い方が難しい。
> - 自分で`lint.select`を書いた場合: それが新しい基準になり、土台側の`lint.ignore`は捨てられる。
> - 自分で`lint.select`を書かない場合: 土台側の選択を引き継ぎ、`lint.ignore`は両方が足し合わされる。


## `include`

Ruffの検査対象に含めるファイルのパターン。

本プロジェクトでは、検査対象を必要なファイルだけに限定する。簡潔にするため、以下のポリシーを定めた。

1. `*.py`のみを対象とし、`*.ipynb`や`*.md`は含めない。
2. srcレイアウトを前提としているため、`src/**/*.py`を含める。
3. テストコードとして、`tests/**/*.py`を含める。
4. PoCやデバッグのために、`scripts/**/*.py`を含める。
5. Ruffの設定はプロジェクトルートの`pyproject.toml`に集約し、同ファイルも検査対象に含める。

- 型: `list[str]`
- デフォルト値: 下記
- 本プロジェクト: 下記

```toml
# デフォルト値
include = [
    "*.py", "*.pyi", "*.pyw", "*.ipynb", "*.md",
    "**/pyproject.toml", "**/ruff.toml", "**/.ruff.toml",
]
```

```toml
# 本プロジェクト
include = [
    "src/**/*.py",
    "tests/**/*.py",
    "scripts/**/*.py",
    "pyproject.toml",
]
```

> [!CAUTION]
> 上記のレイアウトを前提としている。`ruff.toml`の追加やレイアウトの変更は非推奨とする。

## `exclude`

検査(lint)と整形(format)の対象から外すファイルのパターン。

本プロジェクトでは、デフォルト値を書き換えない。デフォルト値は、Ruffで検査するべきではないファイルを網羅的に除外している。
本プロジェクトは`include`で検査対象を限定しているが、デフォルト値のままにしておけば、`src/dist/foo.py`のようなファイルが混入しても誤って検査対象にならない。

- 型: `list[str]`
- デフォルト値: 下記
- 本プロジェクト: 変更しない

```toml
# デフォルト値
exclude = [
    ".bzr", ".direnv", ".eggs", ".git", ".git-rewrite", ".hg", ".mypy_cache",
    ".nox", ".pants.d", ".pytype", ".ruff_cache", ".svn", ".tox", ".venv",
    "__pypackages__", "_build", "buck-out", "dist", "node_modules", "venv",
]
```

## `extend-exclude`

`exclude`に加えて、検査対象から外すファイルのパターン。

本プロジェクトでは、デフォルト値を書き換えない。現時点で、追加で除外したいファイルがない。

- 型: `list[str]`
- デフォルト値: `[]`
- 本プロジェクト: 変更しない

> [!TIP]
> `exclude`は網羅性が高く、書き換えるのは非推奨だと思われる。
> 検査対象から外したいファイルは、本項目に追加するほうが安全である。

## `extend-include`

`include`に加えて、検査対象に含めるファイルのパターン。

本プロジェクトでは、デフォルト値を書き換えない。検査対象は`include`だけで管理したほうが簡明である。

- 型: `list[str]`
- デフォルト値: `[]`
- 本プロジェクト: 変更しない

> [!TIP]
> `scripts/**/*.py`を本項目に置くこともできる。
> しかし、簡明さを優先して置かないと判断した。

## `force-exclude`

`ruff check src/dist/foo.py`のようにファイルを直接指定して実行した場合でも、`exclude`と`extend-exclude`を守らせるかどうか。

本プロジェクトでは、デフォルト値を書き換えない。公式では、`ruff-pre-commit`を使う場合に便利な設定だと説明されている。
しかし、本プロジェクトの`pre-commit`はミラー(`ruff-pre-commit`)を使用しない。

- 型: `bool`
- デフォルト値: `false`
- 本プロジェクト: 変更しない

## `respect-gitignore`

`.gitignore`などで無視されているファイルを、検査対象から自動で外すかどうか。

本プロジェクトでは、デフォルト値を書き換えない。Gitで管理しないファイルは、Ruffでも検査する必要がないと判断した。

- 型: `bool`
- デフォルト値: `true`
- 本プロジェクト: 変更しない

> [!TIP]
> `.gitignore`の他に、`.ignore`・`.git/info/exclude`・グローバルな`gitignore`も対象になる。

## `extension`

独自の拡張子を、既知のファイル種別(`python`, `pyi`, `ipynb`, `markdown`)として扱わせる。

本プロジェクトでは、デフォルト値を書き換えない。独自の拡張子を追加すると、`include`で定めた「`*.py`のみを対象とする」ポリシーに反してしまう。

- 型: `dict[str, Language]`
- デフォルト値: `{}`
- 本プロジェクト: 変更しない

> [!CAUTION]
> ここに書いた拡張子は、自動で`include`に追加される。

## `fix`

`ruff check`を実行したとき、`--fix`を付けなくても自動修正するかどうか。自動修正されるのは安全な修正だけで、安全でない修正は`unsafe-fixes`も有効な場合に限られる。

本プロジェクトでは、デフォルト値を書き換えない。`ruff check`は「検査するだけ」、`ruff check --fix`は「修正もする」と、コマンドを見ただけで挙動が分かるほうがテンプレートとして適切である。
`true`にすると、検査のつもりで実行してもファイルが書き換わってしまう。

- 型: `bool`
- デフォルト値: `false`
- 本プロジェクト: 変更しない

> [!TIP]
> 本設定はコマンドラインの`--fix`・`--no-fix`で上書きできる。
> 本プロジェクトでは、修正したいときに`uv run ruff check --fix`と明示して実行する。

## `fix-only`

`fix`と同様に自動修正し、さらに修正しきれなかった違反を表示しない。本設定を`true`にすると、`fix`も`true`として扱われる。

本プロジェクトでは、デフォルト値を書き換えない。`fix`と同様に、コマンドの挙動が紛らわしくなってしまう。
加えて、残った違反が表示されないため、修正しきれなかった問題に気づけなくなる。

- 型: `bool`
- デフォルト値: `false`
- 本プロジェクト: 変更しない

> [!CAUTION]
> 本設定を有効にすると、違反が残っていても`ruff check`は成功(終了コード`0`)で終わる。
> CIで実行すると、違反があるのに検査を通過してしまう。

## `unsafe-fixes`

安全でない修正(コードの動作が変わりうる修正)を適用するかどうか。デフォルト値の`null`では適用せず、安全でない修正があればヒントだけを表示する。

本プロジェクトでは、デフォルト値を書き換えない。安全でない修正を自動で適用するのは危険である。
例えば、未使用の変数を消す修正(`F841`)は安全でない修正に分類される。`x = g()`は`g()`に書き換えられるが、代入に付いていたコメントまで消えることがあるからである。
ヒントは、修正の候補があることに気づくきっかけになるので残しておく。

- 型: `bool`
- デフォルト値: `null`
- 本プロジェクト: 変更しない

```console
$ uv run ruff check
u.py:2:5: F841 Local variable `x` is assigned to but never used
Found 1 error.
1 unsafe fix available with `--fix --unsafe-fixes`.
```

> [!TIP]
> `false`にすると、最終行のヒントも表示されなくなる。
> 安全でない修正を適用したい場合は、内容を確認したうえで`uv run ruff check --fix --unsafe-fixes`を実行する。

## `output-format`

違反の表示形式。

本プロジェクトでは、`"grouped"`を指定する。`"grouped"`は違反をファイルごとにまとめて表示するので、どのファイルを直せばよいか一目で分かる。
デフォルト値の`"full"`は該当コードと修正案も表示して詳しい反面、違反1件ごとに10行前後を使うため、違反が多いと一覧しにくい。

- 型: `"full" | "concise" | "grouped" | "json" | "junit" | "github" | "gitlab" | "pylint" | "azure"`
- デフォルト値: `"full"`
- 本プロジェクト: `"grouped"`

```console
$ uv run ruff check --output-format full
F401 [*] `os` imported but unused
 --> a.py:1:8
  |
1 | import os
  |        ^^
2 | import math
  |
help: Remove unused import: `os`
  |
  - import os
1 | import math
  |
...(違反1件ごとに続く)
```

```console
$ uv run ruff check --output-format grouped
a.py:
  1:8 F401 [*] `os` imported but unused
  2:8 F401 [*] `math` imported but unused

b.py:
  1:8 F401 [*] `sys` imported but unused
```

> [!TIP]
> その他の選択肢は以下のとおり。
> - `"concise"`: 1件を1行で表示する(`a.py:1:8: F401 ...`)。
> - `"json"`, `"junit"`: 他のプログラムで読み取るための形式。
> - `"github"`, `"gitlab"`, `"azure"`: 各CIサービスの画面に違反を表示するための形式。
> - `"pylint"`: Pylintと同じ表示形式。

> [!TIP]
> 本設定はコマンドラインの`--output-format`で上書きできる。
> 該当コードを確認したいときは、`uv run ruff check --output-format full`を実行する。

## `output-prefer-rule-codes`

previewモードを有効にしていても、違反を名前(`unused-import`)ではなくコード(`F401`)で表示するかどうか。

本プロジェクトでは、デフォルト値を書き換えない。previewモードを使わない(`preview`を参照)ので、本設定は影響しない。

- 型: `bool`
- デフォルト値: `false`
- 本プロジェクト: 変更しない

```console
$ ruff check --preview --config 'output-prefer-rule-codes = true' --output-format=concise example.py
example.py:1:8: F401 [*] `math` imported but unused
$ ruff check --preview --config 'output-prefer-rule-codes = false' --output-format=concise example.py
example.py:1:8: unused-import: [*] `math` imported but unused
```

> [!TIP]
> previewモードでは、違反がコードではなく名前で表示されるようになる。
> コードで表示されるのは、previewモードでない場合と、本設定を`true`にした場合である。

## `preview`

previewモードを有効にするかどうか。有効にすると、開発中の不安定なルール・修正・整形が使われる。

本プロジェクトでは、デフォルト値を書き換えない。不安定な機能を使うのは、テンプレートとして不適当である。
previewモードの機能は、Ruffのバージョンアップで挙動が変わったり、削除されたりすることがある。

- 型: `bool`
- デフォルト値: `false`
- 本プロジェクト: 変更しない

> [!CAUTION]
> 本設定は検査(lint)と整形(format)の両方に影響する。
> 有効にすると、Ruffのバージョンを上げただけで整形結果が変わり、無関係な差分が大量に出ることがある。


## `show-fixes`

自動修正した違反の一覧を表示するかどうか。

本プロジェクトでは、デフォルト値を書き換えない。必要なときに`--show-fixes`を付ければ足りる。
修正後の差分は`git diff`でも確認できる。

- 型: `bool`
- デフォルト値: `false`
- 本プロジェクト: 変更しない

```console
$ uv run ruff check --fix --show-fixes

Fixed 2 errors:
- c.py:
    2 × F401 (unused-import)

Found 2 errors (2 fixed, 0 remaining).
```

> [!TIP]
> 本設定がない場合、`Found 2 errors (2 fixed, 0 remaining).`の行だけが表示される。