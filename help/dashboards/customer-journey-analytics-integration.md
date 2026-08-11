---
title: Customer Journey Analytics集成
description: 了解如何将Customer Journey Analytics (CJA)与Adobe Brand Visibility连接起来，以在引荐流量功能板中衡量AI驱动的发现、网站参与和业务成果。
feature: Referral Traffic
source-git-commit: 5fbf99d1003739eb239cd7ad725c858ba5d7c853
workflow-type: tm+mt
source-wordcount: '1534'
ht-degree: 9%

---


# Customer Journey Analytics集成

Customer Journey Analytics (CJA)集成将Adobe Brand Visibility与您组织的CJA数据连接起来，以便您可以衡量AI驱动的发现如何转化为实际的网站参与、转化和业务成果。 配置集成后，**业务影响**&#x200B;选项卡下的&#x200B;**引荐流量**&#x200B;仪表板中提供了数据。

通过连接CJA，您可以了解：

* 从AI平台访问的页面上的参与。
* 与AI转接相关的流量和转化趋势。
* 收入和商业结果（当这些字段在所选数据视图中可用时）。
* GEO和AI可见性优化工作的下游影响。

## 可用性 {#availability}

为您的组织启用CJA集成后，该集成即可用。 如果可用，**Customer Journey Analytics**&#x200B;将与Adobe Analytics和GA4一起显示在&#x200B;**Brands Management > Analytics**&#x200B;下的Analytics-provider选取器中。

CJA访问权限与Adobe Brand Visibility访问权限分开。 登录的Adobe用户必须具有有效的CJA权限，并有权访问与所选Adobe Brand Visibility站点位于同一IMS组织内的所需数据视图。

## 开始之前 {#before-you-begin}

要完成连接，您需要：

* 具有活动Customer Journey Analytics访问权限的Adobe ID。
* 访问要连接的CJA数据视图。
* 在与选定Adobe Brand Visibility站点相同的IMS组织中访问。
* 在Adobe Brand Visibility中管理配置的权限（否则，配置可见，但其操作被禁用）。

您&#x200B;**不**&#x200B;需要创建Adobe Developer Console项目、配置服务器到服务器凭据、提供技术帐户或输入客户端ID或客户端密钥。 Adobe Brand Visibility使用您现有的Adobe登录来发现您已访问的CJA数据视图 — 无需单独的OAuth窗口或同意来回。

## 将Customer Journey Analytics连接到引荐流量功能板 {#connect}

连接流程从[引荐流量](/help/dashboards/referral-traffic.md)仪表板开始，具体如下：

1. 在Adobe Brand Visibility中打开&#x200B;**引荐流量**。 默认视图为&#x200B;**流量洞察**。

