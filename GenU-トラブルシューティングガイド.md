# GenU のサポート状況

> [!IMPORTANT]
>* **GenU 自体の技術サポートはございません。**
>* 一方、GenU を構成している AWS サービスに起因する事象について、後述の AWS サポートの [技術サポート](https://aws.amazon.com/jp/premiumsupport/) にお問い合わせいただけます。

## AWS サポートの技術サポート

AWS サポートの技術サポートとは、経験豊富な技術サポートエンジニアによる、1対1の迅速なレスポンスを特徴とするサポートサービスです。お客様がインフラストラクチャを AWS クラウドで運用する上での技術的な問題に関するサポートや追加のガイダンスを提供します。

> [!Note]
>※ 技術サポートのご利用には**GenU リソースを所有する**アカウント側で [AWS サポートプラン](https://aws.amazon.com/jp/premiumsupport/plans/) のご契約が必要です。


## 技術サポート範囲

### **AWS サービス起因の事象**

GenU を構成している AWS サービスに起因する事象については、技術サポートにて調査いたします。


### **GenU 起因の事象**

GenU に起因する事象（スクリプト等）については、GenU の GitHub Issue を作成ください。


### **技術サポート対象外**

AWS サポートでは [コード開発やカスタムソフトウェアのデバッグ](https://aws.amazon.com/jp/premiumsupport/faqs/) 等は含まれておりません。例えば、以下の内容は含まれません。
> [!Note]
>* GenU が提供する機能のカスタマイズ
>* お客様側でカスタマイズされた GenU 機能のデバッグ

### **事象の切り分け**

発生している事象が AWS サービス側か GenU 側かを判断できない場合は、技術サポートにて事象の切り分けにご協力いたします。ただし、最終的に GenU 側の事象と判明した場合は、最大限のお手伝いをいたしますが、ベストエフォート型のサービスとなります。

## GenU の機能要望

GenU の機能に関する要望は、GitHub Issue を作成ください。

&nbsp;

# GenU の AWS サービスに関するよくあるトラブルシューティング

## Amazon Bedrock

### **Amazon Bedrock のクォータによりスロットリングエラーが発生**

**問題概要**

GenU のチャットで特定の基盤モデルを使用した際に、以下のようなエラーが断続的に発生します。


**エラーメッセージ**
```
* The server is currently experiencing high access. Please try again later.
* ThrottlingException: Too many requests, please wait before trying again.
* ただいまアクセスが集中しているため時間をおいて試してみてください。
```


**原因の特定方法**

GenU では ThrottlingException または ServiceQuotaExceededException 発生時に上記のエラーメッセージを返却するよう[実装](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/lambda/utils/bedrockApi.ts#L160)されています。

まずは、Amazon CloudWatch メトリクスで「期間: 1 分」かつ「統計: 合計」における、ご利用の基盤モデルの [InvocationThrottles](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/monitoring.html) が記録されているかどうかをご確認ください。

Amazon Bedrock では、基盤モデルに対する以下のクォータのいずれかに抵触するとスロットリングが発生いたします。

* 「1 分間あたりのリクエスト数」
* 「1 分間あたりの入出力トークン数」
* 「1 日あたりの入出力トークン数」

「1 分間あたりのリクエスト数」「1 分間あたりの入出力トークン数」のいずれかに抵触するケースが多いため、2 つを判断する手順を紹介します。

AWS マネジメントコンソールの「Service Quotas」で Amazon Bedrock を選択し、ご利用の基盤モデルの現在の requests per minute と tokens per minute の文字列が含まれるクォータの「適用されたアカウントレベルのクォータ値」を確認ください。(基盤モデルやリージョンによって、オンデマンドモードやクロスリージョンモード等のクォータが別れている場合があるので、ご注意ください。)

Amazon CloudWatch メトリクスで「期間: 1 分」かつ「統計: 合計」における、ご利用の基盤モデルの [Invocations](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/monitoring.html)、“[InputTokenCount](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/monitoring.html) + [OutputTokenCount](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/monitoring.html)” を確認し、それぞれの値が現在の requests per minute と tokens per minute のクォータの「適用されたアカウントレベルのクォータ値」を超過しているかどうかをご確認ください。


**解決方法**

ご利用の基盤モデルでスロットリングが発生している原因のクォータが特定でき、AWS マネジメントコンソールの「Service Quotas」の Amazon Bedrock で当該のクォータの上限緩和が可能であれば、カスタマーサポートへ上限緩和リクエストを提出ください。

> [!Note]
>※ 上限緩和リクエストは、緩和を保証するものではなく、上限緩和の可否に長らくお時間を頂戴する場合がございます。

引き続き原因を特定できない場合は、技術サポートへ以下の情報をもとにお問い合わせください。

* Amazon Bedrock の基盤モデル ID
* 基盤モデルのリクエスト日時 (日本時間)
* 基盤モデルのリクエストリージョン名

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### チャットでご利用の基盤モデルにおける推論時のレスポンスの揺らぎ

**問題概要**

チャット機能等で、同一モデル、同一ユーザプロンプト、同一システムプロンプトの条件下でも基盤モデルが異なるレスポンスを返す場合があり、可能な限り同様のレスポンスを返すようにしたいです。


**原因**

基盤モデルの[推論パラメータ](http:// https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/inference-parameters.html) (Temperature、TopK、TopP など) の影響を受けている可能性が挙げられます。特に Temperature の推論パラメータは、レスポンスのランダム性を担っています。


**解決方法**

まずは、基盤モデルの Temperature の推論パラメータを小さい値に設定することをお試しください。ただし、例え `temperature=0.0` と設定してもレスポンスが完全に同一になることを保証するものではなく、確率として同一の結果が得られやすい点をご理解ください。

&nbsp;

### **RAG チャット (Knowledge Base) で Amazon Bedrock へのプロンプト内容を確認したい**

**問題概要**

RAG チャット機能を用いて構築した RAG システムでレスポンス精度が想定よりも低いためボトルネックの特定において、実際に Amazon Bedrock への入出力プロンプトの内容を確認したいです。


**解決方法**

[Amazon Bedrock のモデル呼び出しのログ記録](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/model-invocation-logging.html)を有効化することで、基盤モデルに実際に渡されたプロンプト内容や出力結果、使用モデル、トークン数等の情報を確認できます。この機能は RAG システムの動作分析に有用です。

&nbsp;

### **RAG チャット (Knowledge Base) で Amazon Bedrock ナレッジベースの同期ジョブが失敗する原因特定**

**問題概要**

RAG チャット機能で使用している Amazon Bedrock ナレッジベースのデータソースにおいて、Amazon S3 バケットに格納したファイルの同期ジョブが失敗する問題が発生しました。同期結果では特定のファイルのみが失敗しています。失敗した原因を特定する方法を知りたいです。


**エラーメッセージ**
```
The server encountered an internal error while processing the request.
```

**原因の特定方法**

[Amazon Bedrock ナレッジベースのログ記録](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/knowledge-bases-logging.html)を有効化後、再度同期ジョブを実行することで、当該ログにて同期ジョブ失敗時の詳細理由を特定できる場合があります。

当該ログでも同期ジョブ失敗時の詳細理由を特定できない場合は、技術サポートへ以下の情報をもとにお問い合わせください。

* Amazon Bedrock ナレッジベースのログ記録のログの全文
* Amazon Bedrock ナレッジベース ID とデータソース ID
* 同期ジョブに失敗したファイルの一例 (機密情報が含まれる場合は適宜マスク)

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### **RAG チャット (Knowledge Base) で Amazon Bedrock ナレッジベースの削除時にエラーが発生**

**問題概要**

RAG チャット機能で使用していた Amazon Bedrock ナレッジベースを削除する際に以下のエラーが発生します。


**エラーメッセージ**
```
Unable to delete data from vector store for data source with ID <データソース ID>. Check your vector store configurations and permissions and retry your request. If the issue persists, consider updating the dataDeletionPolicy of the data source to RETAIN and retry your request.
```

**原因**

Amazon Bedrock ナレッジベースのデータソースにおける、データ削除ポリシーが `Delete` に設定されており、例えば以下のようなケースで、Amazon Bedrock ナレッジベースの削除を試みると当該エラーメッセージが発生いたします。

* Amazon Bedrock ナレッジベースのベクトルストアを先に削除してしまった場合
* Amazon Bedrock ナレッジベースの IAM ロールに、ベクトルストアに保存されているデータを削除する権限が不足している場合

**解決方法**

Amazon Bedrock ナレッジベースのデータソースにおける、データ削除ポリシーを `Delete` から `Retain` へ変更後、Amazon Bedrock ナレッジベースの削除を試みてください。

当該の解決方法でも引き続きエラーは発生する場合は、技術サポートへ以下の情報をもとにお問い合わせください。

* Amazon Bedrock ナレッジベース ID とデータソース ID
* データ削除ポリシーを `Delete` から `Retain` へ変更を試みた日時 (日本時間)

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

AWS re:Post「[Amazon Bedrock で発生する「Failed to delete knowledge base」エラーの解決方法方法を教えてください。](https://repost.aws/ja/knowledge-center/bedrock-delete-knowledge-base-error)」も適宜ご覧ください。

&nbsp;

### Agent チャットにて複数のファイルを添付すると `ValidationException` エラーが発生

**問題概要**

Agent チャット機能で、複数ファイルを添付し Agent を実行すると `ValidationException` エラーが発生します。


**エラーメッセージ**
```
An error occurred. Please report the following error to the administrator. ValidationException: The model returned the following errors: Input is too long for requested model.
```

**原因**

Agent チャットでご利用の基盤モデルのコンテキスト長を超過したため当該エラーが発生している可能性があります。
Agent では、オーケストレーション時に会話履歴をもとに幾度か基盤モデルを実行するため、Agent で設定の基盤モデルのコンテキスト長を超過する場合があります。


**解決方法**

添付のファイルに含まれるトークン数の削減や、添付のファイル自体の削減、より長いコンテキスト長をサポートする基盤モデルの採用をご検討ください。例えば Amazon Nova Premier では、[100 万トークンのコンテキスト長がサポート](https://docs.aws.amazon.com/ja_jp/nova/latest/userguide/prompting-long-context.html)されております。

&nbsp;

### Amazon Kendra と Amazon Bedrock ナレッジベースを利用した生成 AI チャットボットの料金比較

**問題概要**

現在 Amazon Kendra を利用した生成 AI チャットボットを運用中ですが、コスト面で課題を抱えており、Amazon Bedrock ナレッジベースでのコスト削減を検討中です。そのため、それぞれの月額合計料金の目安を知りたいです。


**解決方法**

生成 AI チャットボットにおいて、Amazon Kendra を使用した GenU、Amazon Bedrock ナレッジベースを使用した GenU の月額合計料金の目安が下記資料に記載されておりますので、ご参照ください。

* [社内知識を活用した生成 AI チャットボットを構築したい](https://aws.amazon.com/jp/cdp/ai-chatapp/)
* [社内知識を活用した生成 AI チャットボットを構築したい (Knowledge Bases 版)](https://aws.amazon.com/jp/cdp/genai-chat-app/)

&nbsp;

## Amazon Kendra

### RAG チャット (Amazon Kendra) のインデックスを Basic Developer Edition から Basic Enterprise Edition にアップグレードする方法

**問題概要**

Amazon Kendra の Basic Developer Edition で登録ドキュメント数の上限を超えてしまい、Basic Enterprise Edition にアップグレードしたいですが方法が分かりません。


**解決方法**

Amazon Kendra では、既存のインデックスを異なる Edition に直接変更することができません。Basic Developer Edition で作成されたインデックスを Basic Enterprise Edition に変更するには、新しくインデックスを作成し直す必要があります。 

既存の AWS CloudFormation スタックを削除した後、[rag.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/ab083c504c69bae934eba5fb7f8cab33c5bb75ce/packages/cdk/lib/construct/rag.ts#L202) でエディションを `ENTERPRISE_EDITION` に指定して改めてデプロイを実行することで解決できます。この方法により、Amazon Kendra インデックスとデータソースが一貫性を保った状態で新規作成されます。ただし、元の Kendra インデックスのデータは削除されるためご注意ください。

&nbsp;

### RAG チャット (Amazon Kendra) で Amazon Kendra の同期ジョブが失敗する原因特定

**問題概要**

RAG チャット (Amazon Kendra) のデータソースにおいて、同期ジョブが Failed ステータスになりました。失敗した原因を特定する方法を知りたいです。


**原因の特定方法**

同期ジョブが失敗した際の[実行ログ](https://docs.aws.amazon.com/ja_jp/kendra/latest/dg/cloudwatch-logs.html)を確認することで、同期ジョブ失敗時の詳細理由を特定できる場合があります。実行ログの確認には、以下の手順を実施ください。

1. AWS マネジメントコンソールにログイン
2. Kendra コンソールにアクセス
3. 左メニューから [Indexes] を選択し、対象のインデックスをクリック
4. 左メニューから [Data sources] を選択し、同期を実行した対象のデータソースをクリック
5. [Sync history] タブを選択し、一覧にある最新の同期の [View report] リンクをクリック
6. CloudWatch Logs Insight で [クエリの実行] ボタンをクリックしてログを表示

当該ログでも同期ジョブ失敗時の詳細理由を特定できない場合は、技術サポートへ以下の情報をもとにお問い合わせください。

* AWS CLI の [describe-index](https://docs.aws.amazon.com/cli/latest/reference/kendra/describe-index.html) コマンド実行結果の全文
* AWS CLI の [describe-data-source](https://docs.aws.amazon.com/cli/latest/reference/kendra/describe-data-source.html) コマンド実行結果の全文
* AWS CLI の [list-data-source-sync-jobs](https://docs.aws.amazon.com/cli/latest/reference/kendra/list-data-source-sync-jobs.html) コマンド実行結果の全文
* [実行ログ](https://docs.aws.amazon.com/ja_jp/kendra/latest/dg/cloudwatch-logs.html)の全文

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### GenU の Amazon Kendra データソースの同期ジョブを中断すると、`Syncing - indexing` ステータスが継続

**問題概要**

Amazon Kendra の Web Crawler コネクタ v2 データソースの同期ジョブを実行中に「Stop sync」を実行したところ、データソースのステータスが `Syncing - indexing` のまま長時間変更されず、再度同期ジョブを実行することができなくなりました。


**解決方法**

`Stop sync` 実行後、データソースのステータスが `Syncing - indexing` から `Active` に戻るまでに数時間かかる場合がございます。

最大 24 時間お待ちいただき、それ以上経過しても引き続きステータスが変更されない場合は、技術サポートへ以下の情報をもとにお問い合わせください。

* AWS CLI の [describe-index](https://docs.aws.amazon.com/cli/latest/reference/kendra/describe-index.html) コマンド実行結果の全文
* AWS CLI の [describe-data-source](https://docs.aws.amazon.com/cli/latest/reference/kendra/describe-data-source.html) コマンド実行結果の全文
* AWS CLI の [list-data-source-sync-jobs](https://docs.aws.amazon.com/cli/latest/reference/kendra/list-data-source-sync-jobs.html) コマンド実行結果の全文
* [実行ログ](https://docs.aws.amazon.com/ja_jp/kendra/latest/dg/cloudwatch-logs.html)の全文

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### Amazon Kendra の新規インデックスにて AWS IAM ロールの権限不足によるデータソース同期ジョブでエラーが発生

**問題概要**

RAG チャット (Amazon Kendra) のデプロイ後、検索対象を増やすために Amazon Kendra インデックスを追加で作成しました。しかしながら、データソースの同期時に以下の権限不足のエラーが発生しています。原因の対処方法について教えてください。


**エラーメッセージの一例**
```
Access denied when calling AWS Kendra BatchPutDocument API. Please check your data source IAM role: 
arn:aws:iam::[AWS アカウント ID]:role/service-role/[AWS IAM ロール名]
```

**原因**

データソース作成時に指定した実行ロールに、Amazon Kendra アクション権限や Amazon S3 などのデータソースに対する適切なアクション権限を許可したポリシーが付与されていない可能性が挙げられます。


**原因の特定方法**

データソース作成時に指定した実行ロールにアタッチされている IAM ポリシーの権限許可をご確認ください。実行ロールは、Kendra コンソールのデータソース詳細画面、もしくは以下の AWS CLI コマンドを実行することでご確認いただけます。
```
aws kendra describe-data-source --index-id [インデックス ID] --id [データソース ID] --region [リージョン名]
```
当該エラーメッセージ例の場合、Amazon Kendra の BatchPutDocument API を実行する権限が不足しているため、当該 API の権限許可を実行ロールの IAM ポリシーに付与いただく必要があります。

なお、以下の手順を実施いただくことで 必要な権限許可を設定した IAM ポリシーおよび IAM ロールを Amazon Kendra 側で自動で作成することが可能です。

1. Amazon Kendra コンソールにアクセス
2. 左メニューにある [Indexes] を選択し、一覧から対象のインデックスをクリック
3. 左メニューにある [Data sources] を選択し、一覧から対象のデータソースをクリック
4. 右上の [Actions] > [Edit] を選択
5. 「Step 2 Define access and security」 の [IAM role] 設定にて [Create a new role (Recommended)] を選択
6. [Role name] を指定し、設定を更新

&nbsp;

### GenU アプリケーションのバージョンを 「v3」 以降にアップグレード後 Amazon Kendra の検索機能が利用できなくなった

**問題概要**

GenU アプリケーションを「v3」 以降のバージョンにアップグレードした際、以前利用していた Amazon Kendra の検索機能が使えなくなりました。Amazon Kendra の検索機能が利用できなくなった原因を教えてください。


**原因**

「Amazon Kendra 検索」機能は、[利用頻度が低いことを理由に](https://github.com/aws-samples/generative-ai-use-cases/issues/811)バージョン [v3 で削除されました](https://github.com/aws-samples/generative-ai-use-cases/releases/tag/v3.0.0)。

これは破壊的変更として実装されており、v2 から v3 以降のバージョンへのアップグレード時に自動的に機能が利用できなくなります。Amazon Kendra のサービスの提供は継続していますが、GenU アプリケーション内での検索画面の提供は終了しました。


**解決方法**

Amazon Kendra のインデックス自体が残っている状態であれば、GenU アプリケーションを v2 に戻すことで Amazon Kendra 検索機能を再度利用できます。

&nbsp;

## AWS Cloud Development Kit (以降、AWS CDK)

### bootstrap 作業時に CDKToolkit スタックの StagingBucket リソースでエラーが発生

**問題概要**

bootstrap 作業時に CDKToolkit スタックの StagingBucket リソース（リソースタイプ: `AWS::S3::Bucket`）で以下のエラーが発生します。


**エラーメッセージ**
```
Resource handler returned message: "cdk-hnb659fds-assets-[アカウントID]-[リージョン] already exists (Service: S3, Status Code: 0, Request ID: null)"
```

**原因**

bootstrap 作業で作成される CDKToolkit スタックの StagingBucket リソース (Amazon S3 バケット) は、スタック削除時に実際の Amazon S3 バケットは残ります。
CDKToolkit スタックを削除したものの、過去の Amazon S3 バケットが存在する場合、再度 bootstrap 作業する際に同名のバケットが作成できず当該エラーが発生します。


**解決方法**

`cdk-hnb659fds-assets-[アカウントID]-[リージョン]` の Amazon S3 バケットを削除した後、再度 bootstrap 作業を実施してください。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### 設定変更による、異なるリージョンの残存スタックの削除方法

**問題概要**

CloudFrontWafStack や ApplicationInferenceProfileStack 等の、異なるリージョンにスタックを作成する [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) の設定でデプロイし、当該設定を無効後に再度デプロイを行うと、異なるリージョンにスタックが残った状態となります。


**原因**

残存スタックが不要となる [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) への変更を行った場合、AWS CDK コマンドではスタックの削除は行われません。


**解決方法**

手動でのスタック削除が必要なため、以下の手順を実施します。

1. デプロイ対象スタックを確認する下記コマンドを実行し、不要の残存スタックがデプロイ対象ではないことを確認します。
```
npm -w packages/cdk run cdk list
```
2. 残存スタックがデプロイ対象でない場合は、AWS マネジメントコンソール等でスタックを削除します。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### GenU のバージョンアップ時に CloudFrontWafStack スタックの ExportsWriter リソースでエラーが発生

**問題概要**

GenU のバージョンアップ時に CloudFrontWafStack スタックの ExportsWriter リソース（リソースタイプ: `Custom::CrossRegionExportWriter`）で以下のエラーが発生します。


**エラーメッセージ**
```
Received response status [FAILED] from custom resource. Message returned: Error: Some exports have changed! /cdk/exports/GenerativeAiUseCasesStack/CloudFrontWafStackuseast1FnGetAttWebAclCloudFrontWafStackWebAclWebAclCloudFrontWafStackAC643995Arn68A112D4
```
※ `/CloudFrontWafStack...` の文字列はお客様環境によって変わる可能性がございます。


**原因**

ExportsWriter リソースはこのスタックで作成したスタックのリソース情報を、異なるリージョンのスタックで参照させるためのカスタムリソースです。
例えば、 [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) の設定で AWS WAF リソースが変更された際に、`Custom::CrossRegionExportWriter` でスタック間の不整合を防ぐチェックが実行され当該エラーが発生します。


**解決方法**

AWS WAF を削除してから再作成する必要があるため、以下の手順を実施します。
1.  [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) で WAF 関連の設定を無効にします。

```
"allowedIpV4AddressRanges": null,
"allowedIpV6AddressRanges": null,
"allowedCountryCodes": null,
```

2. デプロイ対象のスタックを確認します。
```
npm -w packages/cdk run cdk list
```
3. **デプロイ対象に CloudFrontWafStack スタックが出力されない場合**
    1.  デプロイを実施します。
    2. AWS マネジメントコンソール等で CloudFrontWafStack スタックを削除します。

4. **デプロイ対象に CloudFrontWafStack スタックが出力された場合**
    1. GenerativeAiUseCasesStack スタックのみ次のコマンドでデプロイを実施します。`npm -w packages/cdk run cdk deploy -- --exclusively GenerativeAiUseCasesStack`
    2. デプロイを実施します。

5.  [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) で AWS WAF 関連の設定を元に戻し、再度デプロイを実施します。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### Amazon Bedrock 基盤モデルの削除時に ApplicationInferenceProfileStack スタックでエラーが発生

**問題概要**

GenU で利用可能な基盤モデルを削除するため、[cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) の `modelIds` にてモデル ID を削除してデプロイを実施したところ、ApplicationInferenceProfileStack[リージョン] スタックで以下のエラーが発生します。


**エラーメッセージ**

* `AWS::CloudFormation::Stack` リソースタイプの場合
```
Delete canceled. Cannot delete export ApplicationInferenceProfileStack[リージョン]:ExportsOutputFnGetAttApplicationInferenceProfileamazonnovasonicv10InferenceProfileArnDDA114DD as it is in use by GenerativeAiUseCasesStack.
```
※ `/ExportsOutputFnGetAttApplicationInferenceProfile...` の文字列はお客様環境によって変わる可能性がございます。


* `Custom::CrossRegionExportWriter` リソースタイプの場合
```
Received response status [FAILED] from custom resource. Message returned: Error: Exports cannot be updated: /cdk/exports/GenerativeAiUseCasesStack/ApplicationInferenceProfileStackuseast1FnGetAttApplicationInferenceProfileamazontitantextpremierv10InferenceProfileArn6A8D7886 is in use by stack(s) GenerativeAiUseCasesStack
```
※ `/ApplicationInferenceProfileStack...` の文字列はお客様環境によって変わる可能性がございます。


**原因**

スタック間の依存関係により、基盤モデルの削除時には ApplicationInferenceProfileStack[リージョン] スタックをまず更新しようとしますが、ApplicationInferenceProfileStack[リージョン] スタックのリソースを GenerativeAiUseCasesStack スタックで参照しているため、スタック間の不整合を防ぐチェックが実行され当該エラーが発生します。


**解決方法**

GenerativeAiUseCasesStack スタックのみを更新し、異なるスタックを参照しないようにするため、以下の手順を実施します。

※注意: [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) の `modelIds` にてモデル ID の追加と削除は、同一のデプロイ時に行わず、それぞれ独立したデプロイで行ってください。

1.  [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json) または [parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) でモデル ID を削除します。
2. GenerativeAiUseCasesStack スタックのみデプロイを実施します。
```
npm -w packages/cdk run cdk deploy -- --exclusively GenerativeAiUseCasesStack
```
3. デプロイ対象のスタックを確認します。
```
npm -w packages/cdk run cdk list
```
4. デプロイ対象にエラーが発生した ApplicationInferenceProfileStack[リージョン] スタックが表示されない場合は AWS マネジメントコンソール等でスタックを削除します。
5. 再度デプロイを実施します。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### GenU 閉域モードの VPC サブネットの構成を変更したが反映されず、エラーが発生

**問題概要**

GenU で閉域モードを有効にしてデプロイを実施した後、サブネットの追加や削除の変更を行ったにもかかわらず、再度デプロイ時にサブネットの変更が反映されないため以下のエラーが発生します。


**エラーメッセージ**
```
ValidationError: Cannot create a VPC Endpoint with no subnets
```

**原因**

閉域モードを有効にしてデプロイした際、デプロイ実施時点の Amazon VPC 構成をキャッシュします。
再デプロイ時には当該のキャッシュが利用されるため、サブネットの追加や削除の変更が反映されず問題が発生する場合があります。


**解決方法**

1. 下記のいずれかの方法でキャッシュをクリアします。

* `packages/cdk/cdk.context.json` ファイルを削除
* `npm -w packages/cdk run cdk context -- --clear` コマンドの実行

2. デプロイを実施します。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### スタックが `UPDATE_ROLLBACK_FAILED` 状態のため更新できないエラーが発生

**問題概要**

デプロイ時にスタックの更新に失敗したため、再度デプロイを試みたところ、以下のエラーが発生します。


**エラーメッセージ**
```
failed: ValidationError: Stack:[スタック ID] is in UPDATE_ROLLBACK_FAILED state and can not be updated.
```

**原因**

スタックの状態が `UPDATE_ROLLBACK_FAILED` の場合はスタックの更新は行えませんので、まず、ロールバックを完了する必要があります。


**解決方法**

AWS re:Post「[CloudFormation スタックが UPDATE_ROLLBACK_FAILED 状態で停止している場合に、回復する方法を教えてください。](https://repost.aws/ja/knowledge-center/cloudformation-update-rollback-failed)」に記載されている手順で、エラーが発生したリソースをスキップしてロールバックを完了させます。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### スタック削除時に `Role [IAM ロール ARN] is invalid or cannot be assumed` エラーが発生

**問題概要**

CDKToolkit スタックを削除した後に、AWS CDK でデプロイしたスタックの削除を試みると以下のエラーが発生します。


**エラーメッセージ**
```
Role arn:aws:iam::[アカウント ID]:role/cdk-hnb659fds-cfn-exec-role-[アカウントID]-[リージョン] is invalid or cannot be assumed
```

**原因**

AWS CDK では bootstrap 作業時に CDKToolkit スタックで作成した AWS IAM ロール を、AWS CDK でデプロイする各スタックのサービスロールに指定します。
各スタックを削除する前に CDKToolkit スタックを削除した場合は、サービスロールが存在しないためスタックの操作が不能になります。

※注意：CDKToolkit スタックの削除は、AWS CDK でデプロイしたスタックをすべて削除した後に削除ください。


**解決方法**

AWS re:Post「[AWS CloudFormation スタックを更新または削除する際に発生する「ロール [role_arn] が無効であるか、または引き受けることができません」というエラーを解決するにはどうすればよいですか?](https://repost.aws/ja/knowledge-center/cloudformation-role-arn-error)」に記載されている手順で、一時的に AWS IAM ロールを作成してスタックを削除します。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### スタックが `DELETE_FAILED` 状態になりスタックの削除が完了しない

**問題概要**

スタックのリソースの削除に失敗してスタックの削除が完了しないため、同名のスタックが作成できず困っています。


**解決方法**

AWS re:Post「[CloudFormation スタックが DELETE_FAILED ステータスから移行しない場合の削除方法を教えてください。](https://repost.aws/ja/knowledge-center/cloudformation-stack-delete-failed)」に記載されている手順で、削除に失敗したリソースを残してスタックを削除します。

引き続き解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。


&nbsp;

### カスタムリソースでエラー発生

**問題概要**

リソースタイプ `Custom::[名前]` または `AWS::CloudFormation::CustomResource` でエラーが発生します。


**エラーメッセージ**
```
CloudFormation did not receive a response from your Custom Resource. Please check your logs for requestId [文字列]. If you are using the Python cfn-response module, you may need to update your Lambda function code so that CloudFormation can attach the updated version.
```

**原因の特定方法**

リソースタイプ `Custom::[名前]` または `AWS::CloudFormation::CustomResource` はカスタムリソースと呼ばれ、AWS Lambda 関数を呼び出します。
カスタムリソースで何らかのエラーが発生した場合、AWS Lambda 関数のログを調査することで問題の原因が特定できる可能性があります。


**解決方法**

AWS re:Post「[AWS CloudFormation のカスタムリソースに関する障害をトラブルシューティングする方法を教えてください。](https://repost.aws/ja/knowledge-center/cfn-troubleshoot-custom-resource-failures)」に記載されている手順で、Lambda関数のログを参照します。

引き続き原因が特定できない場合または解決できない場合は、[AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報](https://github.com/aws-samples/generative-ai-use-cases/wiki/GenU-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89#aws-cdk-%E3%81%A7%E6%8A%80%E8%A1%93%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%B8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E3%81%AE%E9%9A%9B%E3%81%AB%E3%81%94%E6%8F%90%E4%BE%9B%E3%81%84%E3%81%9F%E3%81%A0%E3%81%8D%E3%81%9F%E3%81%84%E6%83%85%E5%A0%B1) をもとに技術サポートへお問い合わせください。

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

&nbsp;

### AWS CDK で技術サポートへお問い合わせの際にご提供いただきたい情報

cdk コマンドを実行した際に原因を特定できない問題が発生する場合は、技術サポートに以下の情報をもとにお問い合わせください。

* AWS CloudFormation スタックの操作中に発生した問題の場合
    * AWS CloudFormation スタック ID
    * [cdk.json](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/cdk.json)、[parameter.ts](https://github.com/aws-samples/generative-ai-use-cases/blob/main/packages/cdk/parameter.ts) 等お客様で変更した内容
    * カスタムリソースで発生した問題の場合は AWS Lambda 関数のログ
* AWS CloudFormation スタックの操作中「以外」で発生した問題の場合
    * cdk コマンドに -vv --debug オプションを付与した結果
        * `例: npm run cdk:deploy -- -vv --debug`
    * 異なる端末または異なる AWS IAM ユーザー/ロールで実行した際に再現性はあるか
    * 認証時のエラーと見受けられる場合は aws sts get-caller-identity コマンドの実行結果
    * 通信に失敗していると見受けられる場合は NODE_DEBUG=http,net 環境変数を指定した実行結果
        * 例: `NODE_DEBUG=http,net npm run cdk:deploy -- -vv --debug`

※ 担当エンジニアによっては、追加でお客様リソースの提供を依頼する場合があります。

