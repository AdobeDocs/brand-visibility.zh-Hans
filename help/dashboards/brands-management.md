---
title: 品牌管理
description: 了解如何使用品牌管理创建品牌、配置市场、管理URL和连接以及组织提示。
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 2%

---


# 品牌管理

品牌管理是配置和管理您在Adobe Brand Visibility中监控的品牌的中心位置。 在此处，您可以创建品牌、配置对品牌进行监控的市场、管理网站和别名、组织提示以及跟踪您市场中的其他品牌。

Adobe Brand Visibility中的每个品牌存在感、 Prompt Strategy 、 Prompt Library和Opportunity都与品牌相关联。

![品牌管理页面列出有效和待处理品牌](/help/dashboards/assets/brands-management-overview.png)

## 创建品牌 {#create-a-brand}

品牌表示要在AI生成的响应中监视的业务、产品或组织。

在试用体验中，您将创建一个品牌作为载入的一部分。 增强版支持从Brands Management创建和管理多个品牌。

要创建品牌，请执行以下操作：

1. 导航到&#x200B;**配置** > **品牌管理**。
1. 选择&#x200B;**创建品牌**。
1. 输入品牌名称。
1. （可选）提供描述。
1. 选择行业。
1. 将品牌与网站关联。
1. 选择&#x200B;**创建**。

如果某个品牌需要其他审核，则您也可以在激活该品牌之前将其另存为&#x200B;**待处理**。

![添加一个品牌向导，显示包含品牌名称、说明和行业的“基本信息”步骤](/help/dashboards/assets/brands-management-create-brand.png)

## 配置市场 {#configure-markets}

市场定义Adobe Brand Visibility衡量品牌存在感的位置。

每个市场包括：

* 国家或地区
* 语言
* 网站

您可以为每个品牌配置多个市场，以监控品牌在不同地区和语言中的显示方式。

增强型版本还允许您在创建市场时，选择添加一组由Semrush提供支持的开始提示。

![添加包含国家/地区、语言、市场网站和选项的市场对话框，以添加Semrush支持的建议提示](/help/dashboards/assets/brands-management-configure-markets.png)

## 管理品牌URL {#manage-brand-urls}

使用&#x200B;**URL**&#x200B;选项卡管理与您的品牌关联的网站。

品牌URL可决定在监控品牌存在感和生成见解时，哪些Adobe Brand Visibility网站与您的品牌相关联。

每个URL都具有以下状态之一：

| 状态 | 描述 |
|---|---|
| **已载入** | 该域已在Adobe Brand Visibility中注册。 Adobe Brand Visibility可以分析网站内容、生成现场优化机会并连接基于CDN的功能（如代理流量和引荐流量）。 |
| **站点未注册** | 该URL与品牌关联，仅用于引文跟踪。 在域加入之前，Adobe Brand Visibility不会分析网站内容或生成现场机会。 |

### 添加URL {#add-a-url}

添加URL以将其他网站与您的品牌关联。

通过添加URL，Adobe Brand Visibility可以将该网站的引文和提及内容识别为品牌存在感的一部分。 但是，仅添加URL不会&#x200B;**将**&#x200B;载入域以进行内容分析。

示例包括：

* 区域网站
* 产品网站
* 微型网站
* 社交媒体轮廓
* 无偿内容源

### 载入域 {#onboard-a-domain}

载入域会在Adobe Brand Visibility中注册该域，以进行内容分析和优化。

载入域后，Adobe Brand Visibility可以：

* 抓取和分析您的网站内容。
* 产生现场优化机会。
* 连接CDN日志转发。
* 表面代理流量和引荐流量见解。
* 衡量已部署优化的影响。

在&#x200B;**试用版**&#x200B;期间，您将&#x200B;**一个域**&#x200B;作为试用版激活和登录过程的一部分载入。 此域将成为整个试用过程中用于内容分析的主要网站。

在&#x200B;**增强型体验**&#x200B;中，您可以从&#x200B;**URL**&#x200B;选项卡载入其他域。 如果URL显示&#x200B;**未注册的站点**，则需要载入该域以解锁现场分析和优化功能。

>[!NOTE]
>
>无需载入即可将URL与品牌关联。 在此状态下，Adobe Brand Visibility使用URL进行引文跟踪，但在域加入之前，现场分析、优化机会和基于CDN的功能不可用。

