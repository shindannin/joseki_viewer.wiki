更新履歴
* 2016/11/14 作成
* 2016/11/19 ダウンロードファイル名の変更。[開発者向けページ](https://github.com/shindannin/joseki_viewer/wiki/Siv3D-%E5%AE%9A%E8%B7%A1%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2-%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91)を追加。
* 2016/12/02 Ver 0.02に更新。
 * kif形式のファイルを読み込めるようにする。
 * 次の手を表す矢印と評価値を、将棋盤上に表示できるようにする。
 * 駒の移動範囲を表示する。
 * 様々なウィンドウの移動・サイズ変更可能にする。
 * 駒の合法手チェックをする（打ち不詰め以外）。
 * 右クリックで1手戻る。
 * 駒音等のサウンド追加する。
 * 削除機能を追加する。また、評価値だけを消去することで、再評価もできるようにする。
 * 「評価ソフトを開く」「オプションを開く」で失敗したり反映されなかったりする問題を修正。

# アプリケーション

**まだ開発中のバージョンです。合法手のチェック（駒がどこにでも動けてしまう）等、基本的な機能が抜けているので、ご注意ください！**

![](https://github.com/shindannin/joseki_viewer/blob/master/introduction.png)

## ダウンロード
zip圧縮しているので、解凍してください。
* [Version 0.02(2016/12/02) Windows 32ビット版](https://github.com/shindannin/joseki_viewer/raw/master/joseki_viewer.zip)
* [Version 0.02(2016/12/02) Windows 64ビット版](https://github.com/shindannin/joseki_viewer/raw/master/joseki_viewer_x64.zip)

## 動作環境
* Windows専用で、Windows 7 SP1 / 8 / 8.1 / 10以降に対応しています。 
* **Windows 7の方は、[DirectXエンドユーザー ランタイム](https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=35) をインストールしてください。**
* Siv3Dを使用してるので、[Siv3Dの動作環境](https://github.com/Siv3D/Reference-JP/wiki/%E5%8B%95%E4%BD%9C%E7%92%B0%E5%A2%83)に従います。
* 評価ソフトは、各自ダウンロードしてください。動作確認は主に平岡 拓也氏の[Apery](http://hiraokatakuya.github.io/apery/)で行いました。
* Windows 10でSmart Screenにより、保護されてしまう場合があります。無視して実行すれば動きますが、調査中です。

## 操作方法
* マウス左クリック：選択
* マウス右クリック：キャンセル。1手戻る
* マウス右クリック＋ドラッグ：右側の木のスクロール
* マウスホイール：右側の木の拡大縮小
* DELETEボタン：削除メニューを使えるようにする。
* キーボード：タグの文字入力

## 簡単な流れ
* まずは将棋盤を動かしてみます。マウスで駒を選択してクリック、普通の将棋ソフトと一緒です。
* 左上の「定跡ファイルの保存」で保存できます。
* 左下の小さいテキスト欄で、タグを入力できます。（注：左下の大きいテキストフィールドは、動作はしますが、操作性が悪いので、いったん消す予定です）
* 右上のチェックボックスで表示物のON OFF等ができます。
* 左上の「評価ソフトを開く」で、局面を評価します。評価は自動的に開始し、未評価の局面を順々に評価していきます。
* （詳細設定）もし評価ソフトの初期設定をしたい場合は
 * 以下のように、評価ソフトのパラメーターを羅列したテキストファイルを作ります。（ソフトにより異なります）
<pre>
`name Skill_Level value 20`
`name Slow_Mover value 100`
`name Threads value 1`
</pre>
 * 「オプションを開く」でそのテキストファイルを選択します。
 * その後「評価ソフトを開く」で評価ソフトを選択して起動します。

# ライセンス
* MITライセンスです。  https://ja.wikipedia.org/wiki/MIT_License
* ライブラリ Siv3Dを使っています。 http://play-siv3d.hateblo.jp/
* 絵素材のライセンスは、 pictures\ReadMe.txt をご覧ください。
* 音素材のライセンスは、 sounds\ReadMe.txt をご覧ください。
