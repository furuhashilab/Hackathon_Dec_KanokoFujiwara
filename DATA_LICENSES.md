# 外部データの利用条件 / Third-party data

このリポジトリの [LICENSE](LICENSE)（CC BY 4.0）は、制作者が書いたコードと文章にだけ適用されます。外部データには、それぞれの提供元の利用条件が適用されます。外部データは、このリポジトリの LICENSE ではなく、各提供元の条件に従って利用してください。

| データ | 提供元 | 利用条件 | このリポジトリでの扱い |
| --- | --- | --- | --- |
| 自然公園地域データ（A10）平成22年度（2010年度）版・埼玉県（**最終版で使用**） | 国土交通省 国土数値情報（[データページ](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-A10-2010.html)） | CC BY 4.0（一部制限）。データページでは岡山県のみ非商用とされています。[国土数値情報の利用規約](https://nlftp.mlit.go.jp/ksj/other/agreement.html) | 取得したままの ZIP を [`data/2010_final/`](data/2010_final/) に、変換後の `nature_parks_2010.geojson` をリポジトリ直下に掲載しています。出典表記は同フォルダの README にあります |
| 自然公園地域データ（A10）平成27年度（2015年度）版・埼玉県（**開発初期のみ使用**） | 国土交通省 国土数値情報（[データページ](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-A10-2015.html)） | CC BY 4.0（一部制限）。データページでは岡山県のみ非商用とされています | 開発過程の資料として [`data/2015_initial/`](data/2015_initial/) に掲載しています（取得したままの ZIP と、変換後の `nature_parks.geojson`）。最終版の地図では使っていません。出典表記は同フォルダの README にあります |
| 自然体験スポットの位置（`nature_spots.geojson` の座標） | OpenStreetMap contributors | [ODbL](https://www.openstreetmap.org/copyright)。表示：© OpenStreetMap contributors | 含めています |
| スポットの説明文 | 横瀬町観光協会、横瀬町、森側 MORIGAWA の公式情報 | 各サイトの利用条件 | 公式情報を参照して作成した説明文と、公式ページへのリンクを含めています |
| 背景地図（地理院タイル 標準地図） | 国土地理院 | [国土地理院コンテンツ利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html) | 含めていません（地図の表示時に国土地理院のサーバーから読み込み） |

2010年度版は、以前のデータページ（KsjTmplt-A10-v4_0.html）の「非商用」の表記をもとに掲載を保留していましたが、現行の利用条件を確認し直して掲載しました。経緯と根拠は [README](README.md#raw-データの掲載について) に書いています。

## nature_spots.geojson について

- 座標は OpenStreetMap 由来の値で、Mapcarta の掲載値と照合しています。各スポットの `coordinate_source`（OSM の要素）と `coordinate_reference`（Mapcarta）に出典を記録しています。
- 現地測量や公式座標による独立した検証はしていません。ピンは代表点の目安で、入口の位置ではない場合があります。
- このファイルを再利用する場合は、ODbL の条件（出典表示など）に従ってください。
