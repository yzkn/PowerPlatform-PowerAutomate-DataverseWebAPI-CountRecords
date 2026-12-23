# PowerPlatform-PowerAutomate-DataverseWebAPI-CountRecords

Power Automate クラウドフローで Dataverse テーブルのレコード数を取得する

---

## 数え方の選び方

| 数えたいもの | 方法 | 注意 |
| :--- | :--- | :--- |
| 5,000 件以下 (条件あり、なし) | Dataverse コネクタの `行を一覧にする` で取得し、`length()` で数える | 5,000 件を超えても 5,000 と返る |
| 5,000 件以下かどうかも知りたい | Web API の `$count=true` | 標準テーブルでは 5,000 が上限。超えたかどうかは `totalrecordcountlimitexceeded` で分かる |
| 50,000 件以下 (条件あり、なし) | Web API に FetchXML の集計 (`aggregate="true"`) を渡す | 集計の対象が 50,000 件を超えるとエラーになる。Dataverse コネクタの `行を一覧にする` では集計を使えない |
| 50,000 件を超える、または件数の見当がつかない | ページング Cookie で最後まで読む (子フロー `CountTableRecords`) | 5,000 件ごとに 1 回読むので、件数に比例して時間がかかる。数えている間の追加と削除は、結果に反映されないことがある |
| 条件なしの、おおよその件数 | Web API の `RetrieveTotalRecordCount` | 24 時間以内のスナップショットの件数なので、直前の追加や削除は含まれないことがある |

迷ったら `CountTableRecords` を使います。件数の上限で選び直す必要がなく、HTTP のコネクタも要りません。

制限の根拠は、次の公式ドキュメントです (2026 年 12 月に確認)。

