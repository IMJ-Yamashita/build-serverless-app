# 概要

ユーザーが Wild Rydes フリートからユニコーンライドをリクエストできるシンプルなサーバーレスウェブアプリケーションを作成するチュートリアルです。
アプリケーションの HTML ベースのユーザーインターフェイスによって、ユーザーはライドする場所を指定できます。
またアプリケーションでバックエンドの RESTful ウェブサービスとやり取りすることにより、リクエストを送信して近くのユニコーンを手配できます。
アプリケーションはさらに、ユーザーがユニコーンライドをリクエストする前に、サービスに登録してログインするための機能を提供します。

# システム構成図

## アーキテクチャ

![アーキテクチャ](img/architecture.png)

## コンポーネント

① AWS Amplify
静的webホスティング

② Amazon Cognito
ユーザー管理

③ Amazon DynamoDB
サーバーレスバックエンド

④ Amazon API Gateway
RESTful API

⑤ AWS Lambda
サーバーレスコンピューティング

# 参考

- [サーバーレスのウェブアプリケーションを構築する](https://aws.amazon.com/jp/getting-started/hands-on/build-serverless-web-app-lambda-apigateway-s3-dynamodb-cognito/)
