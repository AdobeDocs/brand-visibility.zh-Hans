---
title: 快速入门
description: 了解如何接入您的品牌和域、激活试用版，并完成 Adobe Brand Visibility（原 LLM Optimizer）的设置。
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# 快速入门

要开始使用 Adobe Brand Visibility，请完成加入流程。 随后自定义类别、主题和提示词，配置内容传递网络日志转发，并打开[仪表板](/help/dashboards/dashboards-overview.md)以获取更全面的洞察。

>[!NOTE]
>
>LLM Optimizer 已升级为 Adobe Brand Visibility，将 Adobe 的优化功能与 Semrush 的市场情报整合到一个工作流程中。 客户现在可以顺畅地从了解自身存在的 AI 可见度差距，转向确定机会的优先级并部署优化措施，从而提升品牌可见度。


## 品牌中心体验 {#brand-centric-experience}

默认情况下，客户将从以品牌为中心的专注界面开始使用，并通过引导式流程完成初始设置。 在此界面中，每个组织默认包含一个已启用的品牌，并提供其他建议品牌供您选择。<!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## 加入概述

加入流程从添加您的域和品牌名称开始。 下面详细介绍接入流程的各个环节，并提供实用提示，帮助您尽快开始使用 Adobe Brand Visibility。

### 允许 Adobe Brand Visibility 访问公开页面

为了提供准确的内容和技术建议，Adobe Brand Visibility 需要访问您的公开页面。 这是通过安全内部爬虫（Spacecat/1.0用户代理）和内容人工智能服务实现的。

内容人工智能服务可分析公开可用的内容以构建知识库，从而为常见问题解答、品牌声明事实检查和内容推荐等功能提供支持。

#### 配置要求

* 将`Spacecat/1.0`用户代理添加到您站点的robots.txt文件或bot-traffic管理规则中的。
* 允许列表CDN、防火墙或机器人流量管理配置中下面列出的IP地址和CIDR范围，以使Adobe Brand Visibility服务能够访问您的公开页面。
* 确保在域或CDN级别不阻止面向公众的页面。 受限的访问可能会阻止Adobe Brand Visibility分析内容并生成洞察和优化推荐。

#### 要允许列表的IP地址

为确保Adobe Brand Visibility可以访问面向公众的内容，请允许列表以下IP地址和CIDR范围：

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### 访问问题疑难解答

如果功能板中的内容可见度显示较低或缺少预期的推荐，请验证Adobe Brand Visibility是否有权访问您的公开页面。限制访问是不完整索引的常见原因，并可能影响常见问题解答机会、品牌声明事实检查和内容推荐等功能。

此外，请确保上面列出的`Spacecat/1.0`用户代理和IP地址均由您站点的相应访问控制配置允许。

## 步骤 1：加入您的品牌名称和域 {#step-1-onboard-your-domain}

要开始使用 Adobe Brand Visibility，请先激活试用版（如果符合条件），然后加入您的品牌名称和域。

### 激活试用版

激活流程因您所使用的 Adobe 产品而有所不同。

#### AEM Cloud 客户

作为 AEM Cloud 客户，您可以通过以下方式之一激活试用版：

