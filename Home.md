## foundation
foundationは、IPUT-Kernelにアクセスできるダッシュボード形式のWEBアプリケーションである。

このプロジェクトは最もIPUT-Kernelの根本的な機能を扱うインターフェースであり、統一されたインターフェースの元ユーザーはそれぞれの権限に従ってアクセスできる要素が構成される。

## foundation-backend
foundationはReactによって開発されたフロントエンドと、REST APIを用いて情報を送受信する。

## Models
* [Class](Models#Class) - 英語クラスを除いたクラス
* [EnglishClass](Models#EnglishClass) - 英語クラス
* [Subject](Models#Subject) - 科目
* [Elevator](Models#Elevator) - エレベーター 止まる階層など
* [Floor](Models#Floor) - 階に存在する教室など
* [Post](Models#Post) - ユーザーの投稿
* Reviews - 授業へのレビュー、評価
* Room - ホールを含む教室
* Teacher - 教員
* Timeline - 一日の時間割 
* Week - 一週間の時間割
* Schedule - 時間割を含む予定
* User - 利用者の情報


## Flamework
* Node.js
* Express.js
* MongoDB