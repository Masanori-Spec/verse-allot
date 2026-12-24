# VerseAllot｜1枚の原文から、2人分の詩を切り出す

[配布ZIPをダウンロード](./VerseAllot-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 日本語の切り取り見本（配布ZIP内: `examples/lantern/cut-sheet.pdf`） · 英語の見本（配布ZIP内: `examples/lookout/cut-sheet.pdf`） · 計算と検証（配布ZIP内: `docs/model.md`）

紙を切り貼りして、2人で交互に朗読する詩を作るための作業票です。2人の読みたい言葉と元になる紙面を指定すると、同じ単語の位置を取り合わず、どちらも原文の順に読める割り振りを探します。隣り合う言葉はつながった帯として残し、必要な紙片の数が最少の案を印刷できます。

たとえば、原文が「we keep watch we return」で、Aは「we return」、Bは「we keep watch」と読みたいとします。Aに最初の we を渡すとBが作れません。Aに後ろの we を渡せば、B用の「we keep watch」とA用の「we return」の**2片だけ**で両方ができます。

## まず使ってみる

日本語・英語のPDF見本はそのまま印刷できます。色付きの枠に沿って紙片を分け、A・Bそれぞれで印字された番号の小さい順に並べます。印刷は各見本1枚。原文を2枚複製する必要はありません。

自分の詩に替えるときはZIPを展開し、このフォルダーで実行します。Python 3.8以降、追加パッケージ不要。Windowsは python3 の代わりに py -3。

    python3 verseallot.py examples/lantern.json --out my-poems
    python3 verseallot.py examples/order-conflict.json --out my-check
    python3 -m unittest discover -s tests -v

出力先は新しいフォルダー名を使います。examples/lantern.json の lines に、原文を行ごと・使いたい言葉の単位ごとに区切って入力します。日本語を自動で分かち書きしません。「明ける」と「明け」は別の言葉です。句読点や大小文字もそのまま比較します。各 voices の name と words に2人の名前（役名）と希望の語順を入れてください。手元の自作の文、または利用条件を確認した素材でお使いください。

## 結果

- cut-sheet.svg：印刷用の紙面。Aは緑、Bは赤で、色がなくてもA/Bと番号で区別できます。枠の中の隣り合う語は分けません。元の文章の改行は保ちますが、元PDFや本の組版・座標は再現しません
- strips.csv：各紙片の元の行番号、最初と最後の語番号。すべて1始まり
- reading.txt：割り当てた語を声別に並べた照合用テキスト。語の境を空白で示します
- allocation.json：各語の位置、所有者、最少紙片数と、その最少数を達成する割り当ての総数。複数案があれば代表1案を印刷します

両立しないときは無理な切り取り表を作らず、2人が同時に読める出だしの長さを示します。たとえば「returns light light returns」から、2人とも「light returns」を取ることはできません。使える語の総数は足りていますが、両方の light より後にある returns が1個しかないため、到達点は「Aが1語・Bが2語」または「Aが2語・Bが1語」です。

詩の生成や文章の品質評価は行いません。横書き・行の上から下・各行の左から右の語順が前提です。最少化するのは紙片の数で、はさみを動かす回数や切断距離ではありません。印刷・切り取りの実地試験は未実施です。MITライセンス。
