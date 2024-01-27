# これはなんですか？
FiveM用ELSと[WM-ServerSirens](https://github.com/Walsheyy/WMServerSirens)を組み合わせたものです

これを導入すると構文を変更する必要がなく、簡単にでサーバーサイドでサイレン音を制御できます

### 前提条件
- [WM-ServerSiren](https://github.com/Walsheyy/WMServerSirens)
- ELS対応車両と`車両名.xml`


#### デフォルトキー設定
https://github.com/MrDaGree/ELS-FiveM/wiki/Controls

#### インストール方法
1. レポジトリをクローンするか[releases](../../releases/latest)からダウンロードしてください
    * Note: もしクローンをする場合は`[ELS]` 若しくは`path`引数を渡してください (追記: `git clone https://github.com/tah5882/ELS-FiveM [ELS]`を`resources`ディレクトリで実行することでも可能です).
2. あなたのサーバーの`resource`ディレクトリにダウンロードしたものを置いてください
5. `vcf`ディレクトリに車両のXMLファイルを置き、vcf.luaで読み込んでください
6. 楽しんで！