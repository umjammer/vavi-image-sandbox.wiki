# ImageMagick のパラメータを楽に決めたい

スキャン画像の修正を ImageMagick で行いたい場合パラメータをいちいち変えて試してみるの面倒ですよね。
ボタンやスライダーでいい感じのパラメータを決めることができます。

## How To

#### 黄ばみ削除の場合

- `channel RED separate` をチェック

#### 裏写り削除の場合

- `modulatoin` をトーンが消えないギリギリまで上げていく
- 全体的に薄くなった場合は `normalize` をチェック

#### 色が薄くなっている場合

- `normalize` や `auto level` が効かない場合
- `gamma` をチェック
- スライダーの値を下げていく

## TODO

- [濃いトーン内の裏写り](https://www.gimp-forum.net/Thread-Make-a-scan-document-look-flat-remove-shadows#:~:text=Gimp%20version%3A%202.10-,%235,-08%2D25%2D2020)
- モアレ消し （http://www.fmwconcepts.com/imagemagick/notch/index.php ）
- level (to thicken black)

```
 -level 10,100%

 # 10% = (gimp:level:low-input / gimp:level:high-input) * 100
```

- contrast (to thicken black)

```
 -contrast-stretch 0.6%x0.6%

 # 0.6%x0.6% is magic number
```

- auto deskew

```
 -deskew 40% -gravity center -crop 100%x100%+0+0

 # 40% is magic number
```

- preprocess for compression (ML)
  - https://github.com/YannickStruempler/LearnedJPEG
  - https://github.com/spicysquidmedia/ai-image-preprocessor
- denoise for scanned image (ML)
  - https://github.com/faceplugin/CleanOCR


## Usage

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/52807817@N00/38266839241/in/datetaken-public/" title="imagemagickfilter"><img src="https://farm5.staticflickr.com/4554/38266839241_6edf78886f_z.jpg" width="640" height="328" alt="imagemagickfilter"></a>

パラメータは一番下のステータスバーに表示されるのでそれをコピペして `mogrify` するなりして下さい。

```shell
$ git clone https://github.com/umjammer/vavi-image-sandbox.git
$ cd vavi-image-sandbox
$ mvn -o -P magick test-compile exec:java -Dexec.args='"your_image.jpg"'
```

ファイル指定なしであとから DnD しても OK

```
$ mvn -o -P magick test-compile exec:java'
```

## Program

https://github.com/umjammer/vavi-image-sandbox/blob/master/src/test/java/ImageMagickFilter.java