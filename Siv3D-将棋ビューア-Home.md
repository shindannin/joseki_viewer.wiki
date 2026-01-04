更新履歴
* 2016/11/14 作成
* 2016/11/19 ダウンロードファイル名の変更。[開発者向けページ](https://github.com/shindannin/joseki_viewer/wiki/Siv3D-%E5%AE%9A%E8%B7%A1%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2-%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91)を追加。
* 2016/12/02 Ver 0.02に更新。
* 2019/04/07 Ver 0.04に更新。（評価値グラフ・盤面反転の追加）
* 2019/04/12 Ver 0.05に更新。（詰み時のバグ修正・駒音の音量調整）
* 2019/04/20 Ver 0.06に更新。（主に表示物や設定の追加）
* 2020/03/15 Ver 0.07に更新。（フォルダ連続解析・UTFファイル対応・成りのバグ修正）
* 2026/01/04 Ver 0.08に更新。（複数候補表示・最善手の続きの指し手表示・ランダム初期盤面に対応・150手以上のグラフ表示切替・思考時間いっぱいまで思考・一部kifファイルが読めなかった問題を修正）
# アプリケーション
**まだ開発中のバージョンです。基本的な機能が抜けているので、ご注意ください！**

![画像](https://github.com/shindannin/joseki_viewer/blob/master/introduction.png)

## ダウンロード
以下をクリックしてダウンロードしたのち、zipファイルを解凍してください。
* [Version 0.08(2026/01/04) Windows 32ビット版](https://github.com/shindannin/joseki_viewer/raw/master/siv3d_shogi_viewer.zip)
* [Version 0.08(2026/01/04) Windows 64ビット版](https://github.com/shindannin/joseki_viewer/raw/master/siv3d_shogi_viewer_x64.zip)

## 動作環境
* Windows専用で、Windows 7 SP1 / 8 / 8.1 / 10 / 11以降に対応しています。 
* **Windows 7の方は、[DirectXエンドユーザー ランタイム](https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=35) をインストールしてください。**
* Siv3Dを使用してるので、[Siv3Dの動作環境](https://github.com/Siv3D/Reference-JP/wiki/%E5%8B%95%E4%BD%9C%E7%92%B0%E5%A2%83)に従います。
* 評価ソフトは、各自ダウンロードしてください。動作確認は主に平岡 拓也氏の[Apery](http://hiraokatakuya.github.io/apery/)で行いました。
* Windows 10でSmart Screenにより、保護されてしまう場合があります。無視して実行すれば動きますが、調査中です。

## 操作方法
* マウス左クリック：選択。駒を持つ・駒を打つ・木のノードを選択など。
* マウス右クリック：キャンセル。（将棋盤上で右クリックで）1手戻る。
* マウス左クリック＋ドラッグ：小ウィンドウを移動させる。
* マウス右クリック＋ドラッグ：右側の木のスクロール。
* マウスホイール：右側の木を拡大縮小。
* DELETEボタン：削除メニューを使えるようにする。
* キーボード：将棋盤上部のコメント入力。（カーソルは動かせません…）。
* 左カーソル：1手戻る
* 右カーソル：1手進む

## 簡単な流れ
* まずは駒を動かしてみます。マウスを動かし、左クリックで駒を選択。もう１度左クリックで移動場所決定。普通の将棋ソフトと一緒です。
* 左上の「ファイルの保存」で、保存できます。
* 左上の「評価ソフトを開く」で、局面を評価します。Apery等の評価ソフトのexeファイルを選択してください。評価は自動的に開始し、未評価の局面を順々に評価していきます。赤色が先手有利、青色が後手有利です。
* 右上のチェックボックスで、表示物のON OFF等ができます。
* 将棋盤上部のテキスト欄で、コメントを入力できます。
* （詳細設定）「オプションを開く」で、評価ソフトの初期設定を行えます。
 * 以下のように、評価ソフトのパラメーターを羅列したテキストファイルを作ります。（形式はソフトにより異なります）
<pre>
`name Skill_Level value 20`
`name Slow_Mover value 100`
`name Threads value 1`
</pre>
* 右下の評価値グラフをクリックすることでも、局面を選択することができます。

# ライセンス
* MITライセンスです。  https://ja.wikipedia.org/wiki/MIT_License
* ライブラリ Siv3Dを使っています。 http://play-siv3d.hateblo.jp/
* 絵素材のライセンスは、 pictures\ReadMe.txt をご覧ください。
* 音素材のライセンスは、 sounds\ReadMe.txt をご覧ください。
