## include

`include`のデフォルト値は以下である。
```toml
include = [
    "*.py", "*.pyi", "*.pyw", "*.ipynb", "*.md", "**/pyproject.toml", "**/ruff.toml", "**/.ruff.toml"
]
```

本プロジェクトでは、簡潔にするため、以下のポリシーを定める。

1. `*.py` のみを対象とし、`*.ipynb` や `*.md` は含めない。
2. srcレイアウトを前提としているため、`src/**/*.py` を含める。
3. テストコードとして、`tests/**/*.py` を含める。
4. Ruffの設定はプロジェクトルートの `pyproject.toml` に集約し、同ファイルも検査対象に含める。

> [!caution]
上記のレイアウトを前提としており、`ruff.toml`の追加・レイアウトの変更など、非推奨とする。

## exclude
デフォルト値は以下である。

```txt
exclude = [
    ".bzr", ".direnv", ".eggs", ".git", ".git-rewrite", ".hg", ".mypy_cache",
    ".nox", ".pants.d",".pytype", ".ruff_cache", ".svn", ".tox", ".venv",
    "__pypackages__", "_build", "buck-out", "dist", "node_modules", "venv"
    ]
```
このように多くのRuffで検査するべきではないファイルを除外している。

本プロジェクトは検査対象を限定しているが、
`src/dist/foo.py`というようなファイルが混入した場合でも、
デフォルト値を書き換えなければ、誤ってRuffの検査対象にならない。

よって、本プロジェクトでは、デフォルト値を書き換えない。

除外対象を追加する必要がある場合は、`extend-exclude`を参照。

## extend-exclude



## extend-include
`include`で指定されたものに加えて、検査対象に含めるファイル。デフォルト値は`[]`である。

本プロジェクトでは、`scripts/**/*.py`というディレクトリを含める。




## force-exclude

公式では`ruff-pre-commit`を使うケースでは、`true`が推奨される。

本プロジェクトでは、デフォルト値を書き換えない。


## respect-gitignore


## extention
本プロジェクトでは、デフォルト値を書き換えない。
