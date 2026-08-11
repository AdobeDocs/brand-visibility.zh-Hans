---
title: Adobe Analytics 集成
description: 了解如何将Adobe Analytics与Adobe Brand Visibility联系起来，在引荐流量仪表板中衡量人工智能驱动的发现、网站参与和业务成果。
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: 1175
ht-degree: 46%

---


# Adobe Analytics 集成

Adobe Analytics集成将Adobe Brand Visibility与您组织的Adobe Analytics数据连接起来，以便您可以衡量AI驱动的发现如何转化为实际的网站参与度和业务成果。 集成完成后，相关数据将在&#x200B;**业务影响**&#x200B;选项卡下的&#x200B;**引荐流量**&#x200B;仪表板中显示。

通过将Analytics数据与AI可见性分析关联，Adobe Brand Visibility可帮助您跟踪：

* AI 引荐页面上的用户参与度。
* 与 AI 发现路径相关的转化信号。
* GEO 优化带来的性能影响。

该集成弥合了 AI 可见度衡量与业务绩效分析之间的差距。 团队不仅可以了解品牌在 AI 响应中的呈现位置，还可以了解用户访问之后的行为。

## 可用性 {#availability}

>[!IMPORTANT]
>
>Adobe Analytics集成包含在付费Adobe Brand Visibility选件中。 使用免费试用版的客户需升级至付费版本后，方可连接 Adobe Analytics。

## 将 Adobe Analytics 连接到引荐流量仪表板 {#connect}

连接流程从[引荐流量](/help/dashboards/referral-traffic.md)仪表板开始，具体如下：

### 开始之前 {#before-you-start}

* Adobe Analytics集成需要付费的Adobe Brand Visibility选件。
* 使用有权访问Adobe的Adobe Analytics帐户登录，该帐户与您要配置的网站位于同一IMS组织中。
* 您的Adobe Analytics产品访问权限必须包括要连接的报表包。
* 您必须具有在Adobe Brand Visibility中管理配置的权限。

您无需创建Adobe Developer Console项目，也不需要提供技术帐户、客户端ID或客户端密钥。 Adobe Brand Visibility使用您现有的Adobe登录来发现您有权访问的Adobe Analytics公司和报表包。

1. 打开[引荐流量](/help/dashboards/referral-traffic.md)仪表板。 默认视图为&#x200B;**流量洞察**。

