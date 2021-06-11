# HTC VIVE(無印)
<img width=500 src="https://gyazo.com/9c639940adcf32bc2891cced100b812b/raw" />

- https://www.vive.com/setup/
- windowsで試し中（デュアルディスプレイが可能な環境じゃないとセットアップできない）
- motion trackerとcontrollerが揃ってないとそもそもsetupができなかったので後日研究室で探して再度試す。-> motion trackerとcontroller用意したら描画できた！
- C++のコード経由でHTC Viveに空間を描画していく

<img src="https://user-images.githubusercontent.com/32413673/121644517-0de33580-cace-11eb-991c-1cc111c14338.png" />

# Oculus Rift DK2
- Windows, Ubuntu, Mac諸々で試したけど動かない
  - 要求するグラフィックボードの水準が高いので物理的にMacbookでは動かせなさそう
  - 唯一動きそうな [Oculus SDK for Windows 1.8.0](https://developer.oculus.com/downloads/package/oculus-sdk-for-windows/1.8.0/)でもサンプルコードの `.exe` ファイルを実行するがHMDには何も描画されず。
    - 上記の起動の仕方が間違っている可能性があるので後ほど試す
  - ただPC側がdual displayとしての認識はしてたのでsdkなどを使わない別の手段で適切な設定をすれば動く可能性はあるが茨の道なので一旦保留
  - とりあえず正規ルートでのsetupは難しそう
- Oculusの公式サイトでセットアップしようとすると選択肢に出てこない。
- Forrest, 2014の論文ではOculus Rift DK1(か2?)が使われていたのでForrestのコードを動かす意味でも動かせるようにしておきたい。

<img width=500 src="https://user-images.githubusercontent.com/32413673/121523301-06ba1a00-ca31-11eb-95cf-d38f29d4507e.JPG" />

# iPhone as HMD
- TODO

# HMD名
- TODO: 項目を用意して整理する
## デバイス分類
etc. standalone, 
## 対応ホスト環境, 推奨環境
## 開発企業