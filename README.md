# CFSubConvert

在自己的 Cloudflare 账户里，把多份订阅和手动添加的节点合成一个订阅地址，供不同客户端使用。转换由自己部署的 Worker 完成，无需将原始订阅链接交给公共转换服务。

> **当前进度**　本仓库目前只提供项目介绍。源码、许可证和部署指南尚未发布，现阶段 Fork 后还不能直接部署。

## 为什么要自托管

很多订阅链接本身就包含访问凭据。把链接交给公共转换服务时，服务运营方也可能读取链接和节点信息。CFSubConvert 的设计目标是让使用者自己决定订阅数据存在哪里、由谁处理，以及允许哪些服务接触这些数据。

## 工作方式

| 组件 | 作用 |
| --- | --- |
| Cloudflare Pages | 提供管理界面，读取订阅源，合并手动节点，按来源和地区筛选 |
| Workers KV | 存储订阅源、别名、地区偏好及转换配置 |
| Cloudflare Workers | 通过 Service Binding 接收转换请求，生成客户端需要的格式 |
| 可选的自托管 Relay | 在订阅服务允许且直连不可用时，由使用者信任的服务器代为抓取 |

例如，你可以只保留某一份订阅里的日本节点，让其他订阅沿用全局地区偏好，再把手动添加的节点一起输出到 Clash 或 sing-box。

## 隐私与反馈

自托管仍然需要信任自己的部署环境。Cloudflare 会处理请求，订阅提供方能看到抓取请求。启用 Relay 后，中转服务器也可以读取完整的源链接和返回内容。

**请勿在公开 Issue、评论或截图中提供真实订阅链接、二维码、节点凭据、Cookie 或密钥。** 反馈时请用虚构数据替换敏感内容。

## English

CFSubConvert is a self-hosted subscription aggregator and converter for Cloudflare Pages, Workers, and KV. It combines multiple subscriptions and manually added nodes, with filtering by source and region. Conversion runs in your own Cloudflare account. An optional relay can read the full source URL and response, so only use one you trust.

This repository currently contains an overview only. Source code, licensing information, and deployment instructions are pending. Please use fictional data in public reports.
