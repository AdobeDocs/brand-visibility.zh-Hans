---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# 代码片段

## 在 Adobe Brand Visibility 中检查路由状态 {#verify-routing-status-in-ui}

您还可以在 Adobe Brand Visibility 用户界面中检查流量路由状态。 转到&#x200B;**客户配置**，然后选择&#x200B;**内容传递网络配置**&#x200B;选项卡。

![将优化部署到 AI 代理——已完成](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## 通过防火墙规则允许 Optimize at Edge（可选） {#waf-allowlist-setup}

如果您的内容传递网络使用 WAF 或 Bot Manager：

* 在 WAF 或 Bot Manager 中将 `*AdobeEdgeOptimize/1.0*` 用户代理加入允许列表，以便 Optimize at Edge 服务可以获取您的源站内容。
* 如果您的防火墙除了用户代理之外还要求进行其他验证，请生成一个密钥（例如 `openssl rand -hex 32`），然后：
  * 在路由规则中，将包含该密钥的 `x-edgeoptimize-fetcher-key` 与其他 `x-edgeoptimize-*` 标头一并添加。
  * 添加一条 WAF 或 Bot Manager 规则，以允许 `x-edgeoptimize-fetcher-key` 与同一密钥匹配的请求。
* Optimize at Edge 会按原样转发此标头，而密钥的整个生命周期由您自行管理。

## 返回概述 {#return-to-overview}

要详细了解 Optimize at Edge，包括可用的优化机会、自动优化工作流程和常见问题，请返回 [Optimize at Edge 概述](/help/dashboards/optimize-at-edge/overview.md)。