## 管理连接 {#manage-connections}

将域加入后，您可以为该URL配置其他连接。

要管理连接，请执行以下操作：

1. 导航到&#x200B;**配置** > **品牌管理**。
1. 选择品牌。
1. 打开&#x200B;**URL**&#x200B;选项卡。
1. 选择已载入的URL。
1. 单击&#x200B;**管理连接**。

可用的连接取决于选定的URL。

![已载入的URL行，其中的“管理连接”按钮突出显示](/help/dashboards/assets/brands-management-manage-connections-button.png)

![使用“CDN配置”、“Google搜索控制台”和“Analytics”选项卡的“管理连接”对话框](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### 内容传递网络配置 {#cdn-configuration}

配置您的CDN以启用网站分析和AI流量功能。

在CDN配置选项卡中，您可以：

* 确认Adobe Brand Visibility可以访问您的公共页面。
* 配置CDN日志转发以启用代理流量和引荐流量分析。
* 配置路由以支持基于边缘的优化部署。 有关更多详细信息，请参阅[在Edge中优化](/help/dashboards/optimize-at-edge/overview.md)。

将显示每个功能的连接状态和设置进度。 有关详细信息，请参阅[BYOCDN日志转发](/help/overview/log-forwarding/log-forwarding-overview.md)。

### Google Search Console {#google-search-console}

连接Google搜索控制台以使用搜索性能数据丰富Adobe Brand Visibility。

连接您的帐户后，Adobe Brand Visibility可以使用Google Search Console量度为优化机会和搜索性能提供额外的上下文。 有关更多详细信息，请参阅[Google搜索控制台](/help/dashboards/customer-configuration.md#google-console)。

### Analytics {#analytics}

连接您的Analytics提供商，以衡量AI驱动型流量的业务影响。

支持的提供商包括：

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

通过Analytics集成，可报告归因于AI生成流量的引荐流量、参与、转化和收入。

## 管理别名 {#manage-aliases}

别名表示您的品牌的替代名称，这些名称可能会显示在AI生成的响应中。

例如，您可以将缩写、产品名称或常用品牌变体配置为别名。 在计算品牌存在感时，提及这些别名的内容会归属于父品牌。

![品牌别名选项卡显示未配置任何别名](/help/dashboards/assets/brands-management-aliases.png)

## 管理类别 {#manage-categories}

类别可组织市场中的品牌提示。 它们提供了一种一致的方式来组织、过滤和报告相关提示，无论跟踪它们的市场如何。

每个类别都包含按共同主题分组的提示集合。

* 在&#x200B;**试用体验**&#x200B;中，提示是在&#x200B;**主题**&#x200B;中组织的。
* 在&#x200B;**增强型体验**&#x200B;中，**主题**&#x200B;被重命名为&#x200B;**子类别**，从而提供了更灵活的组织结构，同时保持了与类别的相同关系。

使用&#x200B;**类别**&#x200B;选项卡可以：

* 创建和管理类别。
* 创建和管理主题（试用）或子类别（增强）。
* 查看分配给每个类别的提示数。
* 查看跟踪类别中提示的市场。

### 创建类别 {#create-a-category}

要创建类别，请执行以下操作：

1. 导航到&#x200B;**配置** > **品牌管理**。
1. 选择要管理的品牌。
1. 打开&#x200B;**类别**&#x200B;选项卡。
1. 选择&#x200B;**添加类别**。
1. 输入类别名称。
1. 保存更改。

>[!NOTE]
>
>类别在试用和增强体验中均可用。 在增强型体验中，**主题**&#x200B;被重命名为&#x200B;**子类别**。 现有主题将保留，并在升级后显示为相应类别中的子类别。

![使用类别、提示数和市场列表管理您的类别选项卡](/help/dashboards/assets/brands-management-categories.png)

## 跟踪其他品牌 {#track-other-brands}

您可以配置其他品牌来为品牌存在感提供上下文。

对于每个跟踪品牌，请指定：

* 品牌名称
* 网站

通过跟踪其他品牌，品牌存在感可以将您的表现与同一市场中的其他品牌进行比较。

![包含用于上传CSV或添加其他品牌选项的其他品牌跟踪选项卡](/help/dashboards/assets/brands-management-track-other-brands.png)
