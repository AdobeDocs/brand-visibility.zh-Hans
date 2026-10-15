---
title: Optimize at Edge - Akamai (BYOCDN)
description: 了解如何在 Adobe Brand Visibility 中为 Optimize at Edge 配置 Akamai BYOCDN。
feature: Opportunities
autotag-review: '2026-07-15T17:40:02.356Z'
TQID: 'https://experienceleague.adobe.com/XlHpXbtxqPl-XQQKWeQc3rbsizCT7U0TF1bQkyv0iM8'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0ddc796d1683e40259ac967afd6ea53969eb3faa
workflow-type: tm+mt
source-wordcount: '1252'
ht-degree: 100%
---

# Akamai (BYOCDN)

此配置将代理式流量（来自 AI 机器人和 LLM 用户代理的请求）路由到 Edge Optimize 后端服务（`live.edgeoptimize.net`）。 人类访客和 SEO 机器人仍将照常从您的源站获得响应。 完成设置后，可在响应中查找头部 `x-edgeoptimize-request-id` 以测试配置是否成功。

**先决条件**

在配置 Akamai 属性管理器规则之前，请确保您已具备以下条件：

* 可以为您的域访问 Akamai 属性管理器。
* 从 Adobe Brand Visibility 用户界面获取的 Edge Optimize API 密钥。 有关步骤，请参阅[检索您的 API 密钥](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)。
* （可选）要测试暂存路由，请参阅[暂存 API 密钥](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)。

## 设置选项

可通过以下两种方式为 Optimize at Edge 配置 Akamai：

