1-2. プロジェクトを作成する(P30~)

プロジェクトの作成には`create-react-app`コマンドを使う。

そうすることで以下3つの最新のパッケージがインストールされる
- react
- react-dom
- react-scripts


- Reactアプリの作成
```
npx create-react-app hello-world --template=typescript
```

※`npx`は`npm`パッケージで提供されてるコマンドを実行するためのものでパッケージがマシンにインストールされていればそれを、なければ最新版をダウンロードしてきてそれを実行してくれる

- 起動
```
yarn start (PORT=3100)
```