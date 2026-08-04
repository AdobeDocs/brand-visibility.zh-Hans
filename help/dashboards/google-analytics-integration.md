---
title: Google Analytics 集成
description: 了解如何将Google Analytics 4与Adobe Brand Visibility连接起来，以在引荐流量仪表板中衡量人工智能驱动的发现、网站参与和业务成果。
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
source-git-commit: 55d7496358dc4a51cd65480ba22b893fdfd99635
workflow-type: tm+mt
source-wordcount: 1205
ht-degree: 58%

---


# Google Analytics 集成

Google Analytics 4 (GA4)集成将Adobe Brand Visibility与您组织的GA4数据连接在一起，以便您能够衡量ChatGPT、Gemini、Copilot、Claude和Perplexity等平台上的AI驱动型发现如何转化为实际的网站参与度和业务成果。 连接GA4属性后，Adobe Brand Visibility会将GA4所属性的引荐流量、参与和转化指标提取到这些源，并将其显示在&#x200B;**业务影响**&#x200B;选项卡下的&#x200B;**引荐流量**&#x200B;仪表板中。

>[!IMPORTANT]
>
>GA4集成包含在付费Adobe Brand Visibility选件中。 使用免费试用版的客户需升级至付费版本后，才能连接 GA4。

## 开始之前 {#before-you-begin}

完成连接前，您需要满足以下条件：

* 一个对要连接的 GA4 属性至少拥有&#x200B;**查看者**&#x200B;权限的 Google 帐户。 属性级访问权限可在 Google Analytics 的&#x200B;**管理 > 属性访问权限管理**&#x200B;中进行管理。
* 在Adobe Brand Visibility中管理配置的权限（否则，“连接”按钮可见但处于禁用状态）。
* 允许从Adobe Brand Visibility源（ Google登录步骤）弹出窗口的浏览器将在新选项卡中打开。

您&#x200B;**无需**&#x200B;创建 Google Cloud 项目、生成服务帐号、上传 JSON 密钥，也无需输入属性 ID。 Adobe Brand Visibility通过Google的标准OAuth同意屏幕代理连接。

## 将 GA4 连接到引荐流量仪表板 {#connect}

连接流程从[引荐流量](/help/dashboards/referral-traffic.md)仪表板开始，具体如下：

1. 在Adobe Brand Visibility中打开&#x200B;**引荐流量**。

