# 財務3表ダッシュボード

有価証券報告書の数字から、日本の製薬会社の貸借対照表（B/S）・損益計算書（P/L）・キャッシュフロー計算書（C/F）を、会社ごと・年ごとに見比べるサイトです。集計はすべて閲覧者のブラウザ内で行います。

## 出典

[EDINET閲覧（提出）サイト](https://disclosure2.edinet-fsa.go.jp/)に掲載された各社の有価証券報告書の数値を、このサイトの作成者が抜き出して加工したものです（[公共データ利用規約 第1.0版（PDL1.0）](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0)）。金融庁や各社が作成したものではありません。

- 金額は百万円単位にし、年度は期首の年で揃えています。
- IFRS の会社の「営業利益」は、日本基準の会社と並べられるよう計算し直しており、会社の公表値とは違います。
- 正確な数値は、各社の有価証券報告書で確認してください。投資の助言を目的としたものではありません。

## データ

全社の数字は [finance-statements.csv](finance-statements.csv)（1社1年度1行、UTF-8）にあります。列の意味は [finance-statements-columns.txt](finance-statements-columns.txt) を見てください。使うときは、上の出典と、加工したデータであることを書き添えてください。

## 使用しているソフトウェア

[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt) に一覧とライセンス文があります。
