Taroskyのオーガニゼーションで共有している[ワークフロー](https://docs.github.com/ja/actions/using-workflows/reusing-workflows)＆[複合アクション](https://docs.github.com/ja/actions/creating-actions/creating-a-composite-action)です。

## ワークフロー

[.github/workflows](https://github.com/tarosky/workflows/tree/main/.github/workflows)に格納されています。それ自体で完結します。各オプションはymlファイルの先頭に記載されている`inputs`項目で確認できます。オプションはjob内の`with`で[指定](https://docs.github.com/ja/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idwith)します。

### PHPUnit

PHP+MySQL+WordPressをインストールし、ユニットテストを行います。リポジトリにcomposerが入っており、PHPUnitをcomposer scriptから実行できる必要があります。
デフォルトのコマンドは `test` です。変更する場合は `composer_command: unittest` というように指定してください。

```yaml
jobs:
  test:
    strategy:
      matrix:
        php: [ '7.3', '7.4', '8.0' ] # PHP versions to check.
        wp: [ 'latest', '5.9' ]      # WordPress version to check.
    uses: tarosky/workflows/.github/workflows/wp-unit-test.yml@main
    with:
        php_version: ${{ matrix.php }}
        wp_version: ${{ matrix.wp }}
```

#### コードカバレッジ

`coverage: true` を指定すると、[pcov](https://github.com/krakjoe/pcov)を使ったコードカバレッジ計測が有効になります。結果はGitHub Job Summaryに出力され、`coverage.xml`（Clover形式）がartifactとしてアップロードされます。

```yaml
jobs:
  test:
    strategy:
      matrix:
        php: [ '7.4', '8.0' ]
        wp: [ 'latest', '5.9' ]
    uses: tarosky/workflows/.github/workflows/wp-unit-test.yml@main
    with:
        php_version: ${{ matrix.php }}
        wp_version: ${{ matrix.wp }}
        # PHP 8.0 + latest の組み合わせでのみカバレッジを計測
        coverage: ${{ matrix.php == '8.0' && matrix.wp == 'latest' }}
```

呼び出し側の `phpunit.xml.dist` に `<coverage>` セクションが必要です。また、`composer test` が PHPUnit を直接呼んでおり、`--` でPHPUnit引数を渡せる前提です。

```xml
<coverage processUncoveredFiles="true">
  <include>
    <directory suffix=".php">./src</directory>
  </include>
</coverage>
```

WordPressのテスト環境を動作させるためには、[WordPressテストスイート](https://develop.svn.wordpress.org/trunk/)を用意しなければならず、WP-CLIチームがメンテナンスしている[install-wp-tests.sh](https://github.com/wp-cli/scaffold-command/blob/main/templates/install-wp-tests.sh)などを使うことが求められます。

このアクションでは指定したWordPressとPHPのバージョンをインストールし、MySQLを起動してテストのための環境を用意します。

[wp-env](https://ja.wordpress.org/team/handbook/block-editor/reference-guides/packages/packages-env/)のようなDockerを使って開発している場合はGitHub ActionsでDockerを動かすことでローカルと同じテスト環境を再現できます。

### PHP CodeSniffer

PHPでcomposerをインストールし、スクリプトを実行します。`composer lint` で動作します。コマンド名を変更する場合は `composer_command: lint_php` で指定してください。

```yaml
jobs:
  phpcs:
    uses: tarosky/workflows/.github/workflows/phpcs.yml@main
    with:
      version: 8.0
```

### PHP Short Open Tag

PHP8.0から `<?` が非推奨となりましが、この記法はPHP_CodeSnifferでは見つけることができないケースがあり、この結果、本番環境でFatal Errorを起こすことがありました。
このワークフローではPHPファイルをスキャンし、ショートオープンタグを見つけるとエラーになります。

`path`でスキャンするパスを指定してください。デフォルトはリポジトリルートです。

```yaml
jobs:
  php-shor-open-tag:
    uses: tarosky/workflows/.github/workflows/php-short-open-tag.yml@main
    with:
      path: 'wp-content/themes/my-theme' # WordPressを丸ごとディレクトリに入れている場合など
```

### PHP Lint

Wordpress公式ディレクトリでは、SVNのpre-commitフックで`php -l file.php` を全PHPファイルに対して実行し、エラーが起きるとリジェクトします。composerなどを利用している場合、vendorディレクトリの中にある依存ライブラリがひっかかるケースもあり、なおかつデプロイという最終段階になってはじめて露見するので、事前にこのチェックを通過しておくとわかりやすいです。
`path`でスキャンするパスを指定してください。デフォルトはリポジトリルートです。

W.I.P ビルドスクリプトの指定などは実装予定です。

```yaml
jobs:
  phplint:
    uses: tarosky/workflows/.github/workflows/phplint.yml@main
    with:
      version: 8.1 # デプロイする際のPHPバージョンがわかっている場合など
      path: 'wp-content/themes/my-theme' # WordPressを丸ごとディレクトリに入れている場合など
```


### npmテスト

Nodeをインストールし、npmでテストを行います。npm スクリプトで `lint` が動作することが前提です。また、`package`にコマンド名を渡すことで、ビルドが成功するかを検証することも可能です。これはdependabotなどを有効にしている場合に活用できます。

```yaml
jobs:
  assets:
    uses: tarosky/workflows/.github/workflows/npm.yml@main
    with:
      node_version: 16 # デフォルトは14
      command: test # デフォルトは lint
      package: build # この場合、 npm run build を実行。指定なしなら何もしない
```

### backlog

Backlogの課題番号がコミットメッセージに含まれている場合、通知を行います。

- tarosky-bot というユーザーがBacklogの当該プロジェクトのメンバーになっている必要があります。
- `BACKLOG_API_KEY` という名称で[APIキー](https://support-ja.backlog.com/hc/ja/articles/360035641754-API%E3%81%AE%E8%A8%AD%E5%AE%9A)がプロジェクトまたは組織で利用できる必要があります。
- `secrets: inherit` を指定し、BacklogのAPIキーをワークフローが利用できるようにしてください。
- `host` を変更すると、Backlog スペースを変更できます。

```yaml
jobs:
  notify:
    uses: tarosky/workflows/.github/workflows/backlog.yml@main
    with:
      project: PJ_STANDARD
    secrets: inherit
```

### タグをブランチに限定する

タグでプロダクションをリリースするような場合、そのタグがメインブランチに所属しているかどうかを確認します。
リリース用のジョブの前に実行してください。

```yaml
jobs:
  # タグ付きコミットなら、それがmainブランチにあるのかチェックする
  tags-check:
    uses: tarosky/workflows/.github/workflows/check-tag-in-branch.yml@main
    if: contains(github.ref, 'refs/tags/')
    with:
      allowed_branch: "main"
  # リリース作業のジョブ
  release:
    needs: tag-check # mainブランチのタグだけで実行
    environment:
      name: production
      url: https://example.com
    steps:
      # 以下、リリース作業のステップ      
```


### 自動PR

設定したトリガーから指定するブランチへのPRを自動で作成します。デフォルト値では `main` ブランチへのPRが指定されており、`staging` ブランチから `main` ブランチへの自動PR作成を想定しています。PRのマージ先ブランチ名、PRタイトル、PRボディテキスト、付与するラベルを指定できます。

```yaml
name: Auto PR to main branch from staging
on:
  push:
    branches: [staging]
jobs:
  auto-pr:
    uses: tarosky/workflows/.github/workflows/auto-pr.yml@main
```

## 複合アクション

複合アクションは `job.steps` で指定します。workflowと同様、オプション項目を`with`で指定します。

### distignore

`.distignore` ファイルがリポジトリにある場合、記載されているファイルをすべて削除します。リリース前の処理などに便利です。

```yaml
jobs:
  release:
    steps:
      - name: Clean Package
        uses: tarosky/workflows/actions/distignore@main
```

### wp-readme

`README.md` をWordPressに対応した `readme.txt` に変換します。[wp-readme](https://github.com/fumikito/wp-readme)を利用しています。

```yaml
jobs:
  release:
    steps:
      - name: Generate readme.txt
        uses: tarosky/workflows/actions/wp-readme@main
```

### versioning

GitHubのタグ情報を元に、style.cssなどのタグを書き換えます。`prefix` を指定すると、　`version` から削除する文字列を指定できます。

```yaml
jobs:
  release:
    steps:
      - name: Versioning
        uses: tarosky/workflows/actions/versioning@main
        with:
          version: ${{ github.ref }} # 大体の場合はGitHubのタグを参照します。
          files: style.css # カンマ区切りで記載できます。
```