1. 打开&#x200B;**业务影响**&#x200B;选项卡。

   ![引荐流量，包含“连接”的“业务影响”选项卡以查看业务影响横幅](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. 选择&#x200B;**连接到Analytics**，这将自动将您路由到&#x200B;**品牌管理> Analytics**。 在分析提供商选择器中，选择&#x200B;**连接 Google Analytics 4**。

   使用Adobe Analytics、Google Analytics 4和Customer Journey Analytics的Brands Management中的![Analytics提供程序选取器](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 选择&#x200B;**连接帐户**。 浏览器会打开一个新标签页，显示 Google 登录页面。

1. 使用拥有目标 GA4 属性访问权限的 Google 帐户登录。 当 Google 提示时，请授权 `See and download your Google Analytics data` 权限（`analytics.readonly` 范围）。

1. Google会将您返回到Adobe Brand Visibility，其中列出了您的帐户可访问的GA4资产。 选择要连接的 GA4 属性，然后提交。

1. 返回到Adobe Brand Visibility选项卡。 分析选项卡会自动检测已完成的连接，并在 GA4 卡片上显示&#x200B;**已连接**&#x200B;状态。

### 连接完成后 {#after-connect}

将GA4连接到Adobe Brand Visibility后，会发生以下情况：

* Adobe Brand Visibility回填&#x200B;**过去四个完整的日历周**&#x200B;和&#x200B;**当前日历周至今**。
* 回填完成后，数据将按&#x200B;**每日**&#x200B;更新，每次拉取&#x200B;**前一整天**&#x200B;的数据。

>[!NOTE]
>
>回填过程可能需要数小时完成。 随着数据逐步导入，业务影响仪表板会逐渐显示相关数据；在历史数据回填期间，您无需执行任何操作。

如果您重新建立连接（例如更换 Google 帐户或切换 GA4 属性），系统只会重新回填当前自然周的数据，而此前已加载的历史周数据将会保留。

## 工作原理 {#how-it-works}

### 连接模型

该集成采用 Google 标准的 OAuth 2.0 用户授权流程。 Adobe Brand Visibility存储一个范围设定到您选定的GA4资产的刷新令牌，该令牌允许Adobe Brand Visibility代表您调用GA4数据API（具有只读访问权限），直到您从Google帐户撤销该令牌为止。

### LLM 流量的识别方式

Adobe Brand Visibility只要求GA4处理GA4本身归因于LLM平台的会话。 目前，这些会话是指 `sessionSourceMedium` 匹配以下任一来源的会话：`chatgpt`、`gemini.google.com`、`copilot.microsoft.com`、`claude` 或 `perplexity`。 支持的 LLM 来源列表由 Adobe 维护，并可能会随着时间推移不断扩展。

### 摄取的数据 {#data-ingested}

每日数据拉取会获取一份聚合报告，其中包含以下内容：

**维度**

| GA4 维度 | 表示的内容 |
| --- | --- |
| `date` | 会话发生的日期。 |
| `landingPage` | 访客进入您网站后看到的第一个页面。 |
| `countryId` | 根据 GA4 的 IP 地理位置确定的访客所在国家/地区。 |
| `deviceCategory` | 移动设备 / 桌面设备 / 平板设备。 |
| `sessionSourceMedium` | GA4 归因的 LLM 来源/媒介。 |

**量度**

| GA4 量度 | 表示的内容 |
| --- | --- |
| `sessions` | 该统计维度下的会话数。 |
| `screenPageViews` | 该统计维度下的页面浏览量。 |
| `bounceRate` | 跳出会话占比（跳出率）。 |
| `totalPurchasers` | 独立购买用户数（如果 GA4 已配置电子商务功能）。 |
| `transactions` | 交易次数（如果已配置电子商务功能）。 |
| `purchaseRevenue` | 购买收入（USD）。 |
| `totalRevenue` | 总收入（USD）。 |

### Adobe Brand Visibility如何使用此数据

Adobe Brand Visibility使用此数据来填充“业务影响”功能板的页面级性能、源细分、国家/地区和设备拆分以及时间趋势。 这些数据不会用于训练模型，也不会共享到您的租户之外。

### 不会采集的数据

不会采集任何用户标识符（如 Google Client ID、IP 地址、设备 ID），也不会采集会话级数据、事件级数据、上述内容以外的任何自定义维度或量度，以及 GA4 受众或细分定义。

## 常见问题解答 {#faq}

问：试用期间可以使用 GA4 集成功能吗？

不。 该集成仅适用于付费Adobe Brand Visibility客户。

问：我是否需要创建 Google Cloud 项目或服务帐号？

不。 连接过程采用标准的 Google 登录方式。 Adobe Brand Visibility管理Adobe端的Google OAuth客户端；您只需要一个对GA4资产具有查看器访问权限的Google帐户。

问：会收集或存储哪些数据？

Adobe Brand Visibility可与来自贵组织授权的GA4数据API的汇总量度（而非原始事件级数据）配合使用。

问：数据是如何摄取的？

贵组织授权Adobe Brand Visibility查询GA4数据API以查找所选资产。 与 LLM 来源对应的引荐流量数据将通过该 API 获取。

问：数据多久更新一次？

数据按&#x200B;**每日**&#x200B;更新（回填完成后，每次更新前一整天的数据）。

问：原始事件级数据是否存储在Adobe Brand Visibility中？

不。 仅使用&#x200B;**聚合**&#x200B;量度来分析流量模式和趋势。

问：是否会存储完整 URL、查询字符串或页面内容？

登录页面路径会作为标准报告的一部分被采集；但查询字符串和页面内容不会通过此集成进行采集。

问：是否会存储用户标识符（Google Client ID、IP 地址、设备 ID）？

不。

问：数据会保留多长时间？

目前数据将会无限期存储。

问：数据在传输和静态存储过程中是否加密？

目前，数据在传输过程中会加密，但静态存储时不会加密。 该情况可能会在未来更新中发生变化。

问：是否会回填历史数据？

是。 设置完成后，将回填最近四个完整自然周及当前自然周的数据。 另请参阅[完成连接后](#after-connect)。

问：我可以断开连接或撤销授权吗？

可以，您可随时执行此操作。 您可以通过Adobe Brand Visibility中的GA4卡重新连接到其他帐户或属性，或完全撤销对位于[https://myaccount.google.com/permissions](https://myaccount.google.com/permissions)的Adobe Brand Visibility帐户Google的访问权限。 撤销访问会停止提取新数据；之前摄取的聚合数据仍保留在Adobe Brand Visibility中。

问：我的 GA4 属性已连接，但业务影响为空，为什么？

Adobe Brand Visibility仅提取GA4本身归因于受支持LLM源/媒体的会话（当前为：ChatGPT、Gemini、Copilot、Claude、Perplexity）。 如果您的 GA4 属性在当前显示的时间范围内尚未记录来自上述任何来源的引荐会话，即使连接状态正常，仪表板也不会显示任何数据。
