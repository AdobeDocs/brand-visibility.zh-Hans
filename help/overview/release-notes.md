---
title: 发行说明
description: 查看 Adobe Brand Visibility 的发行说明，了解每个版本的新功能、增强功能和错误修复。
autotag-review: '2026-09-04T18:57:21.759Z'
TQID: 'https://experienceleague.adobe.com/Is6-9GeRsgT-OURiwEVBQw7dktz0DpBGgs4OIrWbUKc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: ce425a62-d677-4226-bccd-fea5dcf04388
    internal-label: Prompt management
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: e5eb682ddb7bb727bd04cbdc91888e541f63b220
workflow-type: tm+mt
source-wordcount: '2969'
ht-degree: 69%
---

# 发行说明

Adobe Brand Visibility 会定期更新，推出新功能、增强功能和错误修复。 请查看以下发行说明，了解各个版本中的变更。

## 2026-09-26

**新增功能：**

* **品牌声明**

  * 报告级别反馈 — 在品牌报销申请报告、报销申请集群或内联的“热门报销申请/所有报销申请”列表中，您现在可以用“评论”对报销申请进行上下评价，这样一来，报销申请的出现就会随着时间的推移而更加准确。

* **AI 可见度**

  * 持久性模型选择 — 您选择的AI模型现在可以跨AI可见性、提示性研究和竞争对手研究选项卡运行，因此您不会每次切换视图时都重新选择它。

  * 根域数据指示器 — 在AI可见性和每月受众中，当您选择子域或子文件夹时，会显示“根域数据”标记，因此您不会错误选择范围中的数据的根级别数字。

* **URL 检查器**

  * 多模型平台筛选器 — 平台筛选器现在支持带有“所有模型”视图的多选，以便您能够比较不同模型的引用行为。

  * 引用详细信息中的平台徽标 — 引用详细信息视图显示每个AI平台的徽标而不是代码列表，因此您可以一眼就识别引用的来源。

  * 来自所引用URL（人工智能平台所引用的第三方URL）的站外机会，显示在URL检查器的引用列表中，现在会显示一个链接到匹配的站外机会的优化标记，因此您可以直接对缺口执行操作，而不是单独对其进行跟踪。

* **代理流量**

  * Meta AI和GitHub Copilot平台 — 现在，两者在代理流量平台过滤器中都可供选择，因此其流量会被正确归因，而不是折叠到“其他”存储桶中。

* **提示策略**

  * 可选的取消原因 — 现在，在提示建议中取消建议的提示时，您可以记下原因，以便更好地校正未来的建议，而不是重复相同的已拒绝建议。

  * 按需搜索控制台刷新 — 从提示建议中，使用准确的冷却计时器（而不是硬编码的“10分钟”）按需提取新的GSC数据集，而不是按计划等待。

* **提示库**

  * 无限标记嵌套 — 在提示库的标记过滤器和选取器（包括CSV标记导入/导出）中，自定义标记现在支持任意深度的嵌套，因此您的分类不受工具结构的限制。

* **Opportunities &amp; Opportunity Workspace**

  * 将试验提示添加到库 — 从试验的性能报告中，将具有经验证的引文率提升的提示直接提升到提示库中，这样入选的提示将被重复使用，而不是隐藏在一次性报告中。

  * 取消正在进行的优化 — 从正在运行的地域实验中，利用确认对话框在飞行中取消它，该对话框显示可回滚的内容，因此，错误实验不必运行到完成之后才能停止。

  * 内容机会CSV导出 — 常见问题解答、可读性、摘要和目录机会部分现在可导出建议级别的CSV，以便您可以在应用程序外分析或共享建议。

**错误修复：**

* 修复了切换组织时可能短暂显示错误组织数据的情况。

* 修复了在短/移动高度窗口中屏幕外呈现的过滤器弹出窗口应用按钮。

* 多个本地化修复。

* 修复了试用门禁销售机会卡片，这些卡片显示完全模糊而不是可见但已锁定，这样试用客户就可以在升级前看到他们解锁的内容。

* 标记创建、重命名和删除现在会在临时服务器问题时自动重试，而不是显示您必须手动重试的错误。

* 修复了从错误的数据源加载并显示为空的覆盖范围间隙提示推荐问题。

* 修复了子文件夹跟踪品牌错误地限定到父域的数据范围，这夸大或错误归因特定于产品线的品牌的可见性。

## 2026-09-19

**新增功能：**

