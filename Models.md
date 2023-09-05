## Class
英語クラスを除いたクラス情報

### 学部 `department`
文字列

> IT<br>DE

### 専攻 `course`
文字列

> "AI戦略"<br>"IoTシステム"<br>"ゲームプロデュース"

### 学年 `classGrade`
数値

> 1<br>2<br>3<br>4

### クラスメイト `studentId`
クラスに所属している学生のObjectIdの配列

> [<br>"5349b4ddd2781d08c09890f4",<br>"5349b4ddd2781d08c09890f5",<br>...<br>]

### 時間割 `timeTableId`
クラスに対応する時間割のObjectId> IT<br>DE

***

## EnglishClass
英語クラス

### 学年 `classGrade`
数値

> 1<br>2<br>3<br>4

### クラスメイト `studentsId`
クラスに所属している学生のObjectIdの配列

> [<br>"5349b4ddd2781d08c09890f4",<br>"5349b4ddd2781d08c09890f5",<br>...<br>]

### 時間割 `timeTableId`
クラスに対応する時間割のObjectId
> IT<br>DE

***

## Subject
### 科目名 `subjectName`
> "英語コミュニケーションIa"<br>"画像・音声認識"<br>"デザインエンジニアリング概論"
入力必須

### 教員 `teachersId`
担当する教員のObjectIdの配列
> [<br>"5349b4ddd2781d08c09890f4",<br>"5349b4ddd2781d08c09890f5",<br>...<br>]

### レビュー `reviewsId`
授業に対応するレビューのObjectIdの配列
> [<br>"5349b4ddd2781d08c09890f4",<br>"5349b4ddd2781d08c09890f5",<br>...<br>]

### 学年 `grade`
> 1<br>2<br>3<br>4

### 授業回数 `count`
> 15<br>30<br>45

### 必修? `isRequire`
> True<br>False 

***
## Rooms
教室情報
### 部屋 `_id`
大学の部屋

> [<br>"645c3d4084beba073f25578a",<br>"645d583a9e3ef139f8e00383",<br>...<br>]

### 教室名 `roomName`
文字列

> "教室"<br>"Game Studio/Microsoft"<br>"Network Lab"<br>"Recording Studio"<br>...

### 教室番号 `roomNumber`
数値

> 371<br>322<br>355<br>357<br>...<br>

### ステータス `status`
文字列

> ""<br>""<br>...<br>

***