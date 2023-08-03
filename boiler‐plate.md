次のワンライナーをプロジェクト内部で走らせることで、ファイルがインストールされます。

```
curl -L https://raw.githubusercontent.com/tarosky/workflows/main/setup.sh | bash
```

## インストールされるもの

[boilerplate](https://github.com/tarosky/workflows/tree/main/boilerplate)内のファイルがインストールされます。

## 注意点

- PHPUnitなどを使わない場合は削除してください。
- ローカルディレクトリの名前がプロジェクト名になります。リポジトリの名前と揃えるようにしてください。
- プラグインスラッグはローカルディレクトリの名前になります。 `tarosky/awesome-plugin` なら、　`awesome-plugin/awesome-plugin.php` をエントリーファイルにしてください。
