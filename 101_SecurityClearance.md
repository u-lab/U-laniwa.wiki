U-laniwaでは権限ごとに行える操作・閲覧できるデータを制限しています。

U-laniwaではこれをSecurityClearanceとして取り扱っています。

# 概要

| レベル | 該当役職スラッグ    | 該当役職名     | id |  緩和される権限 | 
| ------ | ------------------- | -------------- | ------ | ------ | 
| level0 | noLogin             | 役職なし       | 0番台  | 公式用途のみ閲覧可能  | 
| level1 | outside             | 外部           | 10番台 | ユーザー情報を制限付きで閲覧可能 | 
| level2 | graduates           | 仮入部         | 20番台 | ユーザー情報を制限付きで閲覧可能、プロジェクト参加可能 | 
| level3 | temporaryEntrance   | OB・OG         | 30番台 | ユーザー情報をフルで閲覧可能 | 
| level4 | mainEntrance        | 本入部         | 40番台 | プロジェクト作成可能、仮入部ユーザーの招待可能 |
| level5 | management          | 運営           | 50番台 | 任意の仮入部ユーザーを本入部ユーザーへ昇格させることが可能 |
| level6 | systemAdministrator | システム管理者 | 60番台 | 任意のユーザー権限の変更が可能 |
| level7 | representative      | 代表           | 70番台 | 世代交代機能、ユーザー削除が可能 | 