* [**选项 1：在 Adobe Brand Visibility 中进行引导式设置（推荐）**](#option-1-guided-setup-in-adobe-brand-visibility) — 使用 Adobe Brand Visibility 部署路由配置。
* [**选项 2：手动设置**](#option-2-manual-setup) — 在 Akamai Property Manager 中配置路由。

## 选项 1：在 Adobe Brand Visibility 中进行引导式设置

>[!VIDEO](https://video.tv.adobe.com/v/3497595/?captions=chi_hans&quality=12&learn=on){transcript=true}

引导式设置要求您在自己的 Akamai 帐户中拥有一个 Akamai EdgeGrid API 客户端，该客户端需具备对目标属性所属组和合同的 **Property Manager (PAPI) — 读写**&#x200B;权限，以及在 Akamai 暂存环境和生产环境中激活属性版本的权限。 Adobe Brand Visibility 仅在设置过程中使用这些凭据，不会存储这些凭据。

### 准备 Akamai EdgeGrid API 客户端

如果您还没有合适的 API 客户端，请在 Akamai Control Center 中创建一个：

1. 打开&#x200B;**管理 > 身份和访问权限**。
2. 在&#x200B;**用户和 API 客户端**&#x200B;中，选择&#x200B;**创建 API 客户端**。
3. 选择&#x200B;**我自己**，然后选择&#x200B;**高级**。 将客户端权限限制为 **Property Manager (PAPI) — 读取-写入**，仅保留目标组和合同，并确认其拥有在暂存环境和生产环境中激活的权限。
4. 创建客户端，然后立即下载或复制凭据文件。 您需要客户端密钥、API 主机、访问令牌和客户端令牌。 客户端密钥仅显示一次。

![在 Akamai Identity and Access Management 中创建 API 客户端](/help/assets/optimize-at-edge/akamai-iam-create-api-client.png)

![将 API 客户端的权限限制为 Property Manager (PAPI) 的“读取-写入”权限](/help/assets/optimize-at-edge/akamai-iam-advanced-papi.png)

>[!NOTE]
>
>将凭据文件存储在您组织批准的机密信息管理工具中。 Adobe Brand Visibility 不会存储这些凭据；这些凭据仅保留在您的浏览器会话中，并会在您关闭部署仪表板时被清除。

### 部署路由配置

1. 打开要配置的 URL 对应的&#x200B;**内容传递网络配置**。
2. 在&#x200B;**向 AI 代理部署优化**&#x200B;中，根据需要选择&#x200B;**启用**。
3. 选择&#x200B;**在 Akamai 中部署路由（Beta 版）**。
4. 粘贴 EdgeGrid 凭据文件，或者分别输入客户端密钥、API 主机、访问令牌和客户端令牌，然后进行连接。
5. 选择 Akamai 属性，查看建议的更改，然后按照引导式步骤进行部署。 激活新的属性版本之前，请先获得批准。

![从 Adobe Brand Visibility 将路由部署到 Akamai](/help/assets/optimize-at-edge/akamai-llmo-ui-deploy-via-automation.png)

>[!NOTE]
>
>符合条件的帐户可以使用抢先体验版的引导式设置功能。 如需加入方面的帮助，请联系您的 Adobe 客户团队，或发送电子邮件至 [abv-at-edge@adobe.com](mailto:abv-at-edge@adobe.com)。

## 选项 2：手动设置

按照以下步骤手动配置 Akamai Property Manager 规则。

**配置**

以下 Akamai 属性管理器规则可将代理式 HTML 页面流量路由至 Edge Optimize。 该配置包括以下步骤：

### &#x200B;1. 设置路由条件（用户代理和 HTML 流量匹配）

为以下用户代理设置路由：

```
 *AdobeEdgeOptimize-AI*
 *ChatGPT-User*
 *GPTBot*
 *OAI-SearchBot*
 *PerplexityBot*
 *Perplexity-User*
 *ClaudeBot*
 *Claude-User*
 *Claude-SearchBot*
```

>[!NOTE]
>
>仅将 Optimize at Edge 路由规则应用于代理式 HTML 页面流量。 常见的设置是使用请求端条件（如&#x200B;**文件扩展名**）来匹配无扩展名页面 URL 的 `html` 和 `EMPTY_STRING`。 如果您的网站通过其他 URL 模式提供 HTML，或包含无扩展名的非页面路由（如 API 端点），请通过添加基于路径的条件来优化该规则。

![设置路由条件](/help/assets/optimize-at-edge/akamai-step1-routing.png)

### &#x200B;2. 设置源站和 SSL 行为

将源站设置为 `live.edgeoptimize.net`，将 SAN 与 `*.edgeoptimize.net` 匹配

>[!NOTE]
>
>如果添加 Optimize at Edge 规则后属性激活失败，请检查该规则是否使用了与默认规则不同的源服务器 SSL 验证模式。 如果是这样，请更新 Optimize at Edge 规则，以匹配默认规则。 例如，如果默认规则使用&#x200B;**平台设置**，那么这个规则中也应使用&#x200B;**平台设置**。 如果您无法使用所需的设置，请联系 Akamai 支持部门。

![设置源站和 SSL 行为](/help/assets/optimize-at-edge/akamai-step2-origin.png)

### &#x200B;3. 设置缓存键变量

将缓存键变量 `PMUSER_EDGE_OPTIMIZE_CACHE_KEY` 设置为 `LLMCLIENT=TRUE;X_FORWARDED_HOST={{builtin.AK_HOST}}`

![设置缓存键变量](/help/assets/optimize-at-edge/akamai-step3-cachekey.png)

### &#x200B;4. 缓存规则

![缓存规则](/help/assets/optimize-at-edge/akamai-step4-rules.png)

### &#x200B;5. 修改传入请求标头

将以下传入请求标头：
将 `x-edgeoptimize-api-key` 设置为从 Adobe Brand Visibility 获取的 API 密钥。
`x-edgeoptimize-config` 设置为 `LLMCLIENT=TRUE;`
`x-edgeoptimize-url` 设置为 `{{builtin.AK_URL}}`

![修改传入请求标头](/help/assets/optimize-at-edge/akamai-step5-request.png)

### 允许 Optimize at Edge 通过防火墙规则（可选）

{{waf-allowlist-setup}}

![在属性管理器中设置 x-edgeoptimize-fetcher-key 标头](/help/assets/optimize-at-edge/akamai-step10-fetcher-key.png)

>[!NOTE]
>
>另外，在 Akamai Bot Manager 中将`*AdobeEdgeOptimize/1.0*`用户代理和 `x-edgeoptimize-fetcher-key` 标头列入允许列表。

### &#x200B;6. 修改传入响应标头

![修改传入响应标头](/help/assets/optimize-at-edge/akamai-step6-response.png)

### &#x200B;7. 缓存 ID 修改

![缓存 ID 修改](/help/assets/optimize-at-edge/akamai-step7-cacheid.png)

### &#x200B;8. 更改传出请求头

将 `x-forwarded-host` 头部设置为 `{{builtin.AK_HOST}}`

![更改传出请求头](/help/assets/optimize-at-edge/akamai-step8-outgoing-request.png)

### &#x200B;9. 站点故障转移

网站故障转移配置包含两个部分：故障转移行为（在 optimize-at-edge 主路由规则中配置）和一个单独的故障转移测试头规则。

#### 9a. 网站故障转移行为（在 optimize-at-edge 主路由规则中）

在 Optimize at Edge 主路由规则中，创建一个名为&#x200B;**站点故障切换行为**&#x200B;的子规则。 将其设置为&#x200B;**匹配任意条件**，并添加以下条件：

* **响应状态代码**&#x200B;位于 `400` 到 `599` 范围内。
* **源站超时**&#x200B;为 `Yes`。

将站点故障转移行为和高级 XML 代码段添加到该子规则中。

>[!IMPORTANT]
>
>此步骤中的 XML 代码片段需要&#x200B;**高级**&#x200B;行为。 在某些 Akamai 环境中，此行为不可用于自助编辑。 如果您看不到&#x200B;**高级**&#x200B;选项，请联系您的 Akamai 帐户团队或 Akamai 支持部门，以启用所需的配置。

![网站故障转移](/help/assets/optimize-at-edge/akamai-step9-failover.png)

通过高级 XML 添加值为 `fo` 的请求头 `x-edgeoptimize-request`：

```
<forward:availability.fail-action2>
<add-header>
<status>on</status>
<name>x-edgeoptimize-request</name>
<value>fo</value>
</add-header>
</forward:availability.fail-action2>
```

![故障转移行为](/help/assets/optimize-at-edge/akamai-step9-failover-behaviors.png)

#### 9b. 故障转移测试头规则（同级规则）

>[!IMPORTANT]
>
>将 **EdgeOptimize 故障转移测试头**&#x200B;规则作为路由规则的&#x200B;**同级**（在同一级别）创建——**而不是**&#x200B;嵌套在路由规则中。 在 Akamai 属性管理器规则树中，层级结构应如下所示：
>
>```
>▼ Optimize at Edge                          ← parent rule
>   ▼ Optimize at Edge Routing                ← routing rule
>           Site Failover Behavior                ← child of the routing rule
>   EdgeOptimize Failover - Test Header       ← sibling of the routing rule
>```
>
>这可确保故障转移测试头规则会评估&#x200B;**所有**&#x200B;路由规则，而不仅仅评估一个。
>
>此外，应确保 **Optimize at Edge 路由**&#x200B;规则不会被任何后来匹配的，会更改源站、缓存行为或相同请求的缓存 ID 的规则所覆盖。 如果其他匹配规则重置了这些行为，Optimize at Edge 路由或缓存可能就无法按预期工作。

如果请求头的 `x-edgeoptimize-request` 值为 `fo`，传出响应头 `x-edgeoptimize-fo` 就应设置为 `true`。

![故障转移规则](/help/assets/optimize-at-edge/akamai-step9-failover-rules.png)

网站故障转移可确保在 Edge Optimize 返回 `4XX` 或 `5XX` 错误的情况下，请求会自动路由回到您的默认源站，从而确保最终用户仍会收到响应。

| 场景 | 行为 |
| --- | --- |
| Edge Optimize 返回 `2XX` | 优化后的响应返回给客户端。 |
| Edge Optimize 返回 `4XX` 或 `5XX` | 请求被路由回到默认源站。 |

## 验证设置

完成设置后，验证机器人流量是否被路由到 Edge Optimize，以及人类流量是否不受影响。

**1. 测试机器人流量（应被优化）**

用代理式用户代理模拟 AI 机器人请求：

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: chatgpt-user"
```

成功的响应包括 `x-edgeoptimize-request-id` 头部，用于确认请求是通过 Edge Optimize 路由的：

```
< HTTP/2 200
< x-edgeoptimize-request-id: 50fce12d-0519-4fc6-af78-d928785c1b85
```

**2. 测试人类流量（不应受影响）**

模拟一个常规的人类浏览器请求：

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
```

响应&#x200B;**不**&#x200B;应包含 `x-edgeoptimize-request-id` 头部。 页面内容和响应时间应保持与启用 Optimize at Edge 之前时完全相同。

**3. 如何区分这两种场景**

| 页眉 | 机器人流量（已优化） | 人类流量（不受影响） |
|---|---|---|
| `x-edgeoptimize-request-id` | 存在——包含唯一的请求 ID | 不存在 |
| `x-edgeoptimize-fo` | 仅在发生故障转移的情况下存在（值：`true`） | 不存在 |

您还可以在 Adobe Brand Visibility 用户界面中检查流量路由状态。 转到&#x200B;**客户配置**，然后选择&#x200B;**内容传递网络配置**&#x200B;选项卡。

![将优化部署到 AI 代理——已完成](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick-akamai.png)

{{return-to-overview}}
