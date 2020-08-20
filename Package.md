パッケージについて
===
WWA Wingでは [Lerna](https://lernajs.io) によって1つのWWA Wingリポジトリに複数のnpmパッケージが入っています。
このような複数のパッケージ構成を **monorepo** と言われています。

WWA Wing で構成されている npm パッケージはリポジトリの packages ディレクトリで確認できます。

## 扱い方

### パッケージを新規追加する
1. `npx lerna create (パッケージ名)` を実行します。
    - `package name` は `@wwawing/(1.のディレクトリ名)` とします。
    - `version` は `0.0.0` とします。
    - `description` にはそのパッケージについて簡単な説明を入力します。
    - `keywords` にはそのパッケージに関する単語を入力します。わからない場合は空欄のままでも構いません。
    - `hogepage` はそのままで構いません。
    - `license` は `MIT` とします。
    - `entry point` はそのままで構いませんが、後に変更が必要になった場合はその都度変更してください。
    - `git repository` はそのままで構いません。
2. `packages` ディレクトリにパッケージが新しく作成されます。

### 既存のWWA Wingパッケージにnpmパッケージを追加する
ここで言う「追加する」とは、依存関係を加えることです。

npmパッケージは、元々Node.jsのソフトウェアパッケージとして利用されていました。OSSとして公開されているライブラリに依存関係を加えることで、簡単かつわかりやすくソフトウェアを構築することができます。

```
npx lerna add (npmパッケージ名)
```

ただし、上記の場合は **すべてのWWA Wingパッケージ** に依存関係を加えます。

特定のWWA Wingパッケージにのみnpmパッケージを作成する場合は、以下のように `--scope` を追加します。

```
npx lerna add (npmパッケージ名) --scope=(WWA Wingパッケージ名)
```

ですので、WWA Wingの engine に TypeScript を追加したい場合は以下の通りとします。

```
npx lerna add typescript --scope=@wwawing/engine
```

また、**既存のWWA Wingパッケージのnpmパッケージをアップデートしたい場合も、上記のように追加を行います**。

#### devDependencies に含めたい場合
さて、これまで説明していたのは `dependencies` に含まれることを前提に説明していました。
 
`devDependencies` に追加したい場合は、以下のように `--dev` を追加します。上記の `--scope` との併用も可能です。

- 💡 package.json にある `dependencies` はWWA Wingの動作で、 `devDependencies` はWWA Wingの開発で必要なパッケージを定義しています。

```
npx lerna add (npmパッケージ名) --dev
```

- https://github.com/lerna/lerna/tree/master/commands/add#readme
- https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file

## コマンドについて
WWA Wing の各 npm パッケージには `npm run ...` で実行できるコマンドが用意されています。
利用できるコマンドは各 npm パッケージ毎に異なりますが、大体のパッケージは下記のコマンドが用意されています。

- `test` ... テスト (ただし対応しているパッケージのみ実行可能)
- `build` ... WWA Wing のビルドに必要な実行ファイルの作成
- `clean` ... `build` で生成された中間ファイルの削除

## 注意事項
各パッケージは Lerna によって管理されているため、以下の点にご注意ください。
誤った使い方をすると、WWA Wingが正常に動作できなくなります。

- 各パッケージのディレクトリで `npm install` をしない( `npm run bootstrap` か `npm add` を実行してください )。
