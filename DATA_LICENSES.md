# 外部データの利用条件 / Third-party data

このリポジトリの [LICENSE](LICENSE)（CC BY 4.0）は、制作者が書いたコードと文章にだけ適用されます。外部データには、それぞれの提供元の利用条件がそのまま適用されます。CC BY 4.0 で再ライセンスするものではありません。

| データ | 提供元 | このリポジトリでの扱い | 適用される条件 |
| --- | --- | --- | --- |
| 自然公園地域データ（A10）平成22年度（2010年度）版 | 国土交通省 国土数値情報 | **含めていません**（利用者が自分で取得・変換して地図に読み込む方式） | [国土数値情報の利用規約](https://nlftp.mlit.go.jp/ksj/other/agreement_02.html)（非商用利用、複製物の再配布に制限あり） |
| 自然体験スポットの位置（`nature_spots.geojson` の座標） | OpenStreetMap contributors | 含めています | [ODbL（Open Database License）](https://www.openstreetmap.org/copyright)。表示：© OpenStreetMap contributors |
| 背景地図（地理院タイル 標準地図） | 国土地理院 | 地図表示時に国土地理院のサーバーから読み込み（リポジトリには含めていません） | [国土地理院コンテンツ利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html) |
| スポットの説明文で参照した施設情報 | 横瀬町観光協会、横瀬町、森側 MORIGAWA | 公式ページへのリンクを掲載 | 各サイトの利用条件 |

## nature_spots.geojson について

- 座標は OpenStreetMap 由来の値で、Mapcarta の掲載値と照合しています。各スポットの `coordinate_source`（OSM の要素）と `coordinate_reference`（Mapcarta）に出典を記録しています。
- 現地測量や公式座標による独立した検証はしていません。ピンは代表点の目安で、入口の位置ではない場合があります。
- このファイルを再利用する場合は、ODbL の条件（出典表示など）に従ってください。