* 转到 [Experience Hub](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/experience-hub/experience-hub)，然后使用“产品公告”卡片激活 Adobe Brand Visibility。 选择&#x200B;**试用 Adobe Brand Visibility** 后，系统会将您重定向到 [https://abv.adobe.com](https://abv.adobe.com)。 通过 IMS 登录，然后输入域和品牌名称以开始加入流程。
* 或者直接访问 [https://abv.adobe.com](https://abv.adobe.com) 并登录。

![Adobe Brand Visibility 试用版](/help/overview/assets/llm-trial.png)

#### Adobe Analytics 和 Adobe Customer Journey Analytics

如果您是 Adobe Analytics 或 Adobe Customer Journey Analytics 用户，您将在 Experience Cloud 首页看到一条横幅通知。

![Experience Cloud 主页，其中显示“开始试用 Adobe Brand Visibility”横幅](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

您可以通过以下任一方式激活试用版：

* 在横幅中选择&#x200B;**开始试用 Adobe Brand Visibility**。
* 或直接访问 [https://abv.adobe.com](https://abv.adobe.com) 并登录。

试用版激活后，请继续加入您的品牌名称和域。

>[!NOTE]
>
> * **免费试用：** AEM Cloud 和 Adobe Analytics/Customer Journey Analytics 客户可以使用 Adobe Brand Visibility 的免费试用版。
> * **在 2026 年 4 月 1 日或之后激活试用版的客户**&#x200B;最多可以使用 100 个提示词和 1 个域，并且针对单一机会类型最多可以在 50 个 URL 上部署优化。
> * **在 2026 年 4 月 1 日之前激活试用版的客户**，可根据现有条款继续使用最多 200 个提示。
>
>超出上述使用限制需另行签署许可协议。 访问权限按“现状”和“可用性”提供，可能随时会修改、限制或终止。 如需了解更多信息，请联系您的客户代表。

#### 加入您的品牌名称和域

加入您的品牌名称和域，即可开始使用 Adobe Brand Visibility。

1. 输入您的品牌名称及其对应的域。

   * 该域应为您希望进行内容分析和优化的主域。

1. 完成加入。

   * 提交后，Adobe Brand Visibility 会开始分析您的域并生成洞察。

>[!NOTE]
>新添加的提示词在处理完成之前不会显示在[品牌可见度视图](/help/dashboards/brand-visibility-overview.md)中。

>[!NOTE]
>您提供的域名将供组织内所有成员使用，且无法更改。

在加入阶段，将自动生成一小组类别、主题和提示词。 在网站完成加入后不久，即可查看基于这些提示词生成的品牌存在感分析。

同时支持在边缘端部署优化。 有关更多信息，请参阅 [Optimize at Edge - 常见问题](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions)。

此外，请配置[内容传递网络日志转发](#step-4)以进行流量分析。 Adobe Brand Visibility 需要利用“品牌存在感”数据以及来自代理式流量和引荐流量的洞察来识别机会，并提供有助于提升 AI 可见度的规范性建议。

### 非 AEM Cloud 客户

您的组织最终确定业务协议后，将使用组织所选的域接入 Adobe Brand Visibility。 加入完成后，请在 [https://abv.adobe.com](https://abv.adobe.com) 登录。

## 步骤 2：自定义类别、主题和提示词 {#step-2-customize-categories-topics-and-prompts}

在您的网站完成加入后，您可以基于加入阶段自动生成的一小组提示词查看品牌存在感分析。 接下来，您可以为您的品牌自定义类别、主题和提示词。

### 品牌中心体验的类别、主题和提示词

您可以按以下方式添加类别、主题和提示：

* **类别** — 转到&#x200B;**品牌管理**，然后单击&#x200B;**类别**。 类别是在全局层面定义的，并适用于品牌管理下的所有品牌。

  导航中带有类别的![品牌管理](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **主题和提示词** — 转到&#x200B;**提示词管理**&#x200B;以创建主题和提示词，包括针对特定品牌的提示词。

>[!NOTE]
>您向 LLM 提出的具体提示词不会公开，因为 LLM 不会披露这些内容。

>[!NOTE]
>
> 有关如何设置类别、主题和提示词的更多信息，请参阅[配置类别、主题和提示词的最佳做法](/help/overview/best-practices-topics-prompts.md)页面。

## 步骤 3：品牌存在感洞察

在您的域名完成加入后，您将在品牌存在感视图中看到基于加入阶段自动生成提示词的初始洞察。 自定义类别、主题和提示词后，Adobe Brand Visibility 会自动针对您提供的提示词触发“品牌存在感”分析，并在 24 小时内提供分析结果。

导航至&#x200B;**品牌存在感**，然后使用品牌下拉菜单选择要查看品牌存在感情况的品牌。 您还可以通过此体验在&#x200B;**所有品牌**&#x200B;级别查看品牌可见度。

## 步骤 4：提供内容传递网络日志转发信息 {#step-4}

要解锁“代理式流量”和“引荐流量”洞察，请注册内容传递网络日志转发，以便 Adobe Brand Visibility 可以读取您的访问日志。

### 内容传递网络日志转发

您可以通过&#x200B;**品牌管理**&#x200B;添加内容传递网络日志转发信息：打开&#x200B;**品牌管理**，然后点击&#x200B;**内容传递网络**&#x200B;标签。

![品牌管理——内容传递网络日志转发](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>有关使用客户自管内容传递网络（BYOCDN）进行日志转发的详细信息，请参阅 [BYOCDN 日志转发概述](/help/overview/log-forwarding/log-forwarding-overview.md)


## 步骤 5：探索仪表板并采取行动

完成内容传递网络日志转发配置后，您可以从左侧导航栏进入所需的仪表板。

* 打开[品牌可见度视图](/help/dashboards/brand-visibility-overview.md)，查看您的可见度得分，并跟踪您的品牌相对于其他品牌的表现。
* 完成内容传递网络日志转发配置后，您可以查看[代理式流量](/help/dashboards/agentic-traffic.md)和[引荐流量](/help/dashboards/referral-traffic.md)仪表板。
* 使用[机会](/help/dashboards/opportunities-overview.md)识别内容和技术优化改进点。
* 导出数据，与您的团队协作，或邀请同事使用该产品。

最后，要全面了解 Adobe Brand Visibility 的各项功能，建议您探索所有可用的[仪表板](/help/dashboards/dashboards-overview.md)。

