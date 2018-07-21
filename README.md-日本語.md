これは [README.md](https://github.com/hfu/refuel/blob/master/README.md) の日本語訳です。このプロジェクトにおいては、README.md が仕様として働いています。乖離が生じた場合には、常に英文版を優先してください。

# refuel
オンラインの GeoJSON タイルから、mokuroku.csv.gz を使ってベクトルタイルの mbtiles を作ります。

## 背景
これは予備的な実験です。 

## インストール
```console
$ git clone git@github.com:hfu/refuel.git
$ cd refuel
$ npm install
```

## 使い方
```console
$ npm run refuel 
$ tile-join -o experimental.mbtiles *.mbtiles
```
tile-join を実行するためには [tippecanoe](https://github.com/mapbox/tippecanoe) をインストールしておく必要があります。

## 参考資料
### 技術的要素
- [binarian](https://github.com/hfu/binarian) には GeoJSON タイルを（バイナリ）ベクトルタイルに変換する基本的なコードがあります。
- [stratify-spec](https://github.com/hfu/stratify-spec) は GeoJSON 地物に（バイナリ）ベクトルタイル内のレイヤを割り当てる設定を書くための仕様です。これは、GeoJSON を（バイナリ）ベクトルタイルに変換する際に必要な、データに依存した設定です。
- [mokuroku-stream](https://github.com/hfu/mokuroku-stream) には mokuroku.csv.gz からタイル番号を得るための基本的なコードがあります。
- [hst2mbtiles](https://github.com/hfu/hst2mbtiles) は [headless serialtiles](https://github.com/hfu/headless-serialtiles-spec) から mbtiles を作るためのツールです。