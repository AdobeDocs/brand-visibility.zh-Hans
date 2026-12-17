---
title: 类别、主题、提示及其他品牌的最佳做法
description: 通过配置类别、主题、提示以及需跟踪的其他品牌（包括竞争对手），优化 LLM 洞察能力，从而实现定制化的品牌监测和战略性内容分析。
feature: Best Practices, Customer Configuration
autotag-review: '2026-07-15T17:42:20.391Z'
TQID: 'https://experienceleague.adobe.com/nnLohajbU-fogbmBfGE5PUzdsoTJ5fjwW-ruVTjOWtM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: addf009e-030a-4310-8534-776a3e62ed48
    internal-label: Customer lifecycle
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: 9945af6b609ca568011b6a959f583cd1ed3a6bf4
workflow-type: tm+mt
source-wordcount: '1642'
ht-degree: 86%
---
# 配置类别、主题、提示词及其他待跟踪品牌的最佳做法

本节介绍如何设置类别、主题、提示词及其他待跟踪品牌的最佳做法。 此外，本节还包含行业提示库的信息，该提示库由 Adobe 基于与行业专家的广泛研究开发。

这一配置是至关重要的第一步。 您当前的设置决定了信息如何根据您的业务场景进行定制。 类别更改对历史数据有何影响取决于您使用的Adobe Brand Visibility版本：

* **试用版：**&#x200B;更改提示类别可能会导致历史数据丢失。
* **付费（由Semrush提供支持）：**&#x200B;类别和标记更新会保留提示ID和历史数据，前提是您不删除并重新添加提示。

