# wordpress_template

## wordpressコーディング規約
* ベースは「twentynineteen」参照  
* インデントはタブ  
* 改行コードは「LF」 
* テーマ直下のファイルの冒頭には  
```  
<?php
/**
 * @package WordPress
 * @subpackage mc-fluoro-web
 * @Template Name: テンプレート名（固定ページ使用時のみ）  
 * @since 1.0
 * @version 1.0
 */
?>
```  
を記述  

## プラグイン一覧
├─plugin  
│  ├─advanced-custom-fields-pro　* カスタムフィールド生成  
│  ├─classic-editor * wp5系「Gutenberg」非表示  
│  ├─custom-post-type-permalinks　* パーマリンク拡張  
│  └─tinymce-advanced　* エディタ拡張  

## テーマファイル一覧
├─mc-fluoro-web  
│  ├─archive-news.php　* ニュース一覧  
│  ├─footer.php * フッダー用テンプレート  
│  ├─front-page.php　* トップページ用テンプレート  
│  ├─functions.php　* ※「lib」ディレクトリからインクルードする事。  
│  ├─header.php　* ヘッダー用テンプレート  
│  ├─index.php　* ※テーマ構成上置いてはいるが、トップページは「front-page.php」を使用  
│  ├─page-sds.php　* 固定ページ「SDS」用テンプレート  
│  ├─page.php　* 固定ページベーステンプレート  
│  ├─search.php　* ※検索結果用テンプレート  
│  ├─single-news.php　* ニュース詳細テンプレート  
│  ├─style.css　* ※テーマ定義用  
│  ├─lib * functions.php記述用  
│  │  ├─custom-news.php　* カスタム投稿「news」追加  
│  │  ├─custom-option.php　* 管理画面基本カスタマイズ系  
│  │  ├─custom-shortcode.php　* ショートコード構築  
│  ├─template-parts * 表示側インクルード用  
│  │  ├─post * ループ関連  
│  │  │  ├─loop-home-news.php * ニュース出力用  

### テーマファイル補足
* 固定ページを新規作成する際は、page.php（固定ページベーステンプレート）を使用する。  
`<div class="l-wrapper">`タグ内の`<div class="l-panNavi">`（パンくずの出力）  
を除いたソースを全てエディタへ張り付ける想定。パンくずは動的生成されます。  

* lib/custom-shortcode.phpにて記述している[pdflist]ショートコードについては、下記を出力  
 ```
<section id="sec04">
    <div class="l-underCnt u-bg--gray">
      <div class="l-wrap">
        <div class="c-secTtl04">
          <h3 class="c-secTtl04_ttl">関連資料ダウンロード<span>DOWNROAD</span></h3>
        </div>
        <div class="c-box c-box--bdr c-box--white">
          <ul class="l-linkNavi">
            <!-- 下記<li>動的出力開始 -->
            <li class="c-arwLink c-arwLink--lbl c-arwLink--catalog"><a href="#">ダウンロードする</a></li>
            <li class="c-arwLink c-arwLink--lbl c-arwLink--sds"><a href="#">ダウンロードする</a></li>
            <li class="c-arwLink c-arwLink--lbl c-arwLink--physical"><a href="#">ダウンロードする</a></li>
            <!-- 下記<li>動的出力終了 -->
          </ul>
        </div>
      </div>
    </div>
  </section>
```  

## css、js、imgについて
*ベースのソースはルート直下/assets/にて管理