* **提前访问的自定义标签供付款客户使用** — 通过批量操作的自定义标签，付款客户可以按照自己的分类而不是工具的默认类别组织大型提示库。
* **代理和引荐流量中的多选平台筛选器** — 在两个功能板中同时按多个平台进行筛选。

**错误修复：**

* 修复了品牌声明本地化问题。

## 2026-09-12

**新增功能：**

* **试用客户的按需品牌声明** — 试用客户可以触发品牌声明运行。
* 提示库CSV导出中的&#x200B;**Source列** — 提示导出现在直接包含基础源值，因此进行下游分析的客户不必交叉引用应用程序即可知道提示来自何处。
* **扩展的代理机器人分类** — 几个新识别的机器人现在已分类，其中“研究”合并到“聊天机器人”中，因此代理流量报告正确地归因访问，而不是将它们归入一个全包桶。

**错误修复：**

* 修复了“已提及”市场比较列始终显示静态计数，而不是显示具有实际提及的品牌（客户看到误导性的竞争者数据）的问题。
* 修复了按提示计数而不是提及计数绘制的概述情绪图表。
* 修复了在分类迁移后静默丢弃GSC提示卡的问题 — 一些客户缺少提示但未说明原因。
* 修复了显示原始代码而不是完整国家/地区名称的错误页面国家/地区过滤器。
* 修复了重新提示CDN/Analytics设置的子路径站点（而不是从域根目录继承子路径站点）以及相关的旋转卡盘错误。
* 修复了品牌存在感引用KPI显示0的问题，尽管基础引用有效 — 客户可能认为他们的内容根本没有被引用。

* 修复了热门URL执行者描述始终显示硬编码计数10而非实数。

## 2026-09-02

**新增功能：**

* **品牌声明** — 不仅要了解您的品牌是否出现在AI生成的响应中，还要了解AI系统实际上在对其发表的评论。 品牌声明会揭示围绕您的品牌形成的认知，突出显示最重要的认知，并揭示影响这些认知的来源。 从那里，您可以了解是什么在推动叙事，并将这些见解转化为战略和机会，以加强您的品牌在AI体验中的呈现方式。

## 2026-08-20

**新增功能：**

* **面向付费客户的提及次数和引用次数量度简化** — **包含提及内容的响应**&#x200B;以及&#x200B;**包含引用内容的响应**&#x200B;量度现已分别更名为&#x200B;**提及次数**&#x200B;和&#x200B;**引用次数**。 已取消对单次出现情况的计数，改为采用更简洁的基于响应的计数方式。

## 2026-08-04

**新增功能：**

* **Adobe Brand Visibility 现已正式发布**— LLM Optimizer 已更名为 Adobe Brand Visibility，并提供统一的企业工作流程。 请参阅 [Adobe Brand Visibility 的新增功能](/help/overview/whats-new.md)。
* **[AI 可见度](/help/dashboards/ai-visibility.md)** — 基于 Semrush Enterprise AIO 数据，实时呈现 AI 搜索中的品牌存在感，并提供竞争基准分析。
* **自助式品牌和域引导设置**— 付费客户可管理多个品牌，试用用户则可管理一个域。 请参阅[快速入门](/help/overview/quick-start.md)。
* **提示词策略**— 提供源自 Semrush、Google Search Console、合成用户画像和引用尝试的高影响力提示词。 请参阅[提示词管理](/help/dashboards/prompt-management.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)** — 持续监测声音份额、品牌可见度和来源可见度量度。
* **[机会工作区](/help/dashboards/opportunities/opportunity-workspace.md)** — 通过部署跟踪和生命周期管理，统筹优化策略。
* **[影响衡量引擎](/help/dashboards/opportunities/impact-measurement-engine.md)** — 通过跟踪引用率变化，衡量“恢复内容可见度”优化措施的成效。

## 2026-08-01

**新增功能：**

* 8 月 3 日宣布推出 Adobe Brand Visibility，并升级了 [AI 可见度](/help/dashboards/ai-visibility.md)、提示词策略、品牌存在感量度和[机会工作区](/help/dashboards/opportunities/opportunity-workspace.md)功能。

## 2026-06-05

**新增功能：**

