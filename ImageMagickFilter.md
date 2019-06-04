# ImageMagick のパラメータを楽に決めたい

スキャン画像の修正を ImageMagick で行いたい場合パラメータをいちいち変えて試してみるの面倒ですよね。
ボタンやスライダーでいい感じのパラメータを決めることができます。

黄ばみ削除の場合

- `channel RED separate` をチェック

裏写り削除の場合

- `modulatoin` をトーンが消えないギリギリまで上げていく
- 全体的に薄くなった場合は `normalize` をチェック

色が薄くなっている場合

- `normalize` や `auto level` が効かない場合
- `gamma` をチェック
- スライダーの値を下げていく

TODO

- 濃いトーン内の裏写り
- モアレ消し （http://www.fmwconcepts.com/imagemagick/notch/index.php ）

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/52807817@N00/38266839241/in/datetaken-public/" title="imagemagickfilter"><img src="https://farm5.staticflickr.com/4554/38266839241_6edf78886f_z.jpg" width="640" height="328" alt="imagemagickfilter"></a>

パラメータは一番下のステータスバーに表示されるのでそれをコピペして `mogrify` するなりして下さい。

[MavenAntTasks](https://github.com/umjammer/umjammer/wiki/MavenAntTasks)に依存しています。

```shell
$ git clone https://github.com/umjammer/vavi-image-sandbox.git
$ cd vavi-image-sandbox
$ ant magick -Dmagick.in=your_image.jpg
```