- [行のカウント (Web API)](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query/count-rows)
- [行のカウント (FetchXML)](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/count-rows)
- [データの集計 (FetchXML)](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/aggregate-data)
- [行を一覧にする (Power Automate)](https://learn.microsoft.com/power-automate/dataverse/list-rows)

## ソリューション 1.1.0.0 の使い方

`Solutions/CountRecords_1_1_0_0.zip` をインポートします。インポートのときに、接続と環境変数を設定します。

| 環境変数 | 内容 | 既定値 |
| :--- | :--- | :--- |
| 失敗の通知先 (`ya_CountRecordsNotifyTo`) | フローの失敗を知らせるメールの宛先。`@` を含まない値なら送らない | `-` |
| 環境の URL (`ya_CountRecordsEnvironmentUrl`) | フロー `CountRecords` が Web API を呼び出す環境の URL。末尾の `/` は付けない | `https://yourorg.crm7.dynamics.com` |

接続は Microsoft Dataverse と Office 365 Outlook を使います。`HTTP with Microsoft Entra ID (事前承認)` は `CountRecords` だけが使います。

### 件数を数える (CountTableRecords)

ほかのフローから `子フローの実行` で呼び出します。呼び出すフローも、ソリューションの中に作ります。

| 入力 | 内容 | 例 |
| :--- | :--- | :--- |
| `EntitySetName` | エンティティ セット名 | `ya_members` |
| `LogicalName` | テーブルの論理名 | `ya_member` |
| `PrimaryKey` | 主キーの列の論理名 | `ya_memberid` |
| `Filter` (任意) | 数える行の条件。FetchXML の `<filter>` 要素 | `<filter><condition attribute="ya_e" operator="not-null"/></filter>` |
| `PageSize` (任意) | 1 ページの行数。空なら 5,000 | `5000` |

| 出力 | 内容 |
| :--- | :--- |
| `status` | `ok`: 最後まで数えた。`incomplete`: 繰り返しの上限 (2,000 ページか 1 時間) に達した。`error`: 失敗した |
| `count` | 件数。`status` が `ok` 以外なら、途中までの件数 |
| `pages` | 読んだページの数 |
| `seconds` | かかった秒数 |
| `message` | `ok` 以外のときの説明 |

失敗しても応答は返るので、呼び出す側では `status` が `ok` であることを確かめてから `count` を使います。

`Filter` の値は FetchXML にそのまま入ります。利用者が入力した文字を、確かめずに渡さないでください。

### 検証用の行を増やす (DataAugmentation)

1. フローを実行し、`追加する件数` (1 から 5,000 の整数) を入力します。
2. `実行する` を `いいえ` のままにすると、行は追加されません。実行履歴の `件数の確認` で、いまの件数と追加した後の件数を確かめます。
3. もう一度実行し、`実行する` を `はい` にすると、行が追加されます。

追加した行は、列 `ya_column01` の値が `追加分:` で始まります。元にする行が 1 件もないときは、行を追加せずに終わります。

検証が終わったら、追加した行を削除します。Power Platform 管理センターの一括削除で、テーブルと「`ya_column01` が `追加分:` で始まる」という条件を指定します。削除した行は元に戻せないので、実行する前に、条件に合う行をプレビューで確かめてください。

### 失敗したとき

フローが失敗すると、実行の履歴へのリンクを付けたメールを `失敗の通知先` に送り、実行を「失敗」として終わらせます。`DataAugmentation` の入力の誤りと、元にする行がないときは、メールを送らずに終わります。ページの読み取りに失敗したときは、繰り返しをその場で終えます。

---

## CountRecords

```
【Dataverseコネクタ／5000件以下】
	列を選択する：ya_memberid
	行のフィルター：createdon ne null

	length(outputs('Dataverseコネクタ／5000件以下_行を一覧にする')?['body/value'])



【Dataverseコネクタ／5000件超】5kから100k
	改ページ：オン
	しきい値：100000
	Fetch Xml クエリ：<fetch\n   page=\"@{variables('Dataverseコネクタ／5000件超 ページ番号')}\">   <entity name=\"ya_member\">\n    <attribute name=\"ya_memberid\"/>\n   </entity>\n</fetch>



【Dataverse Web API／5000件以下】
	GET https://yourorg.crm7.dynamics.com/api/data/v9.2/ya_members/?$select=ya_memberid&$count=true
	"Prefer" : "odata.include-annotations="Microsoft.Dynamics.CRM.totalrecordcount,Microsoft.Dynamics.CRM.totalrecordcountlimitexceeded""

	body('Dataverse_Web_API／5000件以下_JSONの解析')?['@odata.count']
	body('Dataverse_Web_API／5000件以下_JSONの解析')?['@Microsoft.Dynamics.CRM.totalrecordcount']
	body('Dataverse_Web_API／5000件以下_JSONの解析')?['@Microsoft.Dynamics.CRM.totalrecordcountlimitexceeded']



【Dataverse Web API／5000件超】5kから50k (集計の対象は50,000件まで)
	GET https://yourorg.crm7.dynamics.com/api/data/v9.2/ya_members/?fetchXml=@{encodeUriComponent('')}

	body('Dataverse_Web_API／5000件超_JSONの解析')?['value'][0]['count']



【Dataverse Unbound／5000件超】
	GET https://yourorg.crm7.dynamics.com/api/data/v9.2/RetrieveTotalRecordCount(EntityNames=["ya_member"])

	body('Dataverse_Unbound／5000件超_JSONの解析')?['EntityRecordCountCollection']?['Values']
```

## CountAllRecords_withPagingCookies

```
【行を一覧にする】
	<fetch page="@{variables('ページ番号')}" @{variables('ページングCookie')}>
	<entity name='ya_member'>
	<all-attributes/>
	</entity>
	</fetch>



【MoreRecordsの設定】
	@{if(empty(string(outputs('行を一覧にする')?['body']?['@Microsoft.Dynamics.CRM.morerecords'])), false, outputs('行を一覧にする')?['body']?['@Microsoft.Dynamics.CRM.morerecords'])}



【ページングCookieの設定】
	paging-cookie="@{if(
	empty(
		outputs('行を一覧にする')?['body']?['@Microsoft.Dynamics.CRM.fetchxmlpagingcookie']
	),
	'',
	replace(
		replace(
		replace(
			decodeUriComponent(
			decodeUriComponent(
				first(
				split(
					last(
					split(
						outputs('行を一覧にする')?['body']?['@Microsoft.Dynamics.CRM.fetchxmlpagingcookie'],
						'pagingcookie="'
					)
					),
					'" '
				)
				)
			)
			),
			'<',
			'&lt;'
		),
		'>',
		'&gt;'
		),
		'"',
		'&quot;'
	)
	)}"
```

## Solutions

- 1_0_0_0 CountRecordsのみ + CountAllRecords_withPagingCookiesフローパッケージ
- 1_0_1_0 CountAllRecords_withPagingCookiesを追加
- 1_0_2_0 CountAllRecords_withPagingCookiesのみ
- 1_1_0_0 1_0_1_0に、子フローCountTableRecords、環境変数、失敗の通知を追加。DataAugmentationは件数を入力する形に変更
- src 1_1_0_0を `pac solution unpack` の形で展開したもの

---

Copyright (c) 2024 YA-androidapp(https://github.com/yzkn) All rights reserved.