1. 选择&#x200B;**业务影响**&#x200B;选项卡。 如果尚未连接分析提供商，将显示横幅：**连接以查看业务影响**，并提供&#x200B;**连接到 Analytics** 选项。

   ![引荐流量，包含“连接”的“业务影响”选项卡以查看业务影响横幅](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. 选择&#x200B;**连接到Analytics**，这将自动将您路由到&#x200B;**品牌管理> Analytics**。 在Analytics提供程序选取器中，选择&#x200B;**连接Customer Journey Analytics**。

   使用Adobe Analytics、Google Analytics 4和Customer Journey Analytics的Brands Management中的![Analytics提供程序选取器](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 如果出现提示，请选择&#x200B;**登录**，并使用在站点的IMS组织中具有CJA访问权限的Adobe ID进行身份验证，然后选择&#x200B;**连接**。 Adobe Brand Visibility会发现可通过您现有的CJA访问权限访问的Adobe数据视图，并在该信息可用时按CJA连接对这些视图进行分组。

   使用“连接”按钮![Customer Journey Analytics连接步骤](/help/dashboards/assets/brands-management-cja-connect.png)

1. 查看建议的&#x200B;**数据视图**。 Adobe Brand Visibility会尽可能预选推荐的数据视图；您可以另选一个数据视图。

   ![按CJA连接分组的数据视图选取器](/help/dashboards/assets/brands-management-cja-select-data-view.png)

1. 查看建议的&#x200B;**字段映射**。 CJA组件ID因数据视图而异，因此Adobe Brand Visibility将选定数据视图的维度和量度映射到Business Impact使用的字段。 确认每个所需的映射：

   * 必需的维度：**页面URL**、**反向链接域**、**国家/地区**&#x200B;和&#x200B;**设备类型**。
   * 必需的量度：**页面查看次数**、**访问次数**&#x200B;和&#x200B;**访客数**。
   * （可选）包括数据视图中可用的其他字段，如“收入”、“订购”、“件数”、“购物车”、“结账”、“逗留时间”、“登入次数”、“退出次数”和“跳出次数”。

   ![业务影响字段和CJA组件之间的必填字段映射](/help/dashboards/assets/brands-management-cja-review-required-mapping.png)

1. 选择&#x200B;**保存并启用**。 保存后，配置显示&#x200B;**已连接**&#x200B;状态。 选择&#x200B;**转到引荐流量信息板**&#x200B;以返回&#x200B;**引荐流量>业务影响**。

   ![Adobe Brand Visibility配置显示Customer Journey Analytics的“已连接”状态](/help/dashboards/assets/brands-management-cja-connected.png)

>[!NOTE]
>
>建议的数据视图和字段映射是建议性的。 在保存之前查看它们，尤其是当数据视图使用自定义XDM组件名称时。

### 连接完成后 {#after-connect}

* 首次启用时，Adobe Brand Visibility会回填&#x200B;**过去四个完整的日历周**&#x200B;和&#x200B;**当前日历周到前一天**。
* 回填完成后，数据将按&#x200B;**每日**&#x200B;更新，每次拉取&#x200B;**前一整天**&#x200B;的数据。
* 更新现有CJA配置时（例如，更改数据视图），Adobe Brand Visibility会刷新当前日历周，同时保留以前加载的历史周。

>[!NOTE]
>
>初始回填可能需要几个小时。 数据到达后，业务影响仪表板将开始逐步填充；回填运行时，无需执行任何操作。

## 工作原理 {#how-it-works}

### 连接模型

该连接使用您现有的Adobe IMS登录在所选站点的IMS组织中确认有效的CJA访问权限，并发现您有资格使用的数据视图。 Adobe管理的凭据在Adobe Brand Visibility后端执行计划的CJA API读取；您从不创建或提交凭据，并且Adobe访问令牌未保留在摄取计划中。 该连接不授予新的CJA访问权限，它只会公开您已有的数据视图。

### 数据视图和字段映射

CJA数据视图可以在不同的XDM组件ID下公开相同的业务概念，因此Adobe Brand Visibility建议在设置期间从选定数据视图的组件映射到稳定的业务影响架构。 在启用集成之前，必须确认所需的映射。

| 业务影响字段 | 在安装期间选择的CJA组件 |
| --- | --- |
| 页面 URL | 包含页面URL或页面标识符的Dimension |
| 反向链接域 | 包含反向链接主机或域的Dimension |
| 国家/地区 | 包含访客国家/地区的Dimension |
| 设备类型 | 包含设备类别或类型的Dimension |
| 页面浏览量 | 表示页面查看次数的量度 |
| 访问次数 | 表示访问或会话的量度 |
| 访客 | 表示访客的量度 |

仅在选定数据视图中启用和可用时，才会包含可选映射（收入、订单、件数、购物车、结账、逗留时间、登入次数、退出次数、跳出次数和类似字段）。

### LLM 流量的识别方式

Adobe Brand Visibility使用映射的&#x200B;**反向链接域**&#x200B;维度识别来自受支持AI平台的流量。 与Adobe Analytics集成不同，此流程不依赖于Adobe Analytics的反向链接类型分类。 支持的反向链接域列表由Adobe维护，并且可能会随着时间的推移而扩展。

### 摄取的数据 {#data-ingested}

每个计划拉取都会检索已配置字段映射的汇总CJA报表数据。

**必需的维度**

* 选定的页面URL维度
* 反向链接域
* 国家/地区
* 设备类型

**必需的量度**

* 页面浏览量
* 访问次数
* 访客

**可选量度（映射并启用时）**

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

字段可用性取决于所选的CJA数据视图。 从不从CJA请求未映射的可选字段。

### Adobe Brand Visibility如何使用此数据

此数据集支持以下各项的业务影响见解：

* 页面级别的LLM引用性能。
* 跨AI源的反向链接性能。
* 国家和设备趋势。
* 参与和商务结果（当这些字段映射时）。
* 每日和每周流量趋势。

## 常见问题解答 {#faq}

问：我需要技术帐户、客户端ID还是客户端密钥？

不。 使用现有的Adobe登录。 Adobe Brand Visibility管理用于计划CJA API读取的凭据。

问：连接是否打开单独的OAuth窗口？

不。 CJA载入使用已在Adobe Brand Visibility中处于活动状态的Adobe会话。

问：为何提供程序选取器中缺少Customer Journey Analytics？

必须为您的组织启用集成。 如果它应该可用但未显示，请联系您的Adobe代表或支持团队。

问：为什么我的数据视图丢失？

确认登录的Adobe ID具有活动的CJA访问权限，数据视图与选定的Adobe Brand Visibility站点属于同一个IMS组织，并且您可以直接在CJA中访问该数据视图。 访问更改后，根据需要注销并重新登录，然后重新选择&#x200B;**连接**。

问：为何禁用“保存并启用”？

每个所需的维度和量度都必须具有映射，并且您需要权限才能在Adobe Brand Visibility中管理配置。

问：我可以更改建议的字段映射吗？

是。 为方便起见，已预填建议 — 在保存之前，请为任何字段选择其他兼容的CJA组件。 不能忽略必填字段；可以启用或禁用可选字段。

问：会收集或存储哪些数据？

请参阅上面的[摄取的数据](#data-ingested)。 Adobe Brand Visibility检索在设置期间选择的维度和量度的汇总CJA报表结果，它不会通过此集成请求原始事件级行。

问：是否摄取用户标识符？

不。 Adobe Brand Visibility不会通过此集成请求ECID、IP地址、Cookie ID或设备ID。

问：是否已摄取完整URL、查询字符串或页面内容？

为所选页面URL维度返回的值取决于您的CJA数据视图的配置方式 — 它可能包含完整URL、路径、页面名称或其他页面标识符。 绝不会引入页面内容本身。

问：数据多久更新一次？

数据按&#x200B;**每日**&#x200B;更新（回填完成后，每次更新前一整天的数据）。

问：是否会回填历史数据？

是。 首次设置会回填过去四个完整的日历周以及前一天中的当前日历周。 另请参阅[完成连接后](#after-connect)。

问：我可以在以后更改数据视图吗？

是。 从连接的摘要中选择&#x200B;**重新配置**，选择其他数据视图，查看其字段映射，然后再次保存。
