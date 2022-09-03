# Code4Lib JAPAN カンファレンス 2022 チュートリアル

## 発表スライド

https://docs.google.com/presentation/d/1BVckjxA0BFw2idWGAU6Rxv0UDC1suJnNW_yeTk1AOMU/edit?usp=sharing

## Jekyllのテンプレート

- https://github.com/topics/jekyll-theme
- https://jamstackthemes.dev/ssg/jekyll/

チュートリアルでは、github.comにリンクのあるテーマを選んでください。

## 資料CSVファイルのサンプル

以下のファイルを"books.csv"という名前でダウンロードし、適宜内容を変更した上で、ご自分のGitHub Pagesの`_data`フォルダにアップロードしてください。

https://docs.google.com/spreadsheets/d/14vDxRd1e0r1sm1iV5M3Hu0OiBXrY2Esa73QtWfwKjf0/edit?usp=sharing

## 新着図書の一覧表示

以下の行を、Webページのファイル（README.mdなど）の任意の場所に追加してください。

```
<div>
  <ul>
    <!-- _data フォルダの books.csv からデータを取り出す -->
    {% for book in site.data.books %}
      <li>
        <!-- books.csv の title 列を表示、 url 列をリンク先に設定 -->
        <p class="title"><a href="{{ book.url }}">{{ book.title }}</a></p>
      </li>
    {% endfor %}
  </ul>
</div>
```

## 新着図書の簡易検索

以下の行を、Webページのファイル（README.mdなど）の先頭に追加してください。[List.js](https://listjs.com/)を読み込んでいます。

```
<script src="https://cdn.jsdelivr.net/npm/tify@0.27.0/dist/tify.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/list.js/2.3.1/list.min.js"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/tify@0.27.0/dist/tify.css">
```

同様に以下の行を、同じファイルの末尾に追加してください。

```
<script>
var options = {
    valueNames: [ 'title' ]
};

var userList = new List('books', options);
</script>
```

「新着図書の一覧表示」で追加した行を、以下の内容で置き換えてください。

```
<div id="books">
  <input class="search" placeholder="検索" />
  <button class="sort" data-sort="title">
    タイトルで並べ替え
  </button>
  <ul class="list">
    <!-- _data フォルダの books.csv からデータを取り出す -->
    {% for book in site.data.books %}
      <li>
        <!-- books.csv の title 列、 url 列をリンク先に設定 -->
        <p class="title"><a href="{{ book.url }}">{{ book.title }}</a></p>
      </li>
    {% endfor %}
  </ul>
</div>
```