>[!NOTE]
>
>自定义标记现在通常适用于付费（由Semrush提供支持）客户。 推荐使用自定义标记来组织和分组提示，以替换旧类别和子类别。 有关详细信息，请参阅[管理自定义标记](/help/dashboards/brands-management.md#manage-custom-tags)。

在[[!UICONTROL 品牌管理]](/help/dashboards/brands-management.md)仪表板中，您可以定义如何在Adobe Brand Visibility平台中监视和分析品牌。

在这里，您可以自定义类别（例如业务单元或产品线）、跟踪其他品牌、添加品牌提及别名，以捕获各类提示词中品牌名称的所有变体。 此设置可确保平台根据您的业务情境定制洞察，从而实现对可见度、流量和机会的准确分析。

在默认情况下，每个组织会从一个活跃的品牌开始，并提供其他建议的品牌供您选择。

![品牌管理 ‑ 应用程序导航（品牌中心体验）](/help/assets/brand-centric-experience/llmo-app-shell.png)

![品牌管理 ‑ 配置概述](/help/assets/brand-centric-experience/brands-management-configuration.png)

要为某个特定的品牌设置主题和提示词，请使用&#x200B;**提示词库**&#x200B;仪表板。

<!-- Add link to Prompt Library page when available-->

![提示词管理](/help/assets/brand-centric-experience/prompts-management.png)

## 行业提示库

为帮助您开始设置提示和主题，Adobe 创建了行业提示库，该提示库基于与行业专家的深入研究以及对 6,000 多家客户 AI 搜索行为的分析开发而成。 该库基于行业特定趋势、已验证的业务目标以及真实世界的客户搜索模式，识别最相关的主题和提示。

要使用行业提示库：

1. 导航到&#x200B;**提示词库**&#x200B;仪表板。
1. 选择&#x200B;**下载提示词库**，从 Adobe Brand Visibility 下载提示词库文件。
1. 在相应选项卡中查看适用于您的品牌所在行业的建议&#x200B;**主题**&#x200B;和&#x200B;**提示**，并选择最相关的选项。
1. 查看&#x200B;**客户历程阶段列**，了解覆盖客户生命周期（例如，从发现到转化再到留存）的提示选项。 早期阶段/漏斗顶部的提示应优先考虑，同时也应关注后期阶段选项，以促进留存、支持客户服务等。
1. 在将主题和提示词上传到 Adobe Brand Visibility 之前，请根据需要进行修改，以更好地支持您的目标（例如，添加品牌/产品名称或符合品牌规范的术语）。 可以手动将提示词添加到 Adobe Brand Visibility，也可以使用提供的 *.csv* 模板进行批量上传。

<!--![Industry prompt library download](/help/assets/best-practices/download-prompts.png) - add screenshot to steps-->

>[!TIP]
>
> 结合使用 Adobe Brand Visibility 在初始设置期间推荐的领域特定提示词和“行业提示词库”，精心制定您的提示词策略。

### 提示库研究基础

行业提示库基于一项综合研究计划开发，该计划结合了以下内容：

* **客户洞察：**&#x200B;分析 6,000 多家客户的 AI 搜索行为和偏好
* **行业专业知识：**&#x200B;来自汽车、金融服务、医疗、通信和旅游等行业专家的观点。
* **数据驱动洞察：**&#x200B;识别推动客户互动和转化的高影响力主题和查询模式。

各行业客户搜索的热门主题：

* **汽车：**&#x200B;排查车辆故障、比较车型、了解融资/租赁方案
* **金融服务：**&#x200B;金融产品研究
* **医疗健康：**&#x200B;查询症状或健康问题、比较治疗方案、理解检验结果或医学术语
* **通信：**&#x200B;比较不同的套餐、合同条款和促销信息、查询本地服务
* **航空旅行：**&#x200B;筹备行程，研究和预订旅行

客户在 LLM 工具中使用 AI 搜索和提示行为的趋势：

* 客户在使用 LLM 搜索工具时，更倾向于以问题形式提问，而非使用关键词。
* 他们主要在早期研究和信息发现阶段使用 LLM 搜索工具。
* 客户在提示中通常会提及具体品牌或产品名称。

## 类别设置最佳做法

类别可帮助您将内容组织为战略业务单元或逻辑分组。 类别是内容的“归属”容器，也是顶层组织结构。

在决定如何设置类别时，需要考虑您的目标，以及谁将根据报告结果采取行动。

>[!IMPORTANT]
>
> 确保类别从一开始就设置正确。 类别更改对历史数据有何影响取决于您使用的Adobe Brand Visibility版本：
>
> * **试用版：**&#x200B;更改提示类别可能会导致历史数据丢失。
> * **付费（由Semrush提供支持）：**&#x200B;类别和标记更新会保留提示ID和历史数据，前提是您不删除并重新添加提示。

>[!NOTE]
>
>对于付费（由Semrush提供支持）客户，通常会提供自定义标记，建议使用自定义标记来组织和分组提示，以替换旧类别和子类别。 有关详细信息，请参阅[管理自定义标记](/help/dashboards/brands-management.md#manage-custom-tags)。

以下概述了可采用的不同方法类型，以及在何种情况下选择特定方法：

| 方法 | 描述 | 优势 |
|---------|----------|---------|
| 战略业务单元（SBU） | 如果您的组织按损益（如消费、企业、服务）划分，请采用此方法。 | 这样可以按业务线生成清晰报告，并更易于落实责任。 |
| 网站顶级目录（URL_DIR） | 如果您的网站信息架构与内容归属一致（如 /products/、/support/、/docs/、/news/），请采用此方法。 | 这样可以与团队发布和维护内容的方式保持一致。 |
| 产品（或服务）类别 | 如果您销售目录型产品（SKU/服务），请采用此方法。 | 这样可以获得产品组合视图、差距分析，以及“哪些类别需要补充内容”的洞察。 |

如何设置类别，取决于一个核心问题：**谁需要根据报告采取行动？**

* 如果您是&#x200B;*业务负责人*，请选择 **SBU** 方法。
* 如果您是&#x200B;*网站或内容负责人*，请选择 **URL_DIR** 方法。
* 如果您是&#x200B;*促销或产品建议负责人*，请选择&#x200B;**产品/服务类别**&#x200B;方法。

<!--How do you pick a region? Or is that handled differently?-->

![在 Adobe Brand Visibility 中添加类别](/help/assets/best-practices/create-category1.png)

>[!IMPORTANT]
>
> * 选择一种方法并坚持使用。
> * 每个帐户/品牌只能使用&#x200B;**一种**&#x200B;类别模型。 请勿同时混用 **SBU** 和 **URL_DIR** 方法。

<!--Can you mix Product/Service with these?-->

示例：

| 网站类型 | 类别 | 主题分类示例 |
|---------|----------|---------|
| 拥有多个业务线的企业 | SBU | 小型意图集合（操作指南、故障排查、对比、定价、政策） |
| 以文档/支持为主的网站 | URL_DIR | 操作指南、故障排查、参考资料、发布说明 |
| 电商/服务目录型网站 | 产品/服务 | 对比、评测、定价/可用性、操作指南、故障排查 |

## 主题设置最佳做法

主题帮助您理解用户意图，展示用户真正想要的内容。 主题使您能够将具有相似用户意图的提示进行分组。 可以将其理解为对相关提示进行聚类。

>[!IMPORTANT]
>
>主题在&#x200B;**所有**&#x200B;类别中通用，这意味着无论分配到哪个类别，其定义保持一致。 主题代表一组具有共同意图的问题或提示集合。

在确定主题时，建议创建一个简洁、扁平化的列表（最多 6 –– 12 个）。 例如：

* 产品/服务
* 操作指南（设置/使用）
* 故障排查（错误/问题）
* 对比（X vs Y；“最适合…的…”）
* 评测与评分
* 定价与可用性
* 政策与保修
* 支持联系方式
* 企业/新闻（如确有需要）

![在 Adobe Brand Visibility 中添加主题](/help/assets/best-practices/add-new-topic1.png)

在创建主题列表时，请考虑以下几点：

* 是否能在 5 秒内根据提示词文本理解该主题？ 如果不能，请重命名或简化。
* 不同主题是否由不同团队负责优化？ 如果是，则说明您选择的主题具有实际意义。

<!-- Last bullet point does not make sense. Clarification needed. Also not sure what is meant by "editor"?-->

其他有助于设置主题的建议：

* 结合您对业务或网站的理解，定义与品牌战略目标一致的主题
* 考虑您的品牌在特定主题下与其他品牌的对比情况。

>[!IMPORTANT]
>
> * 主题应基于用户意图，而非组织结构。
> * 请勿为品牌/非品牌/地理位置添加类别/筛选条件，因为这些可以在&#x200B;**[!UICONTROL 品牌存在感]**&#x200B;仪表板中专门筛选。
> * 主题会分布在多个类别中。 **无法**&#x200B;为每个类别单独定义唯一主题。
> * 单个提示&#x200B;**可以**&#x200B;存在于多个主题或类别中。

## 提示设置最佳做法

提示用于识别客户提出的具体问题或查询，这些问题可能影响您的业务。 提示即用户在 LLM 中实际输入的问题或查询。

请定期审查并更新提示，确保其与客户需求和业务目标保持一致。

提示设置最佳做法：

* 根据用户的提问内容，将相似的提示进行分组。
* 优先关注对客户最重要的提示。
* 评估在特定提示下，您的品牌是否有较高被提及的可能性。

>[!TIP]
>
>* 您可以使用 Adobe Brand Visibility 和 Google Search Console 等工具，并结合正则表达式过滤器来识别常见的问题结构（例如“如何”、“什么”、“何时”、“哪里”），从而了解用户通过哪些提示词访问您的网站。
>* 要了解与您的网站/品牌相关的提示，可以利用站内搜索数据、搜索结果页面中的 FAQ，或直接向 LLM 聊天机器人询问客户可能提出的问题。

## 跟踪其他品牌的最佳做法

“跟踪其他品牌”功能可帮助您监测在 LLM 回答中与您的业务相关的提示词和主题方面的品牌可见度和提及次数。

[!UICONTROL **待跟踪的其他品牌**]&#x200B;可在&#x200B;**品牌管理** > **市场跟踪**&#x200B;中找到，它允许您添加包括竞争对手在内的其他品牌，以跟踪其在特定提示词和主题中的可见度。

通过待跟踪的其他品牌，您可以查看在不同的区域和类别中其他品牌与您的品牌同时被提及的频率，并将其与您自有品牌的可见度进行对比。

>[!TIP]
>
>请定期审查竞争对手或其他品牌的提及和引用情况，以识别品牌可改进的领域。

## 了解详细信息

* 在[品牌管理](/help/dashboards/brands-management.md)中，您可以配置类别和待跟踪的其他品牌。
* [管理自定义标记](/help/dashboards/brands-management.md#manage-custom-tags)介绍付费客户如何创建并分配自定义标记来整理和分组提示。
* [提示管理](/help/dashboards/prompt-management.md)是配置主题和提示的位置。
* [Adobe Brand Visibility 最佳做法](/help/tutorials/best-practices.md)介绍了有关 LLM 优化的最佳做法。