1. 选择&#x200B;**业务影响**&#x200B;选项卡。 如果尚未连接分析提供商，将显示横幅：**连接以查看业务影响**，并提供&#x200B;**连接到 Analytics** 选项。

   ![引荐流量，包含“连接”的“业务影响”选项卡以查看业务影响横幅](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. 选择&#x200B;**连接到Analytics**，这将自动将您路由到&#x200B;**品牌管理> Analytics**。 在Analytics提供程序选取器中，选择&#x200B;**连接Adobe Analytics**。

   使用Adobe Analytics、Google Analytics 4和Customer Journey Analytics的Brands Management中的![Analytics提供程序选取器](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 选择&#x200B;**与Adobe Analytics连接**。 如果出现提示，请使用有权访问网站的IMS组织和Adobe Analytics报表包的Adobe帐户登录。

   使用“与Adobe Analytics连接”按钮![Adobe Analytics连接步骤](/help/dashboards/assets/brands-management-analytics-connect.png)

1. 如果通过您的帐户有多个可用的Adobe Analytics公司，请选择拥有所需报表包的公司，然后选择&#x200B;**继续**。 如果只有一家符合条件的公司可用，Adobe Brand Visibility将跳过此步骤。

   ![Adobe Analytics公司选取器显示可用的公司](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. 查看建议的&#x200B;**报表包**&#x200B;和&#x200B;**页面URL Dimension**，然后选择&#x200B;**保存并启用**。 请注意以下事项：

   * Adobe Brand Visibility会尽可能预先选择推荐值；您可以更改任一选择。
   * 标准&#x200B;**页面**&#x200B;维度可用作默认维度。
   * 如果选择其他报表包，则Adobe Brand Visibility会加载该报表包中可用的页面维度选项。

   ![保存并启用报表包和页面URL维度审核屏幕](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. 保存后，配置显示&#x200B;**已连接**&#x200B;状态。 您可以通过&#x200B;**前往引荐流量仪表板**&#x200B;返回引荐流量仪表板。 在&#x200B;**业务影响**&#x200B;选项卡上的&#x200B;**引荐流量**&#x200B;中，状态应显示为&#x200B;**已连接到 Adobe Analytics**。

   显示“已连接”状态、报表包和页面URL维度的![Adobe Analytics配置](/help/dashboards/assets/brands-management-analytics-connected.png)

### 如果您的公司或报表包缺失 {#troubleshooting}

连接流反映登录用户现有的Adobe Analytics访问权限；它不授予其他访问权限。

* 确认您使用正确的Adobe帐户和IMS组织登录。
* 请咨询Adobe Analytics产品管理员或系统管理员，以验证您的产品分配、产品配置文件权限和报表包访问权限。
* 访问更改后，注销并重新登录（如果需要），然后再次选择&#x200B;**与Adobe Analytics连接**。

### 连接完成后 {#after-connect}

* Adobe Brand Visibility回填&#x200B;**过去四个完整的日历周**&#x200B;和&#x200B;**当前日历周至今**。
* 回填完成后，数据将按&#x200B;**每日**&#x200B;更新，每次拉取&#x200B;**前一整天**&#x200B;的数据。

>[!NOTE]
>
>回填过程可能需要数小时完成。

## 查看实际业务影响

AI 可见度只是整体情况的一部分。 要了解您的优化工作是否真正带来了业务成效，您需要了解访客进入网站后发生了什么。

此视频介绍&#x200B;**业务影响**&#x200B;视图，该视图将Adobe Brand Visibility与Adobe Analytics相结合，以显示AI引用的流量如何转化为参与度、转化率和收入 — 帮助您衡量AI存在的真正价值。

>[!VIDEO](https://video.tv.adobe.com/v/3492513/?captions=chi_hans&learn=on){transcript=true}

## 工作原理 {#how-it-works}

### 配置

在设置过程中，您可以定义Adobe Brand Visibility用于Adobe Analytics摄取的报表包和页面维度。 页面维度可以是标准的 `variables/page` 映射，也可以是自定义 `eVar`，具体取决于您的报告包。

### LLM 流量的识别方式

LLM 来源的流量通过 Adobe Analytics 的[引荐类型—对话式 AI 工具](https://experienceleague.adobe.com/zh-hans/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools)进行识别。

### 摄取的数据 {#data-ingested}

以下数据由Adobe Brand Visibility摄取：

**维度**

* 引荐域
* 引荐类型
* 国家/地区
* 设备类型
* 所选页面维度

**量度**

* 页面浏览量
* 访问次数
* 访客
* 进入次数
* 退出次数
* 跳出次数
* 单页访问次数
* 停留时间
* 购物车数
* 加入购物车次数
* 移除购物车次数
* 购物车查看次数
* 结账次数
* 订单数
* 收入
* 销售数量

### Adobe Brand Visibility如何使用此数据

此数据集支持Adobe Brand Visibility分析以下内容：

* 页面级 LLM 流量表现。
* 不同 LLM 来源的引荐表现。
* 区域及设备层级的趋势分析。
* 后续商业转化结果。

## 常见问题解答 {#faq}

问：试用期间是否可以使用 Adobe Analytics 集成？

不。 该集成仅适用于付费Adobe Brand Visibility客户。

问：会收集或存储哪些数据？

请参阅上文的[摄取的数据](#data-ingested)章节。 Adobe Brand Visibility可与来自贵组织授权的Adobe Analytics API的汇总量度（而非原始点击级别数据）配合使用。

问：数据是如何摄取的？

贵组织授权Adobe Brand Visibility查询Adobe Analytics API。 与 LLM 来源相关的引荐流量数据通过这些 API 获取。

问：数据多久更新一次？

数据按&#x200B;**每日**&#x200B;更新（回填完成后，每次更新前一整天的数据）。

问：原始点击级别的数据是否存储在Adobe Brand Visibility中？

不。 仅使用&#x200B;**聚合**&#x200B;量度来分析流量模式和趋势。

问：是否会存储完整 URL、查询字符串或页面内容？

可摄取所选页面维度对应的完整 URL；但查询字符串和页面内容不会通过此集成摄取。

问：是否会存储用户标识符（ECID、IP 地址、cookie ID）？

不。

问：数据会保留多长时间？

请注意，数据保留策略可能会发生变化。 目前数据将会无限期存储。

问：数据在传输和静态存储过程中是否加密？

目前数据在传输过程中会加密，但在静态存储时不会加密。 该情况可能会在未来更新中发生变化。

问：是否会回填历史数据？

是。 设置完成后，将回填最近四个完整自然周及当前自然周的数据。 另请参阅[完成连接后](#after-connect)。
