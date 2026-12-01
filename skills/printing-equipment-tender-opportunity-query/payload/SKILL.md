---
name: "printing-equipment-tender-opportunity-query"
version: "1.0.0"
display_name: "印刷设备招投标商机查询"
display_name_en: "Printing Equipment Tender Opportunity Search"
author: "skill的打造项目"
description_zh: "查询印刷机、胶印机、数码印刷机、柔凹印与丝网标签印刷设备、CTP制版及模切、烫金、覆膜、折页、装订、糊盒等印后设备的招中标线索，覆盖整机、成套生产线、印后配套、零部件、改造维保和二手设备。默认全国近30天第1页，按需核验印刷方式、幅面色组、速度产能、承印材料、套准与色彩管理、干燥固化、自动化联动、安装场地、调试验收及价格口径；区分设备采购与印刷服务、办公打印机及耗材采购，不把单独采购纸张油墨、3D打印或纯印刷管理系统默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award, and procurement leads for printing presses and related equipment: offset, digital, flexo, gravure, screen and label presses, CTP platemaking, and post-press units such as die-cutting, foil stamping, laminating, folding, binding, gluing and cutting. Covers complete machines, production lines, post-press modules, parts, retrofit, maintenance, and used equipment. Default to page one nationwide for the past 30 days. When requested, verify printing method, format and color units, speed and throughput, substrates, registration and color management, drying or curing, automation, installation site, commissioning, acceptance, and price basis. Distinguish equipment purchases from printing services, office printers, and consumables; exclude standalone paper or ink buys, 3D printing, and software-only systems unless the notice procures printing equipment. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or an open opportunity."
description: "查询印刷机、胶印机、数码印刷机、柔凹印与丝网标签印刷设备、CTP制版及模切、烫金、覆膜、折页、装订、糊盒等印后设备的招中标线索，覆盖整机、成套生产线、印后配套、零部件、改造维保和二手设备。默认全国近30天第1页，按需核验印刷方式、幅面色组、速度产能、承印材料、套准与色彩管理、干燥固化、自动化联动、安装场地、调试验收及价格口径；区分设备采购与印刷服务、办公打印机及耗材采购，不把单独采购纸张油墨、3D打印或纯印刷管理系统默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询广东近30天印刷设备招投标商机，先展示第1页，按胶印、数码、柔凹印、标签与印后设备分类。"
- "核验我提供的胶印机采购公告，整理印刷方式、幅面色组、速度产能、承印材料、套准与色彩管理、安装场地、调试验收和价格口径。"
- "分析印刷设备招中标情况，未指定时间时默认近6个月，区分整机、印后配套、制版设备、零部件、改造维保和二手设备，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find printing equipment tender opportunities in Guangdong from the past 30 days, starting with page one and grouping offset, digital, flexo or gravure, label, and post-press equipment."
- "Check my offset press procurement notice for printing method, format and color units, speed and throughput, substrates, registration and color management, installation site, commissioning, acceptance, and price basis."
- "Analyze printing equipment tenders and awards, defaulting to the past six calendar months when unspecified, separating complete machines, post-press units, platemaking equipment, parts, retrofit or maintenance, and used equipment while disclosing sample and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 印刷设备招投标商机查询

## 定位与能力范围

面向出版书刊与报刊印刷、包装装潢、标签与商业印刷、印后加工、制版及设备维保相关单位，查询印刷设备采购、技改、租赁维保与中标公告，也可核验用户指定公告或分析有边界的样本。优先处理用户提供的文件或链接；不代替印刷工艺选型、设备选型计算、产能评估、安全评价或投标资格审查。

