## :file_folder: `src`

## :file_folder: `namespace-package`

## :file_folder: `cache-dir`
キャッシュディレクトリのパス。

1. 環境変数(RUFF_CACHE_DIR)
2. ユーザ設定値
3. デフォルト設定値
の順で優先される。

本プロジェクトでは、`".dev_cache/.ruff_cache"`をユーザ設定値として採用。

> [!caution]
> 環境変数によって書き換えないように注意。

## :bike: extend
指定されたファイルを読み込んで設定を「マージ」する。
設定を集約したいので、本プロジェクトでは未指定。

> [!caution]
> 「上書き」ではなく「マージ」なので、扱い方が難しい。
