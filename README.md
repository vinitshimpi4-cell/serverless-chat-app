# serverless-websocket-chat
Interactive visual guide to an AWS Serverless WebSocket chat (API Gateway, Lambda, DynamoDB, CloudFormation, wscat). #Buildwithvinit

Open `index.html` in a browser. No build step, no dependencies (Bricolage Grotesque loads from Google Fonts, with a system fallback).

Config shown: eu-north-1, Lambda Node.js 20.x, AWS SDK v3, stage `production`, table `ConnectionsTable` (key `connectionId`, 5 RCU / 5 WCU), template `starter.yaml`.
All terminal output is a simulation; nothing runs against a real AWS account.