* **[引荐流量](/help/dashboards/referral-traffic.md)洞察增强功能** — 现可通过垂直标记和悬停工具提示直观显示模型和平台变更，其中包括 5 月 7 日 ChatGPT 链接更新的标记。
* **[Edge 端优化](/help/dashboards/optimize-at-edge/overview.md)：支持 Claude** — 内容优化工作流程现已支持 Claude 模型。
* **内容传递网络引导设置增强功能** — 已扩展对 [AEM Cloud Service 托管内容传递网络](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md)中受 WAF 保护域名的 Fastly 支持，并提供一键式引导设置。

## 2026-05-22

**新增功能：**

* **预览模式增强功能** — 已锁定的[机会](/help/dashboards/opportunities-overview.md)现在可显示所有机会类型的体验预览。
* **PDF 导出扩展** — 现在可为 [Reddit](/help/dashboards/opportunities/reddit-sentiment-analysis.md)、[YouTube](/help/dashboards/opportunities/youtube-sentiment-analysis.md) 和[引用分析](/help/dashboards/opportunities/cited-sentiment-analysis.md)机会导出 PDF。
* **提示词策略核对清单** — 提供五步式引导设置，涵盖内容传递网络、Google Search Console、Web 分析、手动上传提示词和提示词建议。 请参阅[快速入门](/help/overview/quick-start.md)。
* **[客户配置](/help/dashboards/customer-configuration.md)改进** — 在上传 CSV 期间自动添加品牌市场，新增 CSV 预览步骤，并可为 [BYOCDN 日志转发](/help/overview/log-forwarding/log-forwarding-overview.md)选择 AWS 区域。

## 2026-05-09

**新增功能：**

* **[Google Analytics 集成](/help/dashboards/google-analytics-integration.md)** — 现已面向付费客户正式发布，可用于衡量[引荐流量](/help/dashboards/referral-traffic.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)增强功能** — “情感变化”现包含“区域”列；洞察表已按量度值重新排序；“市场格局”图例现支持筛选；并可直观显示数据中断时段。
* **[机会](/help/dashboards/opportunities-overview.md)：CSV 导出** — 可按 URL 和用户代理分组导出 4xx/5xx/403 错误机会数据。

## 2026-04-25

**新增功能：**

