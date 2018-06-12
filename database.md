- 店テーブル

| key | type |
----|---- 
| 店ID | int |
| 店名 | str |
| ジャンル |  |
| 住所 | str |
| メニューテーブルID |  |
| 始業時間 | DATE |
| 終業時間 | DATE |
| 閉店 | boolean |
| (閉店日) | DATE |

- ジャンルテーブル  

| key | type |
----|---- 
| ジャンルテーブルID | int | 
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