- 默认`keyword`为`印刷设备|印刷机|胶印机|数码印刷机|柔印机|凹印机|丝网印刷机|标签印刷机|不干胶印刷机|轮转印刷机|CTP制版机|制版设备|模切机|烫金机|覆膜机|折页机|装订联动线|糊盒机|切纸机|印后设备|印刷生产线`。竖线为OR；“印刷设备”“印刷机”“制版设备”可能对应整机、印后配套、服务或维保，必须结合采购标的分类。用户明确印刷方式、地区、用途或排除词时优先，不为补满数量自动翻页或放宽条件。
- 按原文区分胶印（平版）、数码、柔版、凹版、丝网、标签与不干胶、轮转及书刊报业印刷设备；名称相同但承印材料、幅面、色组、速度和联动工序不同的设备不强行归并。
- 区分整机、成套印刷生产线、印前制版设备、印后加工设备、配套单元（供墨润版、干燥固化、UV、色彩检测、收放卷、输送联动）、零部件与易损件、安装改造、备件维保、租赁及二手设备。公告只写“印刷设备一批”而未列清单时，不自行补齐设备构成。
- 印刷服务外包、书刊印制或宣传品印制项目，以及办公打印机、复印机、一体机与办公耗材采购，不默认归入印刷设备；纸张、油墨、版材、橡皮布等耗材单独采购，3D打印设备，以及纯印刷管理软件或色彩管理软件采购，同样默认排除。用户明确需要时单列场景，并说明与原范围的差别。
- 核验印刷方式、最大与最小幅面、色组与双面配置、机械或额定速度、承印材料种类与厚度、套准精度、分辨率或加网要求、制版与版材方式、干燥固化方式、供墨润版与清洗、色彩管理与检测、联线印后工序、自动化与数据接口、能耗与用气、场地承重层高与电力条件。没有原文数据时，不从色组或速度反推产能，不从“高速”“高精度”“智能化”补造参数。
- 核验安装基础、吊装搬运、就位找平、水电气与排风条件、油墨或清洗剂及VOCs治理配套、噪声与防护、电气安全、联线联动、空转与打样、套准色差与速度验收、质量考核、备件工具、培训、质保与售后响应；只按原文记录，未读技术附件时相关字段标“待核验”。
- 分列主机、印前制版、印后单元、配套系统、安装改造、运输吊装、调试验收、培训、税费、备件和维保金额，保留含税/不含税、单机价/成套价和币种。`projectMoney`不自动认定为预算、中标价或合同额；幅面、色组、印刷方式、速度、联线工序和交付边界不同不做低价排名。

## 执行模式与默认范围

1. 用户找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；先说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大为全国查询。列表阶段不为补齐技术参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 用户要求统计、对比或趋势分析时走分析模式。未指定时间，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源已核实，但本包真实API、平台上传安装及真实首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 广东
python scripts/query_bid.py analysis --area 广东
python scripts/query_bid.py query --area 广东 --keyword "胶印机|数码印刷机|柔印机" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用上述默认值，不连续追问。
2. 将用户词映射到印刷方式、印前印后工序、整机或配套单元，并保留用户原词。对“印刷设备”“印刷机”“制版设备”等歧义词，依据标题、摘要或正文核验采购标的是设备而非印制服务、办公打印机或耗材，不静默归并。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、设备类型或工序、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验时按原文整理印刷方式、幅面色组、速度产能、承印材料、套准与色彩管理、制版与干燥固化、联线印后、自动化接口、场地条件、安装调试、打样与验收、售后资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；整机与印后单元、单部件与成套线、不同幅面色组与印刷方式不直接比价。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先简短说明本次地域、实际日期、页次、原始与筛选后条数以及是否仅做列表核验，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 设备范围 | 印刷方式、印前/印刷/印后工序、整机/成套/配套/零部件/改造维保、证据层级 |
| 技术摘要 | 幅面色组、速度产能、承印材料、套准色彩、制版干燥、联线自动化、场地条件；未核验写待核验 |
| 商务交付 | 数量、交期、安装场地、吊装调试、打样验收、质保、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询广东近30天印刷设备招投标商机，先展示第1页，按胶印、数码、柔凹印、标签与印后设备分类。
2. 核验我提供的胶印机采购公告，整理印刷方式、幅面色组、速度产能、承印材料、套准与色彩管理、安装场地、调试验收和价格口径。
3. 分析印刷设备招中标情况，未指定时间时默认近6个月，区分整机、印后配套、制版设备、零部件、改造维保和二手设备，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、设备类型适配或历史中标当成资格结论、中标保证或技术承诺；不补造幅面、色组、速度、产能、套准精度、承印材料、制版方式、场地条件、验收标准、资格或中标概率。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及印刷机械电气与机械安全、UV固化、油墨清洗剂及VOCs治理、噪声、吊装搬运、厂房承重与电力改造时，以采购文件、适用法规标准和专业人员意见为准。