* **以品牌为中心的体验增强功能**— 提供带可排序列的品牌列表视图、支持搜索和内联编辑的类别管理功能，以及改进后的主 URL 选择功能和引导设置向导。 请参阅[以品牌为中心的体验](/help/overview/quick-start.md#brand-centric-experience)。
* 支持&#x200B;**[代理式流量](/help/dashboards/agentic-traffic.md)**— 机器人分类体系已扩展，纳入 OAI-AdsBot 和 Google 操作代理的各种变体。
* **适用于 Adobe 托管内容传递网络的 Edge 端优化** — [AEM Cloud Service Fastly 内容传递网络](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md)客户现在可在 UI 中使用一键式设置。
* **适用于 [Edge 端优化](/help/dashboards/optimize-at-edge/overview.md)验证器的 Chrome 扩展** — 已发布扩展，可用于验证路由、检查故障转移标头，以及验证是否绕过人工流量。
* **AI Content Visibility Checker** — 已更新扩展，提供更清晰的操作路径、后续步骤指引、可下载的报告和可共享的洞察。
* **[Wikipedia 机会](/help/dashboards/opportunities/wikipedia-analysis.md)** — 可将建议导出为结构化 PDF，其中包含绩效基准和可视化指标。

**错误修复：**

* 修复了[品牌存在感](/help/dashboards/brand-visibility-overview.md)中自有品牌引用次数的重复数据删除和显示问题。
* 修复了[客户配置](/help/dashboards/customer-configuration.md)中品牌别名和主题名称对非 ASCII 字符的处理问题。

## 2026-04-03

**新增功能：**

* **以品牌为中心的体验现已正式发布** — 新客户默认使用以品牌为先的 UI，并通过引导设置完成配置。 请参阅[以品牌为中心的体验](/help/overview/quick-start.md#brand-centric-experience)。
* **[Adobe Analytics 集成](/help/dashboards/adobe-analytics-integration.md) — 现已正式发布** — 付费客户可连接 Adobe Analytics，以衡量引荐流量和业务影响。
* **更新后的试用体验** — 针对一种机会类型，提供跨 10 个 URL 部署优化的引导路径；付费客户的其他机会将以模糊形式显示。 请参阅[快速入门](/help/overview/quick-start.md)。
* **通知** — 优化上线时，应用程序内的铃铛通知会提醒您。

## 2026-03-14

**新增功能：**

* **内容传递网络配置重新设计** — 采用模块化任务卡片布局，并支持暂存环境和生产环境。 请参阅 [BYOCDN 日志转发概述](/help/overview/log-forwarding/log-forwarding-overview.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)增强功能** — 支持多选主题筛选和汇总洞察，新增受限的“用户意图”列，并改进了“声音份额”筛选功能。
* **区域和平台支持** — 新增对阿拉伯联合酋长国和科威特地区的支持。

## 2026-03-06

**新增功能：**

* **概述进度横幅** — 提供五步式引导设置横幅，支持完成情况跟踪和分步引导流程。 请参阅[快速入门](/help/overview/quick-start.md)。
* **Google 搜索控制台提示词表重新设计** — 支持通过复选框进行选择，并可批量执行“添加所选内容”和“忽略所选内容”操作。 请参阅[提示词管理](/help/dashboards/prompt-management.md)。
* **Adobe Experience Cloud 中的 LLM Optimizer 图标** — 新增图标，便于付费客户快速访问。

## 2026-03-03

**新增功能：**

* **市场扩展（中国香港特别行政区）** — 市场选择时的国家/地区代码映射中现已添加中国香港特别行政区。
* **统一的热度模型支持** — AI 提示词和人工提示词现在均采用基于 LLM 的热度估算，并改进了工具提示。 请参阅[类别、主题、提示词和其他要跟踪项的最佳做法](/help/overview/best-practices-topics-prompts.md)。
* **Markdown 筛选支持** — [URL 检查器](/help/dashboards/url-inspector.md)现已支持按 .md 内容类型筛选，并改进了 URL 扩展名检测功能。
* **工具提示增强功能** — 将鼠标悬停在被截断的名称和列标题上时，现在会显示完整文本。

## 2026-02-21

**新增功能：**

* **LLMO University** — 精选视频库，帮助您学习 Adobe Brand Visibility 功能和 GEO 最佳做法。 请参阅[最佳做法](/help/tutorials/best-practices.md)。
* **引用可读性横幅** — “概述”页面现在会显示内容对 AI 模型的可读性，并提供[恢复内容可见度](/help/dashboards/opportunities/recover-content-visibility.md)行动号召。
* **机会建议改进** — 统一摘要排序、可选择的 FAQ 建议、已修正的 Wikipedia 警告，以及用于取代可引用性评分的“已优化”复选标记。 请参阅[机会概述](/help/dashboards/opportunities-overview.md)。

**错误修复：**

* 修复了在 [URL 检查器](/help/dashboards/url-inspector.md)中应用筛选条件时，“市场”列消失的问题。
* 修复了浏览器缩放比例为 110% 时，[引荐流量](/help/dashboards/referral-traffic.md)中出现无限刷新循环的问题。
* 修复了内容传递网络配置面板在加载期间出现视觉闪烁的问题。 请参阅 [BYOCDN 日志转发概述](/help/overview/log-forwarding/log-forwarding-overview.md)。

## 2026-02-16

**新增功能：**

* **Google 搜索控制台集成现已正式发布** — 可直接集成 Google Search Console，并根据搜索查询提供提示词建议。 请参阅[类别、主题、提示词和其他要跟踪项的最佳做法](/help/overview/best-practices-topics-prompts.md)。
* **忽略来自 Google Search Console 的提示词建议** — 可将 Google Search Console 建议的提示词标记为“已忽略”，让工作区更专注于相关内容。 请参阅[提示词管理](/help/dashboards/prompt-management.md)。
* **全球 (WW) 区域支持更新** — 全球区域配置现在会自动默认为美国区域。
* **用于内容传递网络日志转发的 S3 凭据轮换** — Fastly 和 Akamai 内容传递网络用户现在可直接在[客户配置](/help/dashboards/customer-configuration.md)中轮换 S3 凭据。

**错误修复：**

* 修复了 [URL 检查器](/help/dashboards/url-inspector.md)中筛选条件未正确应用于被引用域数据的问题。
* 修复了[品牌存在感](/help/dashboards/brand-visibility-overview.md)中“市场”徽章在弹性容器内被截断的问题。
* 解决了在处理大型品牌存在感数据集时，[概述](/help/dashboards/dashboards-overview.md)页面发生堆栈溢出的问题。

## 2026-02-07

**新增功能：**

* **包含关键量度的每周电子邮件摘要** — 可选的每周摘要，重点展示 Adobe Brand Visibility 的关键量度。
* **产品内短视频教程** — 在产品的各个位置添加了上下文相关的视频，帮助您快速学习。
* **UI 术语更新：“区域”改为“市场”** — 已更新整个 UI 中的相关术语。
* **自动内容传递网络配置检查** — 可验证页面访问是否被阻止，并提供引导式建议。 请参阅 [BYOCDN 日志转发概述](/help/overview/log-forwarding/log-forwarding-overview.md)。
* **适用于 LLM 引荐流量的智能设备类型筛选** — 筛选条件现在会根据可用数据动态调整。 请参阅[引荐流量](/help/dashboards/referral-traffic.md)。
* **适用于[引荐流量](/help/dashboards/referral-traffic.md)**&#x200B;的上下文帮助工具提示 — 新增内联帮助工具提示，可提供快速说明。
* **全新的 Wikipedia 分析体验（站外优化）** — 提供专用 UI，用于提升在 Wikipedia 上的影响力，其中包含“文章详细信息”、“市场比较”和“建议”选项卡。 请参阅 [Wikipedia 分析](/help/dashboards/opportunities/wikipedia-analysis.md)。
* **基本访问控制（仅限付费客户）** — 使用 IMS 用户配置文件实施访问控制，付费客户可按需申请使用。 请参阅[访问控制](/help/dashboards/access-control.md)。

## 2026-01-23

**新增功能：**

* **类别支持台湾地区** — 类别现在支持将台湾地区作为可选择的地区。
* **“LLM 友好型摘要”机会的 AI 生成内容** — [添加 LLM 友好型摘要](/help/dashboards/opportunities/add-llm-friendly-summaries.md)机会现在包含由 AI 生成的摘要建议，供您审核和编辑。
* **产品内“新增功能”对话框** — 发布发行说明时会显示对话框，通知用户新功能。 请参阅 [Adobe Brand Visibility 的新增功能](/help/overview/whats-new.md)。
* **改进的自定义周选择功能** — 随着历史数据覆盖范围不断扩大，现提供多选选取器，方便选择日期。

## 2026-01-06

**新增功能：**

* **提示词库现已可供下载** — 您可从[客户配置](/help/dashboards/customer-configuration.md)页面下载精选提示词库；该提示词库基于与行业专家开展的研究以及对 6,000 多名客户的分析而编制。
* **URL 级优化机会** — [URL 检查器](/help/dashboards/url-inspector.md)中的可视化指标会突出显示存在优化机会的 URL，而“URL 详细信息”对话框可提供更深入的洞察。
* **增强型“其他 BYOCDN”引导设置** — 已扩展支持范围，适用于任何客户内容传递网络配置。 请参阅[其他（手动上传）](/help/overview/log-forwarding/other.md)。
* **URL 详细信息中的执行次数** — 您可以在 [URL 检查器](/help/dashboards/url-inspector.md)的“URL 详细信息”对话框中查看主题和提示词的执行次数。
* **[代理式流量](/help/dashboards/agentic-traffic.md)洞察中的唯一代理** — 新增“唯一代理”列，通过弹出窗口显示代理数量和名称。
* **Google AI Mode 在德国的支持** — [品牌存在感](/help/dashboards/brand-visibility-overview.md)跟踪现已涵盖 Google AI Mode 在德国的支持情况。
* **增强型品牌存在感导出** — “数据洞察”导出现在包含可见度分数、提及次数和自有品牌引用的趋势数据。 请参阅[品牌可见度概述](/help/dashboards/brand-visibility-overview.md)。
* **新增主题依据弹出窗口** — 弹出窗口会说明主题为何热门，或者为何以特定方式分类。 请参阅[提示词管理](/help/dashboards/prompt-management.md)。

## 2025-12-15

**新增功能：**

* **被引用域洞察** — [URL 检查器](/help/dashboards/url-inspector.md)中新增的洞察会将引用汇总至域级别，以识别影响您品牌叙事的外部域。

## 2025-12-03

**新增功能：**

* **引用尝试洞察** — 适用于自有 URL，可显示 LLM 何时将页面提取为潜在来源；不包括训练机器人流量。 请参阅[引用尝试](/help/dashboards/citation-attempt.md)。
* **代理式流量筛选** — 您现在可以在[代理式流量](/help/dashboards/agentic-traffic.md)中按媒体抓取器和操作代理进行筛选。 操作代理命中表示任务尝试，媒体抓取器则会检索视觉资源。
* **提示词执行总次数** — 显示在 [URL 检查器](/help/dashboards/url-inspector.md)的“URL 详细信息”对话框中，并在主题级别提供汇总执行次数。

## 2025-12-01

**新增功能：**

* **[客户配置](/help/dashboards/customer-configuration.md)审计跟踪** — 为所有条目提供完整的时间戳和用户归属信息。
* **类别和品牌别名编辑** — 可在[客户配置](/help/dashboards/customer-configuration.md)中编辑现有类别和品牌别名，提高灵活性。
* **可视化变更指示器** — 蓝点会突出显示新添加或修改的提示词、类别、品牌别名和其他品牌。
* **市场比较图表增强功能** — 现在可在“市场比较”图表中选择[客户配置](/help/dashboards/customer-configuration.md)中配置的其他品牌。
* **LLM 可读性列** — 已添加到[代理式流量](/help/dashboards/agentic-traffic.md)视图中的“URL 性能分析”，用于显示页面内容对机器人的可见度。

## 2025-11-24

**新增功能：**

* **[概述](/help/dashboards/dashboards-overview.md)页面** — 提供高层级洞察视图和直接导航功能；支持共享和导出为 PDF。
* **[客户配置](/help/dashboards/customer-configuration.md)增强功能** — 以集中式主题和提示词跟踪的形式显示所有提示词（用户添加和自动生成）。
* **汇总提示词执行次数** — 在主题级别显示，以便更清晰地查看经常执行的主题。 请参阅[提示词管理](/help/dashboards/prompt-management.md)。
* **辅助功能改进** — 已实施多项增强措施，以改善辅助功能。

## 2025-11-14

**新增功能：**

* **改进的登录体验** — 提供应用程序内 IMS 组织选择器，方便您切换组织。
* **[客户配置](/help/dashboards/customer-configuration.md)**&#x200B;中的自动刷新 — 在引导设置期间显示生成的类别。
* **主题和提示词计数** — 已在“数据洞察”表中添加主题筛选器，并显示每个主题的提示词数量。 请参阅[提示词管理](/help/dashboards/prompt-management.md)。
* **[代理式流量洞察](/help/dashboards/agentic-traffic.md)** — “代理式流量趋势”图表新增“全球趋势”视图，可用于与全球趋势进行比较。
* **用户代理过滤器** — 已添加到[代理式流量](/help/dashboards/agentic-traffic.md)，可用于更深入地分析流量来源。
* **导出结果中的唯一代理** — 可更清晰地了解[代理式流量](/help/dashboards/agentic-traffic.md)中访问每个 URL 的唯一代理。

**错误修复：**

* 修复了移动设备上的图表消失渲染问题。
* 修复了特定于平台的查询缓存可能导致执行数据不正确的问题。

## 2025-10-30

**新增功能：**

* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)** — 网站引导设置期间现可使用 AI 生成的提示词；对于现有网站，则会在下一个执行周期自动生成提示词。
* **[代理式流量](/help/dashboards/agentic-traffic.md)洞察** — “代理式流量趋势”图表中的“全球趋势”视图支持将品牌与全球趋势进行比较。
* **[客户配置](/help/dashboards/customer-configuration.md)** — 创建类别时，可映射精确 URL 或 URL 前缀。

**错误修复：**

* 修复了提示词 CSV 导入和导出中的编码问题，以确保全面支持各种字符。

## 2025-10-14

**正式发布：**

* **Adobe LLM Optimizer** — 正式发布，可帮助您了解并提升品牌在 AI 驱动搜索中的可见度。 请参阅 [Adobe Brand Visibility 概述](/help/overview/overview.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)** — 通过提及、引用、情感和声音份额洞察，跟踪品牌在各 LLM 中的呈现情况。
* **[代理式流量](/help/dashboards/agentic-traffic.md)和[引荐流量](/help/dashboards/referral-traffic.md)洞察** — 了解 LLM 如何与您的内容交互，以及引用如何推动用户访问。
* **[URL 检查器](/help/dashboards/url-inspector.md)** — 分析页面在 AI 驱动搜索中的表现以及在竞争性引用中的可见度。
* **[优化机会](/help/dashboards/opportunities-overview.md)** — 提供明确的建议，帮助提升品牌可见度。
* **[协作](/help/dashboards/collaboration.md)** — 邀请团队成员，并将洞察导出为 CSV，以进行更深入的分析。
