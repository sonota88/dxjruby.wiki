# インストール

- Java 21
  - [JREとJRubyのインストール（2025年）](https://qiita.com/sonota88/items/18620d1b50122006dbb2) を参照
  - `bin/` にパスを通すか、または環境変数 `JAVA_HOME` を設定する
- DXJRuby
  - [Releases](https://github.com/sonota88/dxjruby/releases) から
    Source code（tar.gz または zip）をダウンロードして展開
- JRuby
  - [JRuby のダウンロードページ](https://www.jruby.org/download) から
    JRuby {ver} Binary（.tar.gz または .zip）をダウンロードして展開
  - DXJRuby のルート（ `dxjruby` コマンドがあるフォルダ）に置く
- dxjruby jar
  - [Releases](https://github.com/sonota88/dxjruby/releases) から `dxjruby-{version}.jar` をダウンロード
  - DXJRuby のルート（ `dxjruby` コマンドがあるフォルダ）に置く

以下は必須ではないもの:

- oggdec
  - Ogg Vorbis を再生する場合は必要
  - Ubuntu 24.04 の場合は `apt install vorbis-tools`
