- 店テーブル

| key | type |
----|---- 
| 店ID | int |
| 店名 | str |
| 住所 | str |
| 営業時間 | String（曜日カンマ区切り、timespanスラッシュ区切り、開始・終了間セミコロン区切り）|
| webページ | String（Nullable） |
| 閉店（後） | boolean |
| (閉店日)（後） | DATE |
| メニューテーブルID（未定） |  |
| タグ（未定） |  |

- タイムスパンテーブル

| key | type |
----|---- 
| 始業時間 | TIME |
| 終業時間 | TIME |


- タグテーブル(仮)

| key | type |
----|---- 
| タグルID | int | 
| 店ID | int | 
| ジャンル名 | str | 

- メニューテーブル  

| key | type |
----|---- 
| メニューテーブルID | int |
| 店ID | int |
| メニュー名 | str |
| 金額 | int |
| タグ | str*n |


- ユーザーテーブル  
細かいとこはtwitterAPIを確認してから

| key | type |
----|---- 
| ユーザーID | int |
|  |  |

- 口コミ  
こっちも後で詰めていく

| key | type |
----|---- 
| 口コミID | int |
| ユーザーID | int |
| 店ID | int |
| コメント内容 | str |