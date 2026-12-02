---
title: Adobe Commerce集成
description: 了解如何将Adobe Commerce Cloud、内部部署、[!DNL Adobe Commerce as a Cloud Service]、Adobe Commerce Optimizer或第三方目录连接到[!DNL Adobe Brand Visibility]。
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# 将商务目录连接到[!DNL Adobe Brand Visibility]

将商务目录连接到[!DNL Adobe Brand Visibility]，以便您能够查看目录机会和管理批准的优化。 连接步骤取决于管理目录的位置。

## 选择连接路径

使用与您的目录源匹配的任务：

云基础结构或本地目录、[!DNL Adobe Commerce Optimizer]目录或第三方目录中的[!DNL Adobe Commerce]已摄取到[!DNL Adobe Commerce Optimizer]

- [[!DNL Adobe Commerce Cloud]或内部部署或 [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [第三方商务平台](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## 常见先决条件

在连接目录之前，请确认以下各项：

- 您的组织已配置[!DNL Adobe Brand Visibility]。
- 您知道要连接的品牌和商店视图，包括店面URL。
- 目录和店面数据可通过选定的商务架构访问。
- 您知道您是在配置沙盒还是生产环境，并且目录和[!DNL Adobe Brand Visibility]使用预期环境。
- Commerce管理员可以提供特定于体系结构的访问详细信息。 对于[!DNL Adobe Commerce Optimizer]，请与您的技术客户经理协调以完成租户连接。

## 连接您的Adobe Commerce Cloud或内部部署或[!DNL Adobe Commerce as a Cloud Service]目录 {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

配置商店视图连接，以便[!DNL Adobe Brand Visibility]能够访问您的[!DNL Adobe Commerce]目录。 准备好商店视图URL、环境ID、网站代码、商店代码和商店视图代码。

1. 在左边栏的[!DNL Adobe Brand Visibility]中，转到&#x200B;**[!UICONTROL 配置]** > **[!UICONTROL 品牌管理]**。
1. 查找要配置的品牌，然后单击其铅笔图标。

   ![品牌管理中的品牌卡，铅笔编辑图标突出显示](assets/brand-management-edit-icon.png)

1. 单击&#x200B;**[!UICONTROL 管理连接]**。
1. Select **[!UICONTROL Commerce]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL 添加商店视图]**。

   ![Commerce配置表单，带有所需的“商店视图URL”、“环境ID”、“网站代码”、“商店代码”和“商店视图代码”字段](assets/abv-commerce-paas-config.png)

1. 输入所需的&#x200B;**[!UICONTROL 存储视图URL]**。

   使用商店视图的URL。 包括任何区域设置或路径前缀，如`https://brand.example.com/fr/`。

1. 输入所需的&#x200B;**[!UICONTROL 环境ID]**，它标识[!DNL Adobe Brand Visibility]连接到的[!DNL Adobe Commerce]环境。

1. 输入所需的&#x200B;**[!UICONTROL 网站代码]**、**[!UICONTROL 商店代码]**&#x200B;和&#x200B;**[!UICONTROL 商店视图代码]**。

   使用您要连接的网站、商店和商店视图的代码。

1. 如果需要，请为您的[!DNL Adobe Commerce]实例输入&#x200B;**[!UICONTROL 主机名]**。

1. 如果需要，请输入&#x200B;**[!UICONTROL Adobe Commerce端点]**，它是[!DNL Adobe Commerce]实例的URL。

1. 输入用于向[!DNL Adobe Commerce] API验证请求的&#x200B;**[!UICONTROL API密钥]**。

   若要复制密钥，请单击&#x200B;**[!UICONTROL 复制]**。

1. 单击&#x200B;**[!UICONTROL 保存]**。

### 字段描述 {#commerce-connection-fields}

| 字段 | 描述 |
| --- | --- |
| [!UICONTROL 存储视图URL] | 必需。 与商店视图对应的URL，包括任何区域设置或路径前缀。 |
| [!UICONTROL 环境ID] | 必需。 连接访问的[!DNL Adobe Commerce]环境的唯一标识符。 |
| [!UICONTROL 网站代码] | 必需。 [!DNL Adobe Commerce]网站的代码。 |
| [!UICONTROL 存储区代码] | 必需。 [!DNL Adobe Commerce]存储区的代码。 |
| [!UICONTROL 存储视图代码] | 必需。 [!DNL Adobe Commerce]商店视图的代码。 |
| [!UICONTROL 主机名] | [!DNL Adobe Commerce]实例的主机名。 |
| [!UICONTROL Adobe Commerce端点] | [!DNL Adobe Commerce]实例的URL。 |
| [!UICONTROL API 密钥] | 用于访问[!DNL Adobe Commerce] API的身份验证密钥。 |

要删除商店视图配置，请打开其条目并单击&#x200B;**[!UICONTROL 删除]**。

### 确认租户和环境就绪

- 验证连接的&#x200B;**沙盒**&#x200B;项目是否未与&#x200B;**生产** Commerce数据混合，除非是有意为之。
- 调整Experience Cloud和Commerce中的&#x200B;**用户角色**，以使批准部署操作的用户在双方都具有正确的权限。

批准的目录扩充功能直接应用于您的[!DNL Adobe Commerce]目录。 Optimize at Edge为店面的AI代理提供了PDP优化。

## 连接您的Adobe Commerce Optimizer或第三方商务目录

首先打开Commerce配置并添加商店视图。 然后按照与您的目录源匹配的选项卡进行操作。 对于第三方商务，第三方平台仍然是真实来源，[!DNL Adobe Commerce Optimizer]提供[!DNL Adobe Brand Visibility]使用的中间目录。

## 打开Commerce配置 {#open-commerce-configuration}

对[!DNL Adobe Commerce Optimizer]使用这些步骤。

1. 在左边栏的[!DNL Adobe Brand Visibility]中，转到&#x200B;**[!UICONTROL 配置]** > **[!UICONTROL 品牌管理]**。
1. 查找要配置的品牌，然后单击其铅笔图标。

   ![品牌管理中的品牌卡，铅笔编辑图标突出显示](assets/brand-management-edit-icon.png)

1. 单击&#x200B;**[!UICONTROL 管理连接]**。
1. Select **[!UICONTROL Commerce]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL 添加商店视图]**。

   ![Commerce配置](assets/abv-commerce-config.png)

1. 输入&#x200B;**[!UICONTROL 存储视图URL]** （必需）。

   使用该商店视图的店面URL，包括任何区域设置或路径前缀（例如，`https://brand.example.com/`或`https://brand.example.com/fr/`）。

1. 输入&#x200B;**[!UICONTROL 环境ID]**（必需），它标识[!DNL Adobe Brand Visibility]应连接到的[!DNL Adobe Commerce Optimizer]环境。
1. 可选：通过选择&#x200B;**[!UICONTROL 限制产品名称的最大字符数]**&#x200B;和&#x200B;**[!UICONTROL 限制产品说明的最大字符数]**，然后输入限制，为产品名称或说明设置最大字符数。

1. 单击&#x200B;**[!UICONTROL 保存]**&#x200B;以保存配置。

保存后，请等待任何&#x200B;**初始同步**&#x200B;或验证作业完成，然后再依赖该存储视图的目录或审核结果。

要删除商店视图配置，请打开该条目并单击&#x200B;**[!UICONTROL 删除]**。

### 字段描述

| 字段 | 描述 |
| --- | --- |
| [!UICONTROL 存储视图URL] | 存储视图[!DNL Adobe Brand Visibility]的公共URL应视为目录和审核工作流的作用域。 |
| [!UICONTROL 环境ID] | 连接访问的[!DNL Adobe Commerce]环境的唯一标识符。 |
| 产品名称字符数限制 | 生成的产品名称建议的可选最大字符数。 |
| 产品描述字符限制 | 生成的产品描述建议的可选最大字符数。 |

### 确认租户和环境就绪

- 验证连接的&#x200B;**沙盒**&#x200B;项目是否未与&#x200B;**生产** Commerce数据混合，除非是有意为之。
- 调整Experience Cloud和Commerce中的&#x200B;**用户角色**，以使批准部署操作的用户在双方都具有正确的权限。

1. 确认该目录可用并在[!DNL Adobe Commerce Optimizer]中同步。
1. 输入店面的&#x200B;**[!UICONTROL 商店视图URL]**，然后单击&#x200B;**[!UICONTROL 保存]**。
1. 请与您的技术客户经理合作，将[!DNL Adobe Commerce Optimizer]目录连接到您的[!DNL Adobe Brand Visibility]租户，然后验证目录和店面数据是否可用。

批准的目录扩充功能作为图层存储在[!DNL Adobe Commerce Optimizer]中。 Optimize at Edge为店面的AI代理提供了PDP优化。

## 后续步骤

将云或本地、[!DNL Adobe Commerce as a Cloud Service]、[!DNL Adobe Commerce Optimizer]或第三方目录上的[!DNL Adobe Commerce]连接到[!DNL Adobe Brand Visibility]后，您可以解锁目录和产品页面列表机会。

- [目录扩充机会](./opportunities/enrich-product-catalog.md)
- [产品详细信息页面商机](./opportunities/enrich-product-detail-pages.md)
