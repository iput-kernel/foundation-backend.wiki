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
部屋情報

### 教室名 `roomName`
文字列

> "教室"<br>"Game Studio/Microsoft"<br>"Network Lab"<br>"Recording Studio"<br>...

### 教室番号 `roomNumber`
数値

> 371<br>322<br>355<br>357<br>...<br>

### ステータス `status`
文字列 rooms実体の属性以外で表される部屋状況情報
> ""<br>""<br>...<br>

***

## Elevator
エレベータ情報

### 色 `color`
文字列
> "red"<br>"blue"<br>"green"

### 停止階 `stops`
停止階の配列
> [<br>"27",<br>"4",<br>...<br>]

***

## Floor
階に存在する教室など

### 階数 `floor`
数値
> 27 <br> 28 <br> ...

### 教室 `roomsId`
教室のObjectIdの配列
> [<br>]

***

## Post
ユーザーの投稿

### UserId

### desc

### img

### likes

***