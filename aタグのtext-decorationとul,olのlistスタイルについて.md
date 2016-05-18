## リストスタイルのリセット

[typo/_basic.scss][1]の一番下に

```scss
//
//  リストスタイルのリセット
//  ------------------------------------------

ul,
ol {
    li {
        list-style: none;
    }
}
```

このようになっています。これで基本ページ全体のliタグが`list-style: none;`になります。一方、記事内はリストマークが表示されているのでここだけ限定的に表示しないといけません。
記事内は、.entry-content(#the-content)の中だけです。なので、

```scss
.entry-content {
    //  リストスタイルをオープンでnoneにしているので
    //  それを部分的に修復させる
    ul,ol {
        li {
            display: list-item;
            list-style: unset;
        }
    }
}
```
他のプロパティは非表示にしました。これで、後は各要素の
```css
なんちゃら {
  list-style: none;
}
```
は全てコメントアウトしています。そもそも.entry-content内しかリストマークを表示せず、他は非表示にしているわけですからその他大勢を最初から非表示にして部分的に表示した方が楽ということです。その些細な苦労さえ子テーマのカスタマイズで変更されるわけですけども。

プロパティの説明的には、liはおそらく想像ですが、その親となるulやolのlist-style-typeを継承しているのではなかろうかと思います。そこで一旦非表示した場合、再度display: list-style;でリスト構造を復活させ(もしかするとdisplay: blockとかになるのかも)、更にlist-styleをunsertします。これは、inherit(継承)できる場合は継承してそうでない場合はinitial(初期化)するものだったと思います。

当初ulに対して、list-style-typeをnoneにしていましたが、こうするとliが継承できる参照先がなくなるのでリセットしたリストマークを復活できなかったというわけです。ということで、liに対してこのようなセットを行うことで、ムダなlist-tyle: none;を消去することができます。

## aタグのtext-decorationのリセット

[typo/_anchor.scss][2]の一番最初でリセットしてます。
方法的には、
```css
a {
  text-decoration: none;
}
```
これだけです。オープンなaタグでまず全体をアンダーライン非表示にしておき、必要な所で、`text-decoration: underline;`を入れることでアンダーラインを出します。例えば.entry-contnet内や、.post-metaのリンク、トップのリストの記事を読むなどの部分で、`text-decoration: underline;`が入っています。
ul,ol等のリスト構造を持つものと違って、aはどこでも任意にこれらを設定することができます。よって継承とかそういうのは関係ないのでわかりやすいかと。

ほとんどのリンクで`text-decoration: none;`が利用されることを考えてみると、予め全体を非表示にしておいて、必要な所だけ表示させる方が圧倒的に楽です。

## その他の変更点

[typo/_basic.scss][3]で、いきなり*(ユニバーサルセレクタ)にて、`box-sizing: border-box;`を入れてます。これにより一部幅が見た目に狭まったりしていますが、基本的には、width,heightのサイズを基準と考えると、`box-sizing: border-box;`を入れた後のサイズが正しいサイズです。
Simplicityでは、これらは必要箇所に入っていましたが、多くの箇所でボーダーが入るということ、またcalc等の計算で算出する場合に、(`box-sizing: content-box`では)ボーダーで外に広がることで、widthやheightの値がおかしくなります。検証はしていませんが、以前facebookのイイねだったか.articleの下の方に表示されるもので、「折り返しが発生する等」をどなたかのフォーラムのトピックで報告したような記憶がありますが、これらはおそらくこれが原因ではないかと。

*の利用は控えるべきであると世間では言われていますが、それは嘘です。多用は控えるべきだという意味として捉えるほうが賢明かと思います。そうでなくては、`box-sizing: content-box`のように外に広がるもので正しく計算できるはずが無いというのが理由の一つです。

### float要素で高さが必要になるものについて


[1]:https://github.com/hidekichi/simplicity-1/blob/master/scss/typo/_basic.scss#L54
[2]:https://github.com/hidekichi/simplicity-1/blob/master/scss/typo/_anchor.scss
[3]:https://github.com/hidekichi/simplicity-1/blob/master/scss/typo/_basic.scss