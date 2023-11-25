## 確認方法
```
#ログイン
$mysql -u hogehoge -p -h localhost

#データベース一覧
show databases;
use hogedb;

#テーブル一覧
show tables;

#スキーマ表示
DESC hogetb;

#index表示
SHOW INDEX FROM hogetb;
```

## 確認結果
### データベース・テーブル
```
databases
+--------------------+
| Database           |
+--------------------+
| information_schema |
| isudns             |
| isupipe            |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
tables
+----------------------------+
| Tables_in_isupipe          |
+----------------------------+
| icons                      |
| livecomment_reports        |
| livecomments               |
| livestream_tags            |
| livestream_viewers_history |
| livestreams                |
| ng_words                   |
| reactions                  |
| reservation_slots          |
| tags                       |
| themes                     |
| users                      |
+----------------------------+
```
### icons
```
mysql> DESC icons;
+---------+----------+------+-----+---------+----------------+
| Field   | Type     | Null | Key | Default | Extra          |
+---------+----------+------+-----+---------+----------------+
| id      | bigint   | NO   | PRI | NULL    | auto_increment |
| user_id | bigint   | NO   |     | NULL    |                |
| image   | longblob | NO   |     | NULL    |                |
+---------+----------+------+-----+---------+----------------+
```
### livecomment_reports
```
mysql> DESC livecomment_reports;
+----------------+--------+------+-----+---------+----------------+
| Field          | Type   | Null | Key | Default | Extra          |
+----------------+--------+------+-----+---------+----------------+
| id             | bigint | NO   | PRI | NULL    | auto_increment |
| user_id        | bigint | NO   |     | NULL    |                |
| livestream_id  | bigint | NO   |     | NULL    |                |
| livecomment_id | bigint | NO   |     | NULL    |                |
| created_at     | bigint | NO   |     | NULL    |                |
+----------------+--------+------+-----+---------+----------------+
```
### livecomments;
```
mysql> DESC livecomments;
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | bigint       | NO   | PRI | NULL    | auto_increment |
| user_id       | bigint       | NO   |     | NULL    |                |
| livestream_id | bigint       | NO   |     | NULL    |                |
| comment       | varchar(255) | NO   |     | NULL    |                |
| tip           | bigint       | NO   |     | 0       |                |
| created_at    | bigint       | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+
```
### livestream_tags
```
DESC livestream_tags;
+---------------+--------+------+-----+---------+----------------+
| Field         | Type   | Null | Key | Default | Extra          |
+---------------+--------+------+-----+---------+----------------+
| id            | bigint | NO   | PRI | NULL    | auto_increment |
| livestream_id | bigint | NO   |     | NULL    |                |
| tag_id        | bigint | NO   |     | NULL    |                |
+---------------+--------+------+-----+---------+----------------+
```
### livestream_viewers_history
```
DESC livestream_viewers_history;
+---------------+--------+------+-----+---------+----------------+
| Field         | Type   | Null | Key | Default | Extra          |
+---------------+--------+------+-----+---------+----------------+
| id            | bigint | NO   | PRI | NULL    | auto_increment |
| user_id       | bigint | NO   |     | NULL    |                |
| livestream_id | bigint | NO   |     | NULL    |                |
| created_at    | bigint | NO   |     | NULL    |                |
+---------------+--------+------+-----+---------+----------------+
```
### livestreams
```
mysql> DESC livestreams;
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | bigint       | NO   | PRI | NULL    | auto_increment |
| user_id       | bigint       | NO   |     | NULL    |                |
| title         | varchar(255) | NO   |     | NULL    |                |
| description   | text         | NO   |     | NULL    |                |
| playlist_url  | varchar(255) | NO   |     | NULL    |                |
| thumbnail_url | varchar(255) | NO   |     | NULL    |                |
| start_at      | bigint       | NO   |     | NULL    |                |
| end_at        | bigint       | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+
```
### ng_words
```
mysql> DESC ng_words;
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | bigint       | NO   | PRI | NULL    | auto_increment |
| user_id       | bigint       | NO   |     | NULL    |                |
| livestream_id | bigint       | NO   |     | NULL    |                |
| word          | varchar(255) | NO   | MUL | NULL    |                |
| created_at    | bigint       | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+
```
### reactions
```
mysql> DESC reactions;
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | bigint       | NO   | PRI | NULL    | auto_increment |
| user_id       | bigint       | NO   |     | NULL    |                |
| livestream_id | bigint       | NO   |     | NULL    |                |
| emoji_name    | varchar(255) | NO   |     | NULL    |                |
| created_at    | bigint       | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+
```
### reservation_slots
```
mysql> DESC reservation_slots;
+----------+--------+------+-----+---------+----------------+
| Field    | Type   | Null | Key | Default | Extra          |
+----------+--------+------+-----+---------+----------------+
| id       | bigint | NO   | PRI | NULL    | auto_increment |
| slot     | bigint | NO   |     | NULL    |                |
| start_at | bigint | NO   |     | NULL    |                |
| end_at   | bigint | NO   |     | NULL    |                |
+----------+--------+------+-----+---------+----------------+
```
### tags
```
mysql> DESC tags;
+-------+--------------+------+-----+---------+----------------+
| Field | Type         | Null | Key | Default | Extra          |
+-------+--------------+------+-----+---------+----------------+
| id    | bigint       | NO   | PRI | NULL    | auto_increment |
| name  | varchar(255) | NO   | UNI | NULL    |                |
+-------+--------------+------+-----+---------+----------------+
```
### themes
```
mysql> DESC themes;
+-----------+------------+------+-----+---------+----------------+
| Field     | Type       | Null | Key | Default | Extra          |
+-----------+------------+------+-----+---------+----------------+
| id        | bigint     | NO   | PRI | NULL    | auto_increment |
| user_id   | bigint     | NO   |     | NULL    |                |
| dark_mode | tinyint(1) | NO   |     | NULL    |                |
+-----------+------------+------+-----+---------+----------------+
```
### users
```
mysql> DESC users;
+--------------+--------------+------+-----+---------+----------------+
| Field        | Type         | Null | Key | Default | Extra          |
+--------------+--------------+------+-----+---------+----------------+
| id           | bigint       | NO   | PRI | NULL    | auto_increment |
| name         | varchar(255) | NO   | UNI | NULL    |                |
| display_name | varchar(255) | NO   |     | NULL    |                |
| password     | varchar(255) | NO   |     | NULL    |                |
| description  | text         | NO   |     | NULL    |                |
+--------------+--------------+------+-----+---------+----------------+
```