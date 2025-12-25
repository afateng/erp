# 智脑科技ERP SaaS系统需求设计文档

## 一、系统概述

智脑科技ERP系统是一套面向建材行业（特别是瓷砖领域）的SaaS化ERP解决方案，采用多租户架构，提供采购、销售、库存、资金管理等核心功能。系统分为三个用户端：
- **企业端**：PC端管理后台，企业日常运营管理
- **移动端**：移动APP，支持外出办公、移动审批等


## 三、企业端功能设计（PC端）

### 1. 首页工作台
#### 功能说明
- **待办事项**：
  - 待审核单据（采购申请、销售订单）
  - 库存预警（低于安全库存）
  - 到期提醒（客户账期、供应商付款）
  - 待处理任务（价格审批、异常处理）
- **数据概览**：
  - 今日销售、今日采购、库存价值
  - 本月销售趋势图、采购成本分析
  - 热销商品TOP10、滞销商品TOP10
- **快捷入口**：
  - 开单、采购、入库、出库
  - 收款、付款、报表、设置

### 2. 基础数据管理
#### 2.1 商品管理
- **商品分类**：
  - 分类编码、分类名称
  - 上级分类、分类层级
  - 排序、状态
- **商品列表**：
  - 商品编码、商品名称、商品简称
  - 商品分类、品牌、规格型号
  - 单位、重量、体积
  - 采购价、销售价（支持多级价格）
  - 库存预警值、安全库存
  - 商品图片、详细描述
  - 状态（启用/禁用）
  - 备注、自定义字段
- **操作按钮**：
  - 新增商品、编辑、删除
  - 导入、导出、复制商品
  - 调价、库存盘点
  - 打印标签、生成条码

#### 2.2 供应商管理
- **供应商分类**：
  - 分类名称、分类说明
  - 排序、状态
- **供应商列表**：
  - 供应商编码、供应商名称
  - 联系人、联系电话、邮箱
  - 供应商地址、开户行、账号
  - 税号、信用等级
  - 付款条件（账期天数）
  - 供应商品类、主要商品
  - 状态（正常/暂停合作）
  - 信用额度、已用额度
  - 累计采购金额、最近采购时间
- **操作按钮**：
  - 新增供应商、编辑、删除
  - 查看采购历史、对账单
  - 设置信用额度、更改状态

#### 2.3 客户管理
- **客户分类**：
  - 分类名称、分类说明
  - 价格策略、信用政策
  - 排序、状态
- **客户列表**：
  - 客户编码、客户名称
  - 联系人、联系电话、邮箱
  - 客户地址、开户行、账号
  - 税号、客户类型（批发/零售）
  - 销售价格级别
  - 付款条件（账期天数）
  - 购买商品类别
  - 状态（正常/暂停/黑名单）
  - 信用额度、已用额度
  - 累计销售额、欠款金额
  - 最近购买时间、购买频次
- **操作按钮**：
  - 新增客户、编辑、删除
  - 查看销售历史、对账单
  - 设置信用额度、发送对账单

#### 2.4 仓库管理
- **仓库信息**：
  - 仓库编码、仓库名称
  - 仓库类型（主仓/分仓/虚拟仓）
  - 仓库地址、负责人
  - 联系方式、备注
  - 状态（启用/禁用）
- **库区管理**：
  - 库区编码、库区名称
  - 所属仓库、库区类型（普通/恒温/危险品）
  - 容量、已用容量
  - 排序、状态
- **库位管理**：
  - 库位编码、库位名称
  - 所属库区、库位类型
  - 容量、使用状态
  - 排序、状态

#### 2.5 计量单位
- **单位组**：
  - 组名称、换算方式
  - 主单位、状态
- **单位列表**：
  - 单位名称、单位符号
  - 换算率、所属组
  - 是否主单位、排序

### 3. 采购管理
#### 3.1 采购申请
- **功能说明**：各部门提交采购需求
- **主要字段**：
  - 申请单号、申请部门、申请人
  - 申请日期、期望到货日期
  - 商品明细（商品、数量、期望单价）
  - 申请原因、备注
  - 审批状态、审批人
- **操作按钮**：
  - 新增申请、编辑、提交审批
  - 撤回申请、打印申请单
  - 转采购订单（审核通过后）

#### 3.2 采购订单
- **主要字段**：
  - 订单编号、供应商
  - 订单日期、期望到货日期
  - 业务员、付款条件
  - 收货仓库、运费承担方
  - 商品明细（商品、数量、单价、金额）
  - 订单金额、优惠金额、实付金额
  - 订单状态（草稿/待审核/已确认/部分收货/已完成/已取消）
  - 制单人、审核人、审核时间
  - 付款状态（未付款/部分付款/已付清）
  - 备注、附件
- **操作按钮**：
  - 新增订单、保存、编辑
  - 提交审核、审核、反审核
  - 打印订单、导出Excel
  - 生成收货单、生成付款单
  - 关闭订单、作废订单

#### 3.3 采购收货
- **主要字段**：
  - 收货单号、采购订单号
  - 收货日期、仓库、收货人
  - 商品明细（商品、应收数量、实收数量、批次号）
  - 差异数量、差异原因
  - 收货状态（未收货/部分收货/全部收货）
  - 验收人、验收结果
  - 备注、附件（如检验报告）
- **操作按钮**：
  - 新增收货单、保存
  - 确认收货、取消收货
  - 打印收货单、导出Excel
  - 生成入库单

#### 3.4 采购退货
- **主要字段**：
  - 退货单号、关联收货单
  - 供应商、退货日期
  - 退货原因、退货类型（质量/数量/其他）
  - 商品明细（商品、退货数量、金额）
  - 退货金额、退款方式
  - 审批状态、审批人
- **操作按钮**：
  - 新增退货单、保存
  - 提交审批、审核
  - 打印退货单、生成出库单

#### 3.5 供应商对账
- **对账单**：
  - 对账期间、供应商
  - 期初余额、期间采购
  - 期间付款、期末余额
  - 明细清单（订单、收货、付款）
- **操作按钮**：
  - 生成对账单、发送对账单
  - 确认对账、导出Excel

### 4. 销售管理
#### 4.1 销售报价
- **主要字段**：
  - 报价单号、客户
  - 报价日期、有效期至
  - 业务员、报价币种
  - 商品明细（商品、数量、单价、折扣）
  - 报价金额、备注
  - 状态（草稿/已发送/已接受/已过期）
- **操作按钮**：
  - 新增报价、保存、发送
  - 转销售订单、打印报价单

#### 4.2 销售订单
- **主要字段**：
  - 订单编号、客户
  - 订单日期、交货日期
  - 业务员、销售类型
  - 收货地址、联系人、电话
  - 发货仓库、运费承担
  - 商品明细（商品、数量、单价、金额、库存占用）
  - 订单金额、优惠金额、实收金额
  - 订单状态（草稿/待审核/已确认/部分发货/已完成/已取消）
  - 制单人、审核人、审核时间
  - 收款状态（未收款/部分收款/已收清）
  - 备注、附件
- **操作按钮**：
  - 新增订单、保存、编辑
  - 提交审核、审核、反审核
  - 打印订单、导出Excel
  - 生成发货单、生成收款单
  - 关闭订单、作废订单

#### 4.3 销售发货
- **主要字段**：
  - 发货单号、销售订单号
  - 发货日期、仓库、发货人
  - 物流公司、运单号
  - 收货信息（地址、联系人、电话）
  - 商品明细（商品、应发数量、实发数量、批次号）
  - 发货状态（未发货/部分发货/全部发货）
  - 备注、附件
- **操作按钮**：
  - 新增发货单、保存
  - 确认发货、打印发货单
  - 打印出库单、导出Excel
  - 生成出库单、物流跟踪

#### 4.4 销售退货
- **主要字段**：
  - 退货单号、关联发货单
  - 客户、退货日期
  - 退货原因、退货类型
  - 商品明细（商品、退货数量、金额）
  - 退货金额、退款方式
  - 入库仓库、验收状态
- **操作按钮**：
  - 新增退货单、保存
  - 确认收货、生成入库单
  - 生成退款单

#### 4.5 客户对账
- **对账单**：
  - 对账期间、客户
  - 期初余额、期间销售
  - 期间收款、期末余额
  - 明细清单（订单、发货、收款）
- **操作按钮**：
  - 生成对账单、发送对账单
  - 确认对账、导出Excel

### 5. 库存管理
#### 5.1 入库管理
- **采购入库**：
  - 入库单号、关联收货单
  - 入库日期、仓库、操作员
  - 商品明细（商品、数量、批次、生产日期、有效期）
  - 入库类型、质检状态
  - 实际入库数量、差异
- **其他入库**：
  - 入库单号、入库类型（盘盈/调拨/退货）
  - 入库日期、仓库、操作员
  - 商品明细、入库原因
  - 审批状态、审批人
- **操作按钮**：
  - 新增入库单、保存、审核
  - 打印入库单、导出Excel
  - 取消入库

#### 5.2 出库管理
- **销售出库**：
  - 出库单号、关联发货单
  - 出库日期、仓库、操作员
  - 商品明细（商品、数量、批次）
  - 出库类型（销售/领用/报废）
- **其他出库**：
  - 出库单号、出库类型
  - 出库日期、仓库、操作员
  - 商品明细、出库原因
- **操作按钮**：
  - 新增出库单、保存、审核
  - 打印出库单、导出Excel

#### 5.3 库存查询
- **实时库存**：
  - 商品、仓库、库位
  - 实际库存、可用库存
  - 在途数量、待出库数量
  - 成本金额、库存金额
- **库存流水**：
  - 单据类型、单据号
  - 商品、数量、单价
  - 操作时间、操作人
- **批次库存**：
  - 批次号、生产日期
  - 有效期、库存数量
  - 库位信息

#### 5.4 库存盘点
- **盘点任务**：
  - 任务编号、盘点范围
  - 盘点仓库、盘点时间
  - 负责人、参与人
  - 盘点状态（未开始/进行中/已完成）
- **盘点单**：
  - 盘点单号、仓库
  - 商品明细（账面数量、实盘数量、差异数量）
  - 差异原因、处理方式
- **操作按钮**：
  - 创建盘点任务、生成盘点单
  - 录入实盘数、确认盘点结果
  - 生成盘盈盘亏单、导出盘点报告

#### 5.5 库存预警
- **预警设置**：
  - 商品、仓库
  - 最高库存、最低库存
  - 安全库存、有效期预警天数
- **预警列表**：
  - 预警类型（低库存/高库存/临期）
  - 商品、当前库存、预警值
  - 处理状态、处理人

#### 5.6 库存调拨
- **调拨单**：
  - 调拨单号、调出仓库、调入仓库
  - 调拨日期、申请人、审批人
  - 商品明细（商品、调拨数量）
  - 调拨原因、状态
- **操作按钮**：
  - 新增调拨单、提交审批
  - 执行调拨、确认收货

### 6. 财务管理
#### 6.1 应收管理
- **收款单**：
  - 收款单号、客户
  - 收款日期、收款方式
  - 关联订单、收款金额
  - 折扣金额、实收金额
  - 收款人、备注
- **应收账款**：
  - 客户、期初余额
  - 本期应收、本期收款
  - 期末余额、账龄
- **操作按钮**：
  - 新增收款单、核销应收
  - 打印收款单、导出账龄表

#### 6.2 应付管理
- **付款单**：
  - 付款单号、供应商
  - 付款日期、付款方式
  - 关联订单、付款金额
  - 折扣金额、实付金额
  - 付款人、备注
- **应付账款**：
  - 供应商、期初余额
  - 本期应付、本期付款
  - 期末余额、账龄
- **操作按钮**：
  - 新增付款单、核销应付
  - 打印付款单、导出账龄表

#### 6.3 成本核算
- **入库成本**：
  - 自动核算（移动平均/先进先出）
  - 手工调整成本
- **出库成本**：
  - 成本计算方式
  - 成本结转
- **成本报表**：
  - 入库成本明细
  - 出库成本明细
  - 库存成本汇总

#### 6.4 费用管理
- **费用类型**：
  - 类型名称、费用科目
  - 是否需要审批
- **费用单据**：
  - 费用单号、费用类型
  - 发生日期、费用金额
  - 经手人、报销人
  - 审批状态、审批人
- **操作按钮**：
  - 新增费用、提交审批
  - 审批、报销

### 7. 报表中心
#### 7.1 销售报表
- **销售统计**：
  - 销售汇总（按日/周/月/年）
  - 商品销售排行
  - 业务员销售业绩
  - 客户销售分析
- **销售明细**：
  - 销售订单明细
  - 发货明细
  - 回款明细

#### 7.2 采购报表
- **采购统计**：
  - 采购汇总（按时间）
  - 供应商采购分析
  - 商品采购分析
  - 采购成本分析
- **采购明细**：
  - 采购订单明细
  - 收货明细
  - 付款明细

#### 7.3 库存报表
- **库存分析**：
  - 库存汇总（分类/仓库）
  - 库存周转率
  - 呆滞料分析
  - 库存账龄分析
- **出入库明细**：
  - 入库明细汇总
  - 出库明细汇总

#### 7.4 财务报表
- **利润表**：
  - 营业收入、营业成本
  - 毛利、毛利率
  - 期间费用、净利润
- **资金报表**：
  - 现金流量
  - 应收应付账龄
  - 收支明细

### 8. 客户关系管理（CRM）
#### 8.1 线索管理
- **线索来源**：
  - 来源类型（网络推广/展会/电话营销/客户介绍/广告投放/其他）
  - 渠道细分（具体推广渠道、展会名称等）
  - 来源追踪码
- **线索列表**：
  - 线索编号、线索名称
  - 联系人、联系电话、微信
  - 预计需求、预算金额
  - 预计成交时间、意向等级（A/B/C/D级）
  - 所属行业、公司规模
  - 省份、城市、详细地址
  - 负责人、协同人
  - 状态（待跟进/跟进中/已转化/已流失/已无效）
  - 首次接触时间、最后跟进时间
  - 跟进次数、备注
- **操作按钮**：
  - 新增线索、编辑、删除
  - 分配负责人、转移线索
  - 转化为客户
  - 导入、导出
  - 批量分配、批量转化

#### 8.2 商机管理
- **商机阶段**：
  - 阶段定义（初步接洽/需求分析/方案报价/谈判协商/合同审核/赢单/输单）
  - 阶段顺序、阶段预计天数
  - 赢单率配置
- **商机列表**：
  - 商机编号、商机名称
  - 客户、关联联系人
  - 商机金额、预计成交日期
  - 商机来源、商机类型（新客户/老客户/追加销售）
  - 销售阶段、阶段停留天数
  - 负责人、协同人
  - 竞争对手信息
  - 赢单概率、预计佣金
  - 下一步行动、下次跟进时间
  - 创建时间、最后更新时间
  - 状态（进行中/已赢单/已输单/已暂停）
  - 赢单/输单原因、备注
- **操作按钮**：
  - 新增商机、编辑、删除
  - 推进阶段、阶段回退
  - 标记赢单/输单
  - 关联销售订单
  - 导入、导出
  - 商机看板视图（按阶段展示）

#### 8.3 客户联系人管理
- **联系人列表**：
  - 联系人编号、客户
  - 姓名、职位、部门
  - 手机、电话、微信、邮箱
  - 性别、生日
  - 决策角色（决策者/影响者/执行者/商务对接）
  - 婚姻状况、爱好
  - 负责人
  - 首要联系人（是否主要对接人）
  - 状态（在职/离职）
  - 备注、自定义字段
- **操作按钮**：
  - 新增联系人、编辑、删除
  - 查看跟进记录
  - 发送邮件/短信
  - 导入、导出

#### 8.4 客户跟进记录
- **跟进方式**：
  - 方式类型（电话/微信/上门拜访/邮件/短信/其他）
  - 方式图标、颜色标识
- **跟进记录**：
  - 记录编号、客户
  - 联系人、商机（如有关联）
  - 跟进方式、跟进时间
  - 跟进人
  - 跟进主题、跟进内容
  - 下次跟进时间、下次跟进计划
  - 跟进结果（有意向/待考虑/无意向/已成交/已流失）
  - 客户反馈、客户需求
  - 关联附件（图片、文档、录音）
  - 提醒设置（是否需要提醒）
  - 创建时间
- **操作按钮**：
  - 新增跟进、编辑、删除
  - 快捷跟进模板
  - 转化为任务
  - 导出
  - 语音转文字
- **跟进看板**：
  - 今日待跟进客户
  - 逾期未跟进客户
  - 近期需要回访客户
  - 跟进热力图（客户互动频率）

#### 8.5 客户公海池
- **公海规则**：
  - 自动回收规则（N天未跟进自动回收到公海）
  - 客户分配上限（每人最多持有客户数）
  - 领取规则（每天可领取数量）
  - 客户保护期（新客户N天内不可被其他人领取）
- **公海客户列表**：
  - 客户编号、客户名称
  - 行业、地区
  - 预计需求、预算金额
  - 最后跟进时间、跟进次数
  - 原负责人、回收原因
  - 在公海池天数
  - 客户等级、意向度
- **操作按钮**：
  - 领取客户、批量领取
  - 分配客户、批量分配
  - 查看客户详情
  - 导出

#### 8.6 客户画像与标签
- **客户标签**：
  - 系统标签（自动打标）
    - 消费能力标签（高价值/中价值/低价值）
    - 活跃度标签（活跃/一般/沉睡/流失）
    - 购买偏好标签（价格敏感/品质追求/服务导向）
    - 生命周期标签（新客户/成长期/成熟期/衰退期）
  - 自定义标签（手动打标）
    - 行业标签、区域标签
    - 产品偏好标签、活动偏好标签
- **客户画像**：
  - 基础画像（年龄、性别、地区、行业）
  - 消费画像（消费金额、消费频次、客单价）
  - 行为画像（购买时间偏好、付款方式偏好、沟通偏好）
  - 社交画像（微信绑定、关注公众号）
  - 价值画像（RFM模型分析、客户价值等级）
- **操作按钮**：
  - 手动打标签、批量打标签
  - 标签管理（新增、编辑、删除标签）
  - 查看画像详情
  - 按标签筛选客户

#### 8.7 客户服务管理
- **服务工单**：
  - 工单编号、工单标题
  - 客户、联系人
  - 工单类型（咨询/投诉/建议/售后/维修）
  - 优先级（紧急/高/中/低）
  - 工单状态（待处理/处理中/待客户确认/已关闭/已撤销）
  - 处理人、处理部门
  - 工单来源（电话/邮件/网站/APP/转接）
  - 关联订单、关联产品
  - 问题描述、处理方案
  - 客户满意度、客户评价
  - 创建时间、完成时间
  - 工作时长统计
- **服务记录**：
  - 记录编号、工单
  - 处理人、处理时间
  - 处理内容、处理结果
  - 关联附件
  - 内部备注
- **操作按钮**：
  - 新增工单、编辑、删除
  - 分配工单、转派工单
  - 关闭工单、重新打开
  - 关联知识库
  - 满意度回访
  - 导入、导出

#### 8.8 客户回访管理
- **回访计划**：
  - 计划编号、计划名称
  - 回访类型（新客户回访/售后回访/节日回访/生日回访/投诉回访）
  - 回访方式（电话/微信/上门）
  - 计划回访时间
  - 执行人
  - 回访对象筛选条件
  - 回访模板、回访问题
  - 状态（待执行/执行中/已完成/已取消）
- **回访记录**：
  - 记录编号、回访计划
  - 客户、联系人
  - 回访时间、回访人
  - 回访方式
  - 回访问题及回答
  - 客户满意度、客户反馈
  - 后续跟进计划
  - 关联录音（如有）
  - 创建时间
- **操作按钮**：
  - 新增回访计划、批量生成回访计划
  - 执行回访、记录回访结果
  - 暂停回访、取消回访
  - 导入、导出
  - 回访统计分析

#### 8.9 CRM统计分析
- **销售漏斗分析**：
  - 各阶段商机数量
  - 各阶段商机金额
  - 阶段转化率
  - 平均停留时长
  - 赢单率趋势
- **线索分析**：
  - 线索来源分布
  - 线索转化率
  - 线索转化周期
  - 各渠道ROI分析
- **客户分析**：
  - 客户增长趋势
  - 客户活跃度分析
  - 客户价值分析（ABC分类）
  - 客户流失分析
  - 客户地区分布
- **跟进分析**：
  - 跟进量统计
  - 跟进及时率
  - 跟进效果分析
  - 销售人员工作量统计
- **业绩排行**：
  - 新增客户排行
  - 销售额排行
  - 跟进次数排行
  - 赢单率排行

### 9. 生产管理（建材行业特色）
#### 9.1 生产计划管理
- **生产工单**：
  - 工单编号、工单名称
  - 生产类型（自产/委外加工）
  - 关联销售订单、关联客户
  - 产品、计划数量、完成数量
  - 计划开工时间、计划完工时间
  - 实际开工时间、实际完工时间
  - 生产车间、生产线
  - 负责人、状态
  - 领料状态、入库状态
  - 备注、附件
- **工序管理**：
  - 工序编号、工序名称
  - 所属产品、工序顺序
  - 工序类型（主要工序/辅助工序）
  - 标准工时、计件单价
  - 工艺要求、质量标准
  - 所需设备、所需技能
- **生产派工**：
  - 派工单号、生产工单
  - 工序、派工数量
  - 派工人员、派工设备
  - 计划开工、计划完工
  - 实际开工、实际完工
  - 完工数量、合格数量、报废数量
  - 工时统计、计件工资
- **操作按钮**：
  - 新增工单、编辑、删除
  - 工序配置、派工
  - 开始生产、暂停生产、完成生产
  - 领料、报工、质检
  - 打印工单、导出

#### 9.2 物料需求管理
- **BOM管理**：
  - BOM编号、BOM名称
  - 产品、版本号
  - 生效日期、失效日期
  - 状态（草稿/正式/失效）
  - 审核人、审核时间
- **BOM明细**：
  - 父项产品、子项物料
  - 用量、损耗率
  - 层级、序号
  - 替代物料
  - 是否关键件
- **物料需求计划**：
  - 计划编号、计划类型
  - 计划周期、计划日期
  - 产品、计划数量
  - 库存数量、在途数量
  - 需求数量、建议采购数量
  - 建议到货时间
  - 计划状态、执行状态
- **操作按钮**：
  - 新增BOM、BOM复制、BOM版本升级
  - 计算物料需求、生成采购申请
  - 导入、导出

#### 9.3 委外加工管理
- **委外订单**：
  - 订单编号、委外厂商
  - 委外类型（来料加工/包工包料）
  - 产品、委外数量
  - 交货日期、收货仓库
  - 原料明细（发料数量、退料数量）
  - 加工费、运输费
  - 订单金额、付款状态
  - 订单状态、审核状态
  - 业务员、制单/审核人
- **委外发料**：
  - 发料单号、委外订单
  - 发料日期、仓库
  - 物料明细、发料数量
  - 领料人、发料人
  - 备注
- **委外收货**：
  - 收货单号、委外订单
  - 收货日期、仓库
  - 产品明细、收货数量
  - 合格数量、不合格数量
  - 收货人、验收人
  - 备注
- **委外退货**：
  - 退货单号、关联收货单
  - 退货日期、厂商
  - 退货原因、退货明细
  - 退货数量、退款金额
  - 审批状态
- **操作按钮**：
  - 新增订单、生成发料单、生成收货单
  - 审核、反审核
  - 打印、导出

#### 9.4 生产报表
- **生产统计**：
  - 生产进度统计
  - 产量统计（按日/周/月）
  - 工时统计
  - 良品率统计
- **物料分析**：
  - 物料消耗分析
  - 领料/退料明细
  - 委外加工统计
- **设备分析**：
  - 设备利用率
  - 设备故障统计
  - 维修保养记录

### 10. 售后管理
#### 10.1 售后服务
- **维修申请**：
  - 申请单号、客户
  - 产品、故障描述
  - 购买日期、保修状态
  - 上门地址、联系人、电话
  - 申请时间、期望服务时间
  - 服务类型（上门维修/返厂维修/远程指导）
  - 优先级、状态
  - 服务人员、服务时间
  - 故障原因、解决方案
  - 更换配件、维修费用
  - 客户满意度
- **配件管理**：
  - 配件编码、配件名称
  - 适用产品、配件类型
  - 库存数量、安全库存
  - 成本价、销售价
  - 供应商
- **服务统计**：
  - 维修数量统计
  - 故障类型分析
  - 服务响应时间
  - 客户满意度统计
- **操作按钮**：
  - 新增申请、分配服务人员
  - 开始服务、完成服务
  - 配件出库、费用结算
  - 满意度回访
  - 导入、导出

#### 10.2 质量管理
- **质检方案**：
  - 方案编号、方案名称
  - 适用产品、检验类型
  - 检验项目、检验标准
  - 抽检比例、合格标准
  - 状态
- **检验记录**：
  - 记录编号、检验类型
  - 关联单据（采购/生产/委外）
  - 产品、批次号
  - 检验数量、合格数量、不合格数量
  - 不合格原因、处理方式
  - 检验员、检验时间
  - 检验结果、质检报告
- **质量追溯**：
  - 批次号、产品
  - 生产日期、供应商
  - 质检记录、销售记录
  - 不合格处理记录
- **操作按钮**：
  - 新增方案、执行质检
  - 不合格品处理
  - 质检报告打印
  - 批次追溯查询

### 11. 系统设置
#### 11.1 企业信息
- **基本信息**：
  - 企业名称、简称、Logo
  - 联系方式、地址
  - 银行账户信息
- **系统参数**：
  - 编码规则（商品、客户、单据）
  - 小数位数、货币符号
  - 库存计算方式

#### 11.2 用户管理
- **部门管理**：
  - 部门名称、上级部门
  - 部门负责人、联系方式
- **角色管理**：
  - 角色名称、权限配置
  - 数据权限设置
- **用户管理**：
  - 用户账号、姓名、部门
  - 角色、权限、状态
  - 登录限制、操作权限

#### 11.3 审批流程
- **流程配置**：
  - 流程名称、适用单据
  - 审批节点、审批方式
  - 条件设置
- **审批记录**：
  - 单据类型、申请时间
  - 审批人、审批结果
  - 审批意见

#### 11.4 打印模板
- **模板管理**：
  - 模板类型、模板名称
  - 适用单据类型
  - 模板设计器（可视化拖拽设计）
  - 支持自定义字段、条码、二维码
  - 打印机配置
- **系统模板**：
  - 销售订单、发货单、出库单
  - 采购订单、收货单、入库单
  - 报价单、对账单
  - 产品标签、物流标签
- **操作按钮**：
  - 新增模板、编辑模板
  - 预览、打印测试
  - 启用/禁用、设为默认

#### 11.5 消息通知
- **通知规则**：
  - 通知类型（审批通知/预警通知/提醒通知）
  - 触发条件
  - 通知方式（站内信/邮件/短信/微信/钉钉）
  - 接收人员（可配置动态接收人）
- **消息模板**：
  - 模板名称、模板类型
  - 模板内容（支持变量）
  - 发送方式
- **通知记录**：
  - 通知内容、接收人
  - 发送时间、发送状态
  - 阅读时间、阅读状态
- **操作按钮**：
  - 新增规则、新增模板
  - 测试发送
  - 查看记录

#### 11.6 附件管理
- **附件配置**：
  - 附件类型（图片/文档/视频/音频）
  - 单据类型关联
  - 是否必填、上传数量限制
  - 文件大小限制、格式限制
  - 存储路径配置
- **附件列表**：
  - 附件名称、文件类型
  - 文件大小、上传时间
  - 上传人
  - 关联单据
  - 预览、下载
- **操作按钮**：
  - 上传、下载
  - 预览、删除
  - 批量下载

### 12. AI应用（企业端）
#### 12.1 智能采购
- **需求预测**：
  - 基于历史销售数据预测采购需求
  - 考虑季节性因素、市场趋势
- **智能比价**：
  - 同一商品多家供应商价格对比
  - 推荐最优采购方案
- **采购建议**：
  - 库存不足自动提醒
  - 批量采购优化建议

#### 12.2 智能销售
- **客户画像**：
  - 客户购买行为分析
  - 客户价值评估
- **智能推荐**：
  - 相关商品推荐
  - 交叉销售建议
- **价格优化**：
  - 动态定价建议
  - 促销策略推荐
- **销售预测**：
  - 基于历史数据预测销售额
  - 区域销售趋势分析

#### 12.3 智能库存
- **库存优化**：
  - 安全库存建议
  - 库存结构优化
- **智能预警**：
  - 临期商品提醒
  - 滞销商品分析

#### 12.4 智能CRM
- **线索评分**：
  - AI评估线索质量
  - 推荐跟进优先级
- **商机预测**：
  - 赢单概率预测
  - 流失风险预警
- **智能跟进**：
  - 最佳跟进时间推荐
  - 跟进话术建议
- **客户细分**：
  - 基于行为自动分群
  - 精准营销策略推荐

#### 12.5 智能客服
- **智能问答**：
  - 自动回答常见问题
  - 7x24小时在线服务
- **工单分类**：
  - 自动识别问题类型
  - 智能分配处理人
- **知识推荐**：
  - 相似问题解决方案
  - 知识库自动更新

## 四、移动端功能设计

### 1. 登录认证
- 手机号/账号登录
- 密码登录、验证码登录
- 记住密码、自动登录
- 忘记密码（手机验证）

### 2. 首页
- **待办事项**：
  - 待审批单据数量
  - 今日任务提醒
- **快捷功能**：
  - 扫码入库、扫码出库
  - 新建订单、快速盘点
- **数据概览**：
  - 今日销售、今日采购
  - 待办事项、消息提醒

### 3. 扫码功能
- **扫码入库**：
  - 扫描商品条码
  - 输入数量、选择仓库
  - 确认入库
- **扫码出库**：
  - 扫描出库单
  - 扫描商品条码
  - 确认出库
- **商品查询**：
  - 扫码查看商品信息
  - 查看库存数量
  - 查看价格信息

### 4. CRM移动功能
- **客户管理**：
  - 客户列表、客户详情
  - 快速添加客户、编辑客户
  - 客户定位（地图查看）
  - 拨打电话、发送微信
- **线索跟进**：
  - 线索列表、线索详情
  - 线索转化
  - 快速添加线索
- **商机管理**：
  - 商机列表、商机详情
  - 阶段推进
  - 赢单/输单标记
- **跟进记录**：
  - 快速添加跟进记录
  - 语音录入（语音转文字）
  - 拍照上传
  - 跟进提醒
- **外勤打卡**：
  - 客户拜访打卡
  - 签到/签退
  - 拍照定位
  - 拜访轨迹记录

### 5. 单据处理
- **审批中心**：
  - 待审批单据列表
  - 查看详情、批准/驳回
  - 审批意见填写
- **我的单据**：
  - 我申请的单据
  - 单据状态跟踪
  - 单据详情查看

### 6. 消息中心
- **系统消息**：
  - 系统公告、更新通知
- **业务消息**：
  - 单据审批通知
  - 库存预警提醒
  - 跟进提醒
- **互动消息**：
  - 客户留言、供应商消息

### 7. 我的
- **个人信息**：
  - 基本信息、修改密码
- **常用功能**：
  - 收藏功能、使用统计
- **系统设置**：
  - 消息通知、清除缓存
- **帮助反馈**：
  - 使用帮助、意见反馈

## 五、数据库表设计

### 1. 平台端数据库表

#### 1.1 SaaS企业管理相关表

```sql
-- SaaS企业信息表
CREATE TABLE saas_tenant (
    tenant_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '租户ID',
    tenant_code VARCHAR(50) NOT NULL UNIQUE COMMENT '企业编码',
    tenant_name VARCHAR(200) NOT NULL COMMENT '企业名称',
    tenant_short_name VARCHAR(100) COMMENT '企业简称',
    unified_credit_code VARCHAR(50) COMMENT '统一社会信用代码',
    legal_person VARCHAR(50) COMMENT '法人代表',
    contact_person VARCHAR(50) NOT NULL COMMENT '联系人',
    contact_phone VARCHAR(20) NOT NULL COMMENT '联系电话',
    email VARCHAR(100) COMMENT '邮箱',
    address VARCHAR(500) COMMENT '地址',
    business_scope TEXT COMMENT '经营范围',
    industry_type VARCHAR(100) COMMENT '行业类型',
    logo_url VARCHAR(500) COMMENT '企业Logo地址',
    business_license_url VARCHAR(500) COMMENT '营业执照地址',
    tenant_status TINYINT DEFAULT 0 COMMENT '企业状态:0试用 1正式 2暂停 3注销',
    package_id BIGINT COMMENT '套餐ID',
    expire_time DATETIME COMMENT '到期时间',
    database_name VARCHAR(100) COMMENT '数据库名称',
    storage_used DECIMAL(20,2) DEFAULT 0 COMMENT '已用存储空间(MB)',
    user_count INT DEFAULT 0 COMMENT '用户数量',
    last_login_time DATETIME COMMENT '最后登录时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    del_flag CHAR(1) DEFAULT '0' COMMENT '删除标志'
) COMMENT='SaaS企业信息表';

-- SaaS套餐表
CREATE TABLE saas_package (
    package_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '套餐ID',
    package_name VARCHAR(100) NOT NULL COMMENT '套餐名称',
    package_code VARCHAR(50) NOT NULL UNIQUE COMMENT '套餐编码',
    package_type TINYINT NOT NULL COMMENT '套餐类型:0基础版 1专业版 2企业版',
    month_fee DECIMAL(10,2) DEFAULT 0 COMMENT '月费',
    year_fee DECIMAL(10,2) DEFAULT 0 COMMENT '年费',
    trial_days INT DEFAULT 0 COMMENT '试用天数',
    max_users INT DEFAULT 0 COMMENT '最大用户数',
    max_storage DECIMAL(20,2) DEFAULT 0 COMMENT '最大存储空间(MB)',
    api_limit INT DEFAULT 0 COMMENT 'API调用次数限制',
    permissions TEXT COMMENT '功能权限(JSON格式)',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    sort_order INT DEFAULT 0 COMMENT '排序',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='SaaS套餐表';

-- SaaS账单表
CREATE TABLE saas_bill (
    bill_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '账单ID',
    bill_no VARCHAR(50) NOT NULL UNIQUE COMMENT '账单号',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    tenant_name VARCHAR(200) COMMENT '租户名称',
    package_id BIGINT COMMENT '套餐ID',
    package_name VARCHAR(100) COMMENT '套餐名称',
    bill_type TINYINT NOT NULL COMMENT '账单类型:0套餐费 1增值服务 2流量费',
    billing_cycle VARCHAR(50) COMMENT '计费周期',
    start_date DATE COMMENT '开始日期',
    end_date DATE COMMENT '结束日期',
    original_amount DECIMAL(10,2) NOT NULL COMMENT '原始金额',
    discount_amount DECIMAL(10,2) DEFAULT 0 COMMENT '优惠金额',
    actual_amount DECIMAL(10,2) NOT NULL COMMENT '实付金额',
    pay_status TINYINT DEFAULT 0 COMMENT '支付状态:0未支付 1已支付 2已退款',
    pay_time DATETIME COMMENT '支付时间',
    pay_method VARCHAR(50) COMMENT '支付方式',
    invoice_status TINYINT DEFAULT 0 COMMENT '发票状态:0未开 1已开',
    invoice_no VARCHAR(100) COMMENT '发票号',
    create_time DATETIME COMMENT '创建时间',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='SaaS账单表';

-- SaaS交易流水表
CREATE TABLE saas_transaction (
    trans_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '交易ID',
    trans_no VARCHAR(50) NOT NULL UNIQUE COMMENT '交易流水号',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    trans_type TINYINT NOT NULL COMMENT '交易类型:0充值 1消费 2退款',
    amount DECIMAL(10,2) NOT NULL COMMENT '交易金额',
    balance_before DECIMAL(10,2) DEFAULT 0 COMMENT '交易前余额',
    balance_after DECIMAL(10,2) DEFAULT 0 COMMENT '交易后余额',
    pay_method VARCHAR(50) COMMENT '支付方式',
    related_id BIGINT COMMENT '关联ID(如账单ID)',
    trans_time DATETIME COMMENT '交易时间',
    create_time DATETIME COMMENT '创建时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='SaaS交易流水表';
```

### 2. 企业端数据库表

#### 2.1 基础数据表

```sql
-- 商品分类表
CREATE TABLE erp_product_category (
    category_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '分类ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    category_code VARCHAR(50) NOT NULL COMMENT '分类编码',
    category_name VARCHAR(100) NOT NULL COMMENT '分类名称',
    parent_id BIGINT DEFAULT 0 COMMENT '父分类ID',
    level INT DEFAULT 1 COMMENT '分类层级',
    full_path VARCHAR(500) COMMENT '完整路径',
    sort_order INT DEFAULT 0 COMMENT '排序',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='商品分类表';

-- 商品表
CREATE TABLE erp_product (
    product_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '商品ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    product_code VARCHAR(50) NOT NULL COMMENT '商品编码',
    product_name VARCHAR(200) NOT NULL COMMENT '商品名称',
    product_short_name VARCHAR(100) COMMENT '商品简称',
    category_id BIGINT COMMENT '分类ID',
    brand VARCHAR(100) COMMENT '品牌',
    model VARCHAR(100) COMMENT '规格型号',
    unit_id BIGINT COMMENT '主单位ID',
    weight DECIMAL(10,3) DEFAULT 0 COMMENT '重量',
    volume DECIMAL(10,3) DEFAULT 0 COMMENT '体积',
    purchase_price DECIMAL(10,2) DEFAULT 0 COMMENT '采购价',
    sale_price DECIMAL(10,2) DEFAULT 0 COMMENT '销售价',
    sale_price_levels TEXT COMMENT '多级价格(JSON)',
    min_stock DECIMAL(10,2) DEFAULT 0 COMMENT '最低库存',
    max_stock DECIMAL(10,2) DEFAULT 0 COMMENT '最高库存',
    safe_stock DECIMAL(10,2) DEFAULT 0 COMMENT '安全库存',
    stock_warning_days INT DEFAULT 0 COMMENT '临期预警天数',
    product_images TEXT COMMENT '商品图片(JSON)',
    description TEXT COMMENT '商品描述',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    is_batch_manage TINYINT DEFAULT 0 COMMENT '是否批次管理',
    is_sn_manage TINYINT DEFAULT 0 COMMENT '是否序列号管理',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_code (tenant_id, product_code)
) COMMENT='商品表';

-- 供应商表
CREATE TABLE erp_supplier (
    supplier_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '供应商ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    supplier_code VARCHAR(50) NOT NULL COMMENT '供应商编码',
    supplier_name VARCHAR(200) NOT NULL COMMENT '供应商名称',
    contact_person VARCHAR(50) COMMENT '联系人',
    contact_phone VARCHAR(20) COMMENT '联系电话',
    email VARCHAR(100) COMMENT '邮箱',
    address VARCHAR(500) COMMENT '地址',
    bank_name VARCHAR(100) COMMENT '开户行',
    bank_account VARCHAR(50) COMMENT '银行账号',
    tax_number VARCHAR(50) COMMENT '税号',
    credit_level VARCHAR(10) COMMENT '信用等级',
    payment_term INT DEFAULT 0 COMMENT '账期天数',
    credit_limit DECIMAL(10,2) DEFAULT 0 COMMENT '信用额度',
    used_credit DECIMAL(10,2) DEFAULT 0 COMMENT '已用额度',
    total_purchase DECIMAL(10,2) DEFAULT 0 COMMENT '累计采购金额',
    last_purchase_date DATETIME COMMENT '最近采购时间',
    status TINYINT DEFAULT 0 COMMENT '状态:0正常 1暂停合作',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_code (tenant_id, supplier_code)
) COMMENT='供应商表';

-- 客户表
CREATE TABLE erp_customer (
    customer_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '客户ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    customer_code VARCHAR(50) NOT NULL COMMENT '客户编码',
    customer_name VARCHAR(200) NOT NULL COMMENT '客户名称',
    contact_person VARCHAR(50) COMMENT '联系人',
    contact_phone VARCHAR(20) COMMENT '联系电话',
    email VARCHAR(100) COMMENT '邮箱',
    address VARCHAR(500) COMMENT '地址',
    bank_name VARCHAR(100) COMMENT '开户行',
    bank_account VARCHAR(50) COMMENT '银行账号',
    tax_number VARCHAR(50) COMMENT '税号',
    customer_type TINYINT DEFAULT 0 COMMENT '客户类型:0批发 1零售',
    payment_term INT DEFAULT 0 COMMENT '账期天数',
    price_level VARCHAR(10) COMMENT '价格级别',
    credit_limit DECIMAL(10,2) DEFAULT 0 COMMENT '信用额度',
    used_credit DECIMAL(10,2) DEFAULT 0 COMMENT '已用额度',
    total_sales DECIMAL(10,2) DEFAULT 0 COMMENT '累计销售额',
    ar_amount DECIMAL(10,2) DEFAULT 0 COMMENT '应收金额',
    last_sale_date DATETIME COMMENT '最近购买时间',
    purchase_frequency INT DEFAULT 0 COMMENT '购买频次',
    status TINYINT DEFAULT 0 COMMENT '状态:0正常 1暂停 2黑名单',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_code (tenant_id, customer_code)
) COMMENT='客户表';

-- 仓库表
CREATE TABLE erp_warehouse (
    warehouse_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '仓库ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    warehouse_code VARCHAR(50) NOT NULL COMMENT '仓库编码',
    warehouse_name VARCHAR(100) NOT NULL COMMENT '仓库名称',
    warehouse_type TINYINT DEFAULT 0 COMMENT '仓库类型:0主仓 1分仓 2虚拟仓',
    address VARCHAR(500) COMMENT '仓库地址',
    manager_id BIGINT COMMENT '负责人ID',
    manager_name VARCHAR(50) COMMENT '负责人姓名',
    manager_phone VARCHAR(20) COMMENT '联系电话',
    capacity DECIMAL(10,2) DEFAULT 0 COMMENT '容量',
    used_capacity DECIMAL(10,2) DEFAULT 0 COMMENT '已用容量',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    is_default TINYINT DEFAULT 0 COMMENT '是否默认',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='仓库表';

-- 单位表
CREATE TABLE erp_unit (
    unit_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '单位ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    unit_name VARCHAR(50) NOT NULL COMMENT '单位名称',
    unit_symbol VARCHAR(10) NOT NULL COMMENT '单位符号',
    group_id BIGINT COMMENT '单位组ID',
    conversion_rate DECIMAL(10,4) DEFAULT 1 COMMENT '换算率',
    is_base TINYINT DEFAULT 0 COMMENT '是否基本单位',
    sort_order INT DEFAULT 0 COMMENT '排序',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='单位表';
```

#### 2.2 采购管理表

```sql
-- 采购申请表
CREATE TABLE erp_purchase_request (
    request_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '申请单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    request_no VARCHAR(50) NOT NULL COMMENT '申请单号',
    request_dept VARCHAR(100) COMMENT '申请部门',
    requester_id BIGINT COMMENT '申请人ID',
    requester_name VARCHAR(50) COMMENT '申请人',
    request_date DATE NOT NULL COMMENT '申请日期',
    expect_date DATE COMMENT '期望到货日期',
    total_amount DECIMAL(10,2) DEFAULT 0 COMMENT '总金额',
    request_reason TEXT COMMENT '申请原因',
    approval_status TINYINT DEFAULT 0 COMMENT '审批状态:0草稿 1待审批 2已通过 3已拒绝',
    approver_id BIGINT COMMENT '审批人ID',
    approver_name VARCHAR(50) COMMENT '审批人',
    approval_time DATETIME COMMENT '审批时间',
    approval_comment TEXT COMMENT '审批意见',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, request_no)
) COMMENT='采购申请表';

-- 采购申请明细表
CREATE TABLE erp_purchase_request_detail (
    detail_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '明细ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    request_id BIGINT NOT NULL COMMENT '申请单ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    product_code VARCHAR(50) COMMENT '商品编码',
    product_name VARCHAR(200) COMMENT '商品名称',
    unit_name VARCHAR(20) COMMENT '单位',
    quantity DECIMAL(10,2) NOT NULL COMMENT '数量',
    unit_price DECIMAL(10,2) DEFAULT 0 COMMENT '单价',
    amount DECIMAL(10,2) DEFAULT 0 COMMENT '金额',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='采购申请明细表';

-- 采购订单表
CREATE TABLE erp_purchase_order (
    order_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '订单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    order_no VARCHAR(50) NOT NULL COMMENT '订单编号',
    supplier_id BIGINT NOT NULL COMMENT '供应商ID',
    supplier_code VARCHAR(50) COMMENT '供应商编码',
    supplier_name VARCHAR(200) COMMENT '供应商名称',
    order_date DATE NOT NULL COMMENT '订单日期',
    expect_date DATE COMMENT '期望到货日期',
    salesman_id BIGINT COMMENT '业务员ID',
    salesman_name VARCHAR(50) COMMENT '业务员',
    payment_term INT DEFAULT 0 COMMENT '付款条件(天数)',
    warehouse_id BIGINT COMMENT '收货仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    freight_bearer VARCHAR(20) COMMENT '运费承担方',
    total_amount DECIMAL(10,2) DEFAULT 0 COMMENT '订单金额',
    discount_amount DECIMAL(10,2) DEFAULT 0 COMMENT '优惠金额',
    actual_amount DECIMAL(10,2) DEFAULT 0 COMMENT '实付金额',
    order_status TINYINT DEFAULT 0 COMMENT '订单状态:0草稿 1待审核 2已确认 3部分收货 4已完成 5已取消',
    payment_status TINYINT DEFAULT 0 COMMENT '付款状态:0未付款 1部分付款 2已付清',
    maker_id BIGINT COMMENT '制单人ID',
    maker_name VARCHAR(50) COMMENT '制单人',
    checker_id BIGINT COMMENT '审核人ID',
    checker_name VARCHAR(50) COMMENT '审核人',
    check_time DATETIME COMMENT '审核时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, order_no)
) COMMENT='采购订单表';

-- 采购订单明细表
CREATE TABLE erp_purchase_order_detail (
    detail_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '明细ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    order_id BIGINT NOT NULL COMMENT '订单ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    product_code VARCHAR(50) COMMENT '商品编码',
    product_name VARCHAR(200) COMMENT '商品名称',
    unit_name VARCHAR(20) COMMENT '单位',
    quantity DECIMAL(10,2) NOT NULL COMMENT '数量',
    unit_price DECIMAL(10,2) NOT NULL COMMENT '单价',
    amount DECIMAL(10,2) NOT NULL COMMENT '金额',
    tax_rate DECIMAL(5,2) DEFAULT 0 COMMENT '税率',
    tax_amount DECIMAL(10,2) DEFAULT 0 COMMENT '税额',
    received_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '已收数量',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='采购订单明细表';
```

#### 2.3 销售管理表

```sql
-- 销售报价表
CREATE TABLE erp_sale_quote (
    quote_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '报价单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    quote_no VARCHAR(50) NOT NULL COMMENT '报价单号',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_code VARCHAR(50) COMMENT '客户编码',
    customer_name VARCHAR(200) COMMENT '客户名称',
    quote_date DATE NOT NULL COMMENT '报价日期',
    valid_date DATE COMMENT '有效期至',
    salesman_id BIGINT COMMENT '业务员ID',
    salesman_name VARCHAR(50) COMMENT '业务员',
    currency VARCHAR(10) DEFAULT 'CNY' COMMENT '币种',
    total_amount DECIMAL(10,2) DEFAULT 0 COMMENT '报价金额',
    quote_status TINYINT DEFAULT 0 COMMENT '状态:0草稿 1已发送 2已接受 3已过期',
    maker_id BIGINT COMMENT '制单人ID',
    maker_name VARCHAR(50) COMMENT '制单人',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, quote_no)
) COMMENT='销售报价表';

-- 销售订单表
CREATE TABLE erp_sale_order (
    order_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '订单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    order_no VARCHAR(50) NOT NULL COMMENT '订单编号',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_code VARCHAR(50) COMMENT '客户编码',
    customer_name VARCHAR(200) COMMENT '客户名称',
    order_date DATE NOT NULL COMMENT '订单日期',
    delivery_date DATE COMMENT '交货日期',
    salesman_id BIGINT COMMENT '业务员ID',
    salesman_name VARCHAR(50) COMMENT '业务员',
    sale_type VARCHAR(20) DEFAULT 'NORMAL' COMMENT '销售类型',
    delivery_address VARCHAR(500) COMMENT '收货地址',
    contact_person VARCHAR(50) COMMENT '联系人',
    contact_phone VARCHAR(20) COMMENT '联系电话',
    warehouse_id BIGINT COMMENT '发货仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    freight_bearer VARCHAR(20) COMMENT '运费承担方',
    total_amount DECIMAL(10,2) DEFAULT 0 COMMENT '订单金额',
    discount_amount DECIMAL(10,2) DEFAULT 0 COMMENT '优惠金额',
    actual_amount DECIMAL(10,2) DEFAULT 0 COMMENT '实收金额',
    order_status TINYINT DEFAULT 0 COMMENT '订单状态:0草稿 1待审核 2已确认 3部分发货 4已完成 5已取消',
    payment_status TINYINT DEFAULT 0 COMMENT '收款状态:0未收款 1部分收款 2已收清',
    maker_id BIGINT COMMENT '制单人ID',
    maker_name VARCHAR(50) COMMENT '制单人',
    checker_id BIGINT COMMENT '审核人ID',
    checker_name VARCHAR(50) COMMENT '审核人',
    check_time DATETIME COMMENT '审核时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, order_no)
) COMMENT='销售订单表';

-- 销售订单明细表
CREATE TABLE erp_sale_order_detail (
    detail_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '明细ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    order_id BIGINT NOT NULL COMMENT '订单ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    product_code VARCHAR(50) COMMENT '商品编码',
    product_name VARCHAR(200) COMMENT '商品名称',
    unit_name VARCHAR(20) COMMENT '单位',
    quantity DECIMAL(10,2) NOT NULL COMMENT '数量',
    unit_price DECIMAL(10,2) NOT NULL COMMENT '单价',
    discount_rate DECIMAL(5,2) DEFAULT 0 COMMENT '折扣率',
    amount DECIMAL(10,2) NOT NULL COMMENT '金额',
    tax_rate DECIMAL(5,2) DEFAULT 0 COMMENT '税率',
    tax_amount DECIMAL(10,2) DEFAULT 0 COMMENT '税额',
    allocated_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '已分配数量',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='销售订单明细表';
```

#### 2.4 库存管理表

```sql
-- 库存主表
CREATE TABLE erp_inventory (
    inventory_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '库存ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    product_code VARCHAR(50) COMMENT '商品编码',
    product_name VARCHAR(200) COMMENT '商品名称',
    warehouse_id BIGINT NOT NULL COMMENT '仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    batch_no VARCHAR(50) COMMENT '批次号',
    unit_name VARCHAR(20) COMMENT '单位',
    quantity DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '实际库存',
    available_quantity DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '可用库存',
    allocated_quantity DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '已分配数量',
    on_way_quantity DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '在途数量',
    cost_price DECIMAL(10,2) DEFAULT 0 COMMENT '成本价',
    total_cost DECIMAL(10,2) DEFAULT 0 COMMENT '总成本',
    production_date DATE COMMENT '生产日期',
    expire_date DATE COMMENT '有效期',
    last_update_time DATETIME COMMENT '最后更新时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    UNIQUE KEY uk_tenant_product_warehouse_batch (tenant_id, product_id, warehouse_id, batch_no)
) COMMENT='库存主表';

-- 库存流水表
CREATE TABLE erp_inventory_flow (
    flow_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '流水ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    bill_type VARCHAR(20) NOT NULL COMMENT '单据类型',
    bill_no VARCHAR(50) NOT NULL COMMENT '单据号',
    bill_date DATE NOT NULL COMMENT '单据日期',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    product_code VARCHAR(50) COMMENT '商品编码',
    product_name VARCHAR(200) COMMENT '商品名称',
    warehouse_id BIGINT NOT NULL COMMENT '仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    batch_no VARCHAR(50) COMMENT '批次号',
    in_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '入库数量',
    out_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '出库数量',
    unit_price DECIMAL(10,2) DEFAULT 0 COMMENT '单价',
    balance_quantity DECIMAL(10,2) NOT NULL COMMENT '结存数量',
    cost_price DECIMAL(10,2) DEFAULT 0 COMMENT '成本价',
    operator_id BIGINT COMMENT '操作人ID',
    operator_name VARCHAR(50) COMMENT '操作人',
    create_time DATETIME COMMENT '创建时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='库存流水表';

-- 入库单表
CREATE TABLE erp_stock_in (
    in_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '入库单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    in_no VARCHAR(50) NOT NULL COMMENT '入库单号',
    bill_type VARCHAR(20) DEFAULT 'OTHER' COMMENT '入库类型',
    related_no VARCHAR(50) COMMENT '关联单据号',
    in_date DATE NOT NULL COMMENT '入库日期',
    warehouse_id BIGINT NOT NULL COMMENT '仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    operator_id BIGINT COMMENT '操作人ID',
    operator_name VARCHAR(50) COMMENT '操作人',
    total_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '总数量',
    total_amount DECIMAL(10,2) DEFAULT 0 COMMENT '总金额',
    check_status TINYINT DEFAULT 0 COMMENT '质检状态:0无需 1待检 2已检',
    status TINYINT DEFAULT 0 COMMENT '状态:0草稿 1已确认',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, in_no)
) COMMENT='入库单表';

-- 出库单表
CREATE TABLE erp_stock_out (
    out_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '出库单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    out_no VARCHAR(50) NOT NULL COMMENT '出库单号',
    bill_type VARCHAR(20) DEFAULT 'OTHER' COMMENT '出库类型',
    related_no VARCHAR(50) COMMENT '关联单据号',
    out_date DATE NOT NULL COMMENT '出库日期',
    warehouse_id BIGINT NOT NULL COMMENT '仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    operator_id BIGINT COMMENT '操作人ID',
    operator_name VARCHAR(50) COMMENT '操作人',
    total_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '总数量',
    total_amount DECIMAL(10,2) DEFAULT 0 COMMENT '总金额',
    status TINYINT DEFAULT 0 COMMENT '状态:0草稿 1已确认',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, out_no)
) COMMENT='出库单表';
```

#### 2.5 财务管理表

```sql
-- 应收账款表
CREATE TABLE erp_account_receivable (
    ar_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '应收ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_code VARCHAR(50) COMMENT '客户编码',
    customer_name VARCHAR(200) COMMENT '客户名称',
    bill_type VARCHAR(20) NOT NULL COMMENT '单据类型',
    bill_no VARCHAR(50) NOT NULL COMMENT '单据号',
    bill_date DATE NOT NULL COMMENT '单据日期',
    due_date DATE COMMENT '到期日期',
    original_amount DECIMAL(10,2) NOT NULL COMMENT '应收金额',
    received_amount DECIMAL(10,2) DEFAULT 0 COMMENT '已收金额',
    balance_amount DECIMAL(10,2) NOT NULL COMMENT '应收余额',
    aging_days INT DEFAULT 0 COMMENT '账龄天数',
    status TINYINT DEFAULT 0 COMMENT '状态:0未结清 1已结清',
    create_time DATETIME COMMENT '创建时间',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='应收账款表';

-- 应付账款表
CREATE TABLE erp_account_payable (
    ap_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '应付ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    supplier_id BIGINT NOT NULL COMMENT '供应商ID',
    supplier_code VARCHAR(50) COMMENT '供应商编码',
    supplier_name VARCHAR(200) COMMENT '供应商名称',
    bill_type VARCHAR(20) NOT NULL COMMENT '单据类型',
    bill_no VARCHAR(50) NOT NULL COMMENT '单据号',
    bill_date DATE NOT NULL COMMENT '单据日期',
    due_date DATE COMMENT '到期日期',
    original_amount DECIMAL(10,2) NOT NULL COMMENT '应付金额',
    paid_amount DECIMAL(10,2) DEFAULT 0 COMMENT '已付金额',
    balance_amount DECIMAL(10,2) NOT NULL COMMENT '应付余额',
    aging_days INT DEFAULT 0 COMMENT '账龄天数',
    status TINYINT DEFAULT 0 COMMENT '状态:0未结清 1已结清',
    create_time DATETIME COMMENT '创建时间',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='应付账款表';

-- 收款单表
CREATE TABLE erp_receipt (
    receipt_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '收款单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    receipt_no VARCHAR(50) NOT NULL COMMENT '收款单号',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    receipt_date DATE NOT NULL COMMENT '收款日期',
    receipt_method VARCHAR(20) COMMENT '收款方式',
    original_amount DECIMAL(10,2) NOT NULL COMMENT '应收金额',
    discount_amount DECIMAL(10,2) DEFAULT 0 COMMENT '折扣金额',
    actual_amount DECIMAL(10,2) NOT NULL COMMENT '实收金额',
    cashier_id BIGINT COMMENT '出纳ID',
    cashier_name VARCHAR(50) COMMENT '出纳',
    status TINYINT DEFAULT 0 COMMENT '状态:0草稿 1已确认',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, receipt_no)
) COMMENT='收款单表';

-- 付款单表
CREATE TABLE erp_payment (
    payment_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '付款单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    payment_no VARCHAR(50) NOT NULL COMMENT '付款单号',
    supplier_id BIGINT NOT NULL COMMENT '供应商ID',
    supplier_name VARCHAR(200) COMMENT '供应商名称',
    payment_date DATE NOT NULL COMMENT '付款日期',
    payment_method VARCHAR(20) COMMENT '付款方式',
    original_amount DECIMAL(10,2) NOT NULL COMMENT '应付金额',
    discount_amount DECIMAL(10,2) DEFAULT 0 COMMENT '折扣金额',
    actual_amount DECIMAL(10,2) NOT NULL COMMENT '实付金额',
    payer_id BIGINT COMMENT '付款人ID',
    payer_name VARCHAR(50) COMMENT '付款人',
    status TINYINT DEFAULT 0 COMMENT '状态:0草稿 1已确认',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, payment_no)
) COMMENT='付款单表';
```

#### 2.6 系统相关表

```sql
-- 企业信息表
CREATE TABLE erp_company_info (
    info_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '信息ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    company_name VARCHAR(200) NOT NULL COMMENT '企业名称',
    company_short_name VARCHAR(100) COMMENT '企业简称',
    logo_url VARCHAR(500) COMMENT 'Logo地址',
    address VARCHAR(500) COMMENT '地址',
    contact_phone VARCHAR(20) COMMENT '联系电话',
    email VARCHAR(100) COMMENT '邮箱',
    website VARCHAR(200) COMMENT '网站',
    bank_name VARCHAR(100) COMMENT '开户行',
    bank_account VARCHAR(50) COMMENT '银行账号',
    tax_number VARCHAR(50) COMMENT '税号',
    legal_person VARCHAR(50) COMMENT '法人代表',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='企业信息表';

-- 系统参数表
CREATE TABLE erp_system_config (
    config_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '配置ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    config_group VARCHAR(50) COMMENT '配置分组',
    config_key VARCHAR(100) NOT NULL COMMENT '配置键',
    config_value TEXT COMMENT '配置值',
    config_type VARCHAR(20) DEFAULT 'STRING' COMMENT '配置类型',
    description VARCHAR(500) COMMENT '描述',
    is_system TINYINT DEFAULT 0 COMMENT '是否系统配置',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    UNIQUE KEY uk_tenant_key (tenant_id, config_key)
) COMMENT='系统参数表';
```

#### 2.7 客户关系管理（CRM）表

```sql
-- 线索表
CREATE TABLE crm_lead (
    lead_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '线索ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    lead_no VARCHAR(50) NOT NULL COMMENT '线索编号',
    lead_name VARCHAR(200) NOT NULL COMMENT '线索名称',
    contact_person VARCHAR(50) COMMENT '联系人',
    contact_phone VARCHAR(20) COMMENT '联系电话',
    wechat VARCHAR(100) COMMENT '微信',
    expected_demand TEXT COMMENT '预计需求',
    budget_amount DECIMAL(10,2) DEFAULT 0 COMMENT '预算金额',
    expected_deal_date DATE COMMENT '预计成交时间',
    intent_level VARCHAR(10) DEFAULT 'C' COMMENT '意向等级:A/B/C/D',
    industry VARCHAR(100) COMMENT '所属行业',
    company_size VARCHAR(50) COMMENT '公司规模',
    province VARCHAR(50) COMMENT '省份',
    city VARCHAR(50) COMMENT '城市',
    address VARCHAR(500) COMMENT '详细地址',
    source_type VARCHAR(20) COMMENT '来源类型',
    source_detail VARCHAR(200) COMMENT '渠道细分',
    source_code VARCHAR(100) COMMENT '来源追踪码',
    owner_id BIGINT COMMENT '负责人ID',
    owner_name VARCHAR(50) COMMENT '负责人',
    collaborator_ids TEXT COMMENT '协同人ID列表',
    status TINYINT DEFAULT 0 COMMENT '状态:0待跟进 1跟进中 2已转化 3已流失 4已无效',
    first_contact_time DATETIME COMMENT '首次接触时间',
    last_follow_time DATETIME COMMENT '最后跟进时间',
    follow_count INT DEFAULT 0 COMMENT '跟进次数',
    converted_customer_id BIGINT COMMENT '转化后的客户ID',
    converted_time DATETIME COMMENT '转化时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, lead_no)
) COMMENT='线索表';

-- 商机表
CREATE TABLE crm_opportunity (
    opportunity_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '商机ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    opportunity_no VARCHAR(50) NOT NULL COMMENT '商机编号',
    opportunity_name VARCHAR(200) NOT NULL COMMENT '商机名称',
    customer_id BIGINT COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    contact_id BIGINT COMMENT '联系人ID',
    contact_name VARCHAR(50) COMMENT '联系人',
    opportunity_amount DECIMAL(10,2) DEFAULT 0 COMMENT '商机金额',
    expected_deal_date DATE COMMENT '预计成交日期',
    source_type VARCHAR(20) COMMENT '商机来源',
    opportunity_type VARCHAR(20) COMMENT '商机类型',
    stage VARCHAR(50) NOT NULL COMMENT '销售阶段',
    stage_days INT DEFAULT 0 COMMENT '阶段停留天数',
    owner_id BIGINT COMMENT '负责人ID',
    owner_name VARCHAR(50) COMMENT '负责人',
    collaborator_ids TEXT COMMENT '协同人ID列表',
    competitor TEXT COMMENT '竞争对手信息',
    win_probability DECIMAL(5,2) DEFAULT 0 COMMENT '赢单概率',
    expected_commission DECIMAL(10,2) DEFAULT 0 COMMENT '预计佣金',
    next_action TEXT COMMENT '下一步行动',
    next_follow_time DATETIME COMMENT '下次跟进时间',
    status TINYINT DEFAULT 0 COMMENT '状态:0进行中 1已赢单 2已输单 3已暂停',
    won_lost_reason TEXT COMMENT '赢单/输单原因',
    related_order_id BIGINT COMMENT '关联销售订单ID',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, opportunity_no)
) COMMENT='商机表';

-- 商机阶段配置表
CREATE TABLE crm_stage_config (
    stage_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '阶段ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    stage_code VARCHAR(50) NOT NULL COMMENT '阶段编码',
    stage_name VARCHAR(50) NOT NULL COMMENT '阶段名称',
    stage_order INT NOT NULL COMMENT '阶段顺序',
    expected_days INT DEFAULT 0 COMMENT '预计天数',
    win_probability DECIMAL(5,2) DEFAULT 0 COMMENT '赢单概率',
    is_default TINYINT DEFAULT 0 COMMENT '是否默认',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='商机阶段配置表';

-- 客户联系人表
CREATE TABLE crm_contact (
    contact_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '联系人ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    contact_no VARCHAR(50) NOT NULL COMMENT '联系人编号',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    name VARCHAR(50) NOT NULL COMMENT '姓名',
    position VARCHAR(100) COMMENT '职位',
    department VARCHAR(100) COMMENT '部门',
    mobile VARCHAR(20) COMMENT '手机',
    phone VARCHAR(20) COMMENT '电话',
    wechat VARCHAR(100) COMMENT '微信',
    email VARCHAR(100) COMMENT '邮箱',
    gender TINYINT COMMENT '性别:0男 1女 2未知',
    birthday DATE COMMENT '生日',
    decision_role VARCHAR(20) COMMENT '决策角色:决策者/影响者/执行者/商务对接',
    marital_status VARCHAR(20) COMMENT '婚姻状况',
    hobbies TEXT COMMENT '爱好',
    is_primary TINYINT DEFAULT 0 COMMENT '是否首要联系人',
    owner_id BIGINT COMMENT '负责人ID',
    status TINYINT DEFAULT 0 COMMENT '状态:0在职 1离职',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, contact_no)
) COMMENT='客户联系人表';

-- 跟进记录表
CREATE TABLE crm_follow_record (
    record_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '记录ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    record_no VARCHAR(50) NOT NULL COMMENT '记录编号',
    customer_id BIGINT COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    contact_id BIGINT COMMENT '联系人ID',
    contact_name VARCHAR(50) COMMENT '联系人',
    opportunity_id BIGINT COMMENT '商机ID',
    opportunity_name VARCHAR(200) COMMENT '商机名称',
    follow_type VARCHAR(20) NOT NULL COMMENT '跟进方式',
    follow_time DATETIME NOT NULL COMMENT '跟进时间',
    follower_id BIGINT NOT NULL COMMENT '跟进人ID',
    follower_name VARCHAR(50) COMMENT '跟进人',
    follow_subject VARCHAR(200) COMMENT '跟进主题',
    follow_content TEXT COMMENT '跟进内容',
    next_follow_time DATETIME COMMENT '下次跟进时间',
    next_plan TEXT COMMENT '下次跟进计划',
    follow_result VARCHAR(20) COMMENT '跟进结果',
    customer_feedback TEXT COMMENT '客户反馈',
    customer_demand TEXT COMMENT '客户需求',
    attachments TEXT COMMENT '关联附件JSON',
    is_remind TINYINT DEFAULT 0 COMMENT '是否需要提醒',
    remind_time DATETIME COMMENT '提醒时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    UNIQUE KEY uk_tenant_no (tenant_id, record_no)
) COMMENT='跟进记录表';

-- 客户公海池表
CREATE TABLE crm_customer_pool (
    pool_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '池ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    original_owner_id BIGINT COMMENT '原负责人ID',
    original_owner_name VARCHAR(50) COMMENT '原负责人',
    reclaim_reason VARCHAR(200) COMMENT '回收原因',
    pool_days INT DEFAULT 0 COMMENT '在公海池天数',
    last_follow_time DATETIME COMMENT '最后跟进时间',
    follow_count INT DEFAULT 0 COMMENT '跟进次数',
    customer_level VARCHAR(10) COMMENT '客户等级',
    intent_level VARCHAR(10) COMMENT '意向度',
    is_claimed TINYINT DEFAULT 0 COMMENT '是否已领取',
    claimed_time DATETIME COMMENT '领取时间',
    claimed_by BIGINT COMMENT '领取人ID',
    claimed_name VARCHAR(50) COMMENT '领取人',
    create_time DATETIME COMMENT '创建时间',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='客户公海池表';

-- 客户标签表
CREATE TABLE crm_customer_tag (
    tag_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '标签ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    tag_name VARCHAR(50) NOT NULL COMMENT '标签名称',
    tag_type VARCHAR(20) NOT NULL COMMENT '标签类型:system/system_auto/custom',
    tag_category VARCHAR(50) COMMENT '标签分类',
    tag_color VARCHAR(20) COMMENT '标签颜色',
    sort_order INT DEFAULT 0 COMMENT '排序',
    usage_count INT DEFAULT 0 COMMENT '使用次数',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='客户标签表';

-- 客户标签关联表
CREATE TABLE crm_customer_tag_relation (
    relation_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '关联ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    tag_id BIGINT NOT NULL COMMENT '标签ID',
    tagged_by BIGINT COMMENT '打标人ID',
    tagged_time DATETIME COMMENT '打标时间',
    UNIQUE KEY uk_tenant_customer_tag (tenant_id, customer_id, tag_id)
) COMMENT='客户标签关联表';

-- 服务工单表
CREATE TABLE crm_service_ticket (
    ticket_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '工单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    ticket_no VARCHAR(50) NOT NULL COMMENT '工单编号',
    ticket_title VARCHAR(200) NOT NULL COMMENT '工单标题',
    customer_id BIGINT COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    contact_id BIGINT COMMENT '联系人ID',
    contact_name VARCHAR(50) COMMENT '联系人',
    ticket_type VARCHAR(20) NOT NULL COMMENT '工单类型',
    priority VARCHAR(20) DEFAULT 'MEDIUM' COMMENT '优先级:URGENT/HIGH/MEDIUM/LOW',
    status TINYINT DEFAULT 0 COMMENT '状态:0待处理 1处理中 2待客户确认 3已关闭 4已撤销',
    handler_id BIGINT COMMENT '处理人ID',
    handler_name VARCHAR(50) COMMENT '处理人',
    handle_dept_id BIGINT COMMENT '处理部门ID',
    handle_dept_name VARCHAR(100) COMMENT '处理部门',
    source_type VARCHAR(20) COMMENT '工单来源',
    related_order_id BIGINT COMMENT '关联订单ID',
    related_order_no VARCHAR(50) COMMENT '关联订单号',
    related_product_id BIGINT COMMENT '关联产品ID',
    related_product_name VARCHAR(200) COMMENT '关联产品',
    problem_desc TEXT COMMENT '问题描述',
    solution TEXT COMMENT '处理方案',
    satisfaction TINYINT COMMENT '客户满意度:1-5分',
    customer_comment TEXT COMMENT '客户评价',
    create_time DATETIME COMMENT '创建时间',
    finish_time DATETIME COMMENT '完成时间',
    work_duration INT DEFAULT 0 COMMENT '工作时长(分钟)',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, ticket_no)
) COMMENT='服务工单表';

-- 服务记录表
CREATE TABLE crm_service_record (
    record_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '记录ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    ticket_id BIGINT NOT NULL COMMENT '工单ID',
    handler_id BIGINT COMMENT '处理人ID',
    handler_name VARCHAR(50) COMMENT '处理人',
    handle_time DATETIME COMMENT '处理时间',
    handle_content TEXT COMMENT '处理内容',
    handle_result TEXT COMMENT '处理结果',
    attachments TEXT COMMENT '关联附件JSON',
    internal_remark TEXT COMMENT '内部备注',
    create_time DATETIME COMMENT '创建时间'
) COMMENT='服务记录表';

-- 回访计划表
CREATE TABLE crm_return_visit_plan (
    plan_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '计划ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    plan_no VARCHAR(50) NOT NULL COMMENT '计划编号',
    plan_name VARCHAR(200) NOT NULL COMMENT '计划名称',
    visit_type VARCHAR(20) NOT NULL COMMENT '回访类型',
    visit_method VARCHAR(20) COMMENT '回访方式:电话/微信/上门',
    planned_visit_time DATE COMMENT '计划回访时间',
    executor_id BIGINT COMMENT '执行人ID',
    executor_name VARCHAR(50) COMMENT '执行人',
    filter_conditions TEXT COMMENT '筛选条件JSON',
    visit_template_id BIGINT COMMENT '回访模板ID',
    visit_questions TEXT COMMENT '回访问题JSON',
    status TINYINT DEFAULT 0 COMMENT '状态:0待执行 1执行中 2已完成 3已取消',
    total_count INT DEFAULT 0 COMMENT '总客户数',
    completed_count INT DEFAULT 0 COMMENT '已完成数',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, plan_no)
) COMMENT='回访计划表';

-- 回访记录表
CREATE TABLE crm_return_visit_record (
    record_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '记录ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    plan_id BIGINT COMMENT '回访计划ID',
    customer_id BIGINT NOT NULL COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    contact_id BIGINT COMMENT '联系人ID',
    contact_name VARCHAR(50) COMMENT '联系人',
    visit_time DATETIME COMMENT '回访时间',
    visitor_id BIGINT COMMENT '回访人ID',
    visitor_name VARCHAR(50) COMMENT '回访人',
    visit_method VARCHAR(20) COMMENT '回访方式',
    visit_questions TEXT COMMENT '回访问题及答案JSON',
    satisfaction TINYINT COMMENT '客户满意度:1-5分',
    customer_feedback TEXT COMMENT '客户反馈',
    next_plan TEXT COMMENT '后续跟进计划',
    recording_url VARCHAR(500) COMMENT '关联录音地址',
    attachments TEXT COMMENT '关联附件JSON',
    create_time DATETIME COMMENT '创建时间'
) COMMENT='回访记录表';
```

#### 2.8 生产管理表

```sql
-- 生产工单表
CREATE TABLE mes_production_order (
    order_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '工单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    order_no VARCHAR(50) NOT NULL COMMENT '工单编号',
    order_name VARCHAR(200) COMMENT '工单名称',
    production_type TINYINT DEFAULT 0 COMMENT '生产类型:0自产 1委外加工',
    related_sale_order_id BIGINT COMMENT '关联销售订单ID',
    related_sale_order_no VARCHAR(50) COMMENT '关联销售订单号',
    customer_id BIGINT COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    product_id BIGINT NOT NULL COMMENT '产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    plan_quantity DECIMAL(10,2) NOT NULL COMMENT '计划数量',
    completed_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '完成数量',
    qualified_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '合格数量',
    defective_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '报废数量',
    plan_start_time DATETIME COMMENT '计划开工时间',
    plan_end_time DATETIME COMMENT '计划完工时间',
    actual_start_time DATETIME COMMENT '实际开工时间',
    actual_end_time DATETIME COMMENT '实际完工时间',
    workshop_id BIGINT COMMENT '生产车间ID',
    workshop_name VARCHAR(100) COMMENT '生产车间',
    production_line_id BIGINT COMMENT '生产线ID',
    production_line_name VARCHAR(100) COMMENT '生产线',
    owner_id BIGINT COMMENT '负责人ID',
    owner_name VARCHAR(50) COMMENT '负责人',
    status TINYINT DEFAULT 0 COMMENT '状态:0未开始 1生产中 2已暂停 3已完成 4已关闭',
    material_status TINYINT DEFAULT 0 COMMENT '领料状态:0未领料 1部分领料 2已领料',
    stock_status TINYINT DEFAULT 0 COMMENT '入库状态:0未入库 1部分入库 2已入库',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, order_no)
) COMMENT='生产工单表';

-- 工序配置表
CREATE TABLE mes_process_config (
    process_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '工序ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    process_code VARCHAR(50) NOT NULL COMMENT '工序编码',
    process_name VARCHAR(100) NOT NULL COMMENT '工序名称',
    product_id BIGINT COMMENT '产品ID',
    process_order INT NOT NULL COMMENT '工序顺序',
    process_type VARCHAR(20) DEFAULT 'MAIN' COMMENT '工序类型:MAIN-主要工序 AUX-辅助工序',
    standard_hours DECIMAL(10,2) DEFAULT 0 COMMENT '标准工时',
    piece_price DECIMAL(10,2) DEFAULT 0 COMMENT '计件单价',
    process_requirement TEXT COMMENT '工艺要求',
    quality_standard TEXT COMMENT '质量标准',
    required_equipment TEXT COMMENT '所需设备JSON',
    required_skills TEXT COMMENT '所需技能JSON',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_code (tenant_id, process_code)
) COMMENT='工序配置表';

-- 生产派工表
CREATE TABLE mes_production_dispatch (
    dispatch_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '派工ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    dispatch_no VARCHAR(50) NOT NULL COMMENT '派工单号',
    production_order_id BIGINT NOT NULL COMMENT '生产工单ID',
    production_order_no VARCHAR(50) COMMENT '工单编号',
    process_id BIGINT NOT NULL COMMENT '工序ID',
    process_name VARCHAR(100) COMMENT '工序名称',
    dispatch_quantity DECIMAL(10,2) NOT NULL COMMENT '派工数量',
    worker_id BIGINT COMMENT '派工人员ID',
    worker_name VARCHAR(50) COMMENT '派工人员',
    equipment_id BIGINT COMMENT '派工设备ID',
    equipment_name VARCHAR(100) COMMENT '派工设备',
    plan_start_time DATETIME COMMENT '计划开工',
    plan_end_time DATETIME COMMENT '计划完工',
    actual_start_time DATETIME COMMENT '实际开工',
    actual_end_time DATETIME COMMENT '实际完工',
    completed_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '完工数量',
    qualified_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '合格数量',
    defective_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '报废数量',
    work_hours DECIMAL(10,2) DEFAULT 0 COMMENT '工时统计',
    piece_wage DECIMAL(10,2) DEFAULT 0 COMMENT '计件工资',
    status TINYINT DEFAULT 0 COMMENT '状态:0未开始 1进行中 2已完成',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, dispatch_no)
) COMMENT='生产派工表';

-- BOM表
CREATE TABLE mes_bom (
    bom_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT 'BOMID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    bom_no VARCHAR(50) NOT NULL COMMENT 'BOM编号',
    bom_name VARCHAR(200) NOT NULL COMMENT 'BOM名称',
    product_id BIGINT NOT NULL COMMENT '产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    version VARCHAR(20) COMMENT '版本号',
    effective_date DATE COMMENT '生效日期',
    expiry_date DATE COMMENT '失效日期',
    status TINYINT DEFAULT 0 COMMENT '状态:0草稿 1正式 2失效',
    checker_id BIGINT COMMENT '审核人ID',
    checker_name VARCHAR(50) COMMENT '审核人',
    check_time DATETIME COMMENT '审核时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, bom_no)
) COMMENT='BOM表';

-- BOM明细表
CREATE TABLE mes_bom_detail (
    detail_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '明细ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    bom_id BIGINT NOT NULL COMMENT 'BOMID',
    parent_product_id BIGINT NOT NULL COMMENT '父项产品ID',
    child_material_id BIGINT NOT NULL COMMENT '子项物料ID',
    material_code VARCHAR(50) COMMENT '物料编码',
    material_name VARCHAR(200) COMMENT '物料名称',
    quantity DECIMAL(10,4) NOT NULL COMMENT '用量',
    loss_rate DECIMAL(5,2) DEFAULT 0 COMMENT '损耗率',
    level_num INT DEFAULT 1 COMMENT '层级',
    sort_order INT DEFAULT 0 COMMENT '序号',
    alternative_material_id BIGINT COMMENT '替代物料ID',
    is_key_part TINYINT DEFAULT 0 COMMENT '是否关键件',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间'
) COMMENT='BOM明细表';

-- 物料需求计划表
CREATE TABLE mes_mrp_plan (
    plan_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '计划ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    plan_no VARCHAR(50) NOT NULL COMMENT '计划编号',
    plan_type VARCHAR(20) COMMENT '计划类型',
    plan_cycle VARCHAR(20) COMMENT '计划周期',
    plan_date DATE COMMENT '计划日期',
    product_id BIGINT NOT NULL COMMENT '产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    plan_quantity DECIMAL(10,2) NOT NULL COMMENT '计划数量',
    stock_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '库存数量',
    on_way_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '在途数量',
    required_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '需求数量',
    suggest_purchase_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '建议采购数量',
    suggest_arrival_date DATE COMMENT '建议到货时间',
    status TINYINT DEFAULT 0 COMMENT '计划状态:0待执行 1已执行',
    execute_status TINYINT DEFAULT 0 COMMENT '执行状态:0未执行 1部分执行 2已完成',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    UNIQUE KEY uk_tenant_no (tenant_id, plan_no)
) COMMENT='物料需求计划表';

-- 委外订单表
CREATE TABLE mes_subcontract_order (
    order_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '订单ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    order_no VARCHAR(50) NOT NULL COMMENT '订单编号',
    supplier_id BIGINT NOT NULL COMMENT '委外厂商ID',
    supplier_name VARCHAR(200) COMMENT '厂商名称',
    subcontract_type TINYINT DEFAULT 0 COMMENT '委外类型:0来料加工 1包工包料',
    product_id BIGINT NOT NULL COMMENT '产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    subcontract_quantity DECIMAL(10,2) NOT NULL COMMENT '委外数量',
    delivery_date DATE COMMENT '交货日期',
    warehouse_id BIGINT COMMENT '收货仓库ID',
    warehouse_name VARCHAR(100) COMMENT '仓库名称',
    processing_fee DECIMAL(10,2) DEFAULT 0 COMMENT '加工费',
    freight_fee DECIMAL(10,2) DEFAULT 0 COMMENT '运输费',
    order_amount DECIMAL(10,2) DEFAULT 0 COMMENT '订单金额',
    payment_status TINYINT DEFAULT 0 COMMENT '付款状态:0未付款 1部分付款 2已付清',
    order_status TINYINT DEFAULT 0 COMMENT '订单状态:0草稿 1待审核 2已确认 3部分收货 4已完成 5已取消',
    approval_status TINYINT DEFAULT 0 COMMENT '审核状态:0未审核 1已审核',
    salesman_id BIGINT COMMENT '业务员ID',
    salesman_name VARCHAR(50) COMMENT '业务员',
    maker_id BIGINT COMMENT '制单人ID',
    maker_name VARCHAR(50) COMMENT '制单人',
    checker_id BIGINT COMMENT '审核人ID',
    checker_name VARCHAR(50) COMMENT '审核人',
    check_time DATETIME COMMENT '审核时间',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, order_no)
) COMMENT='委外订单表';
```

#### 2.9 售后管理表

```sql
-- 维修申请表
CREATE TABLE aftersale_repair_request (
    request_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '申请ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    request_no VARCHAR(50) NOT NULL COMMENT '申请单号',
    customer_id BIGINT COMMENT '客户ID',
    customer_name VARCHAR(200) COMMENT '客户名称',
    contact_person VARCHAR(50) COMMENT '联系人',
    contact_phone VARCHAR(20) COMMENT '联系电话',
    product_id BIGINT COMMENT '产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    fault_description TEXT COMMENT '故障描述',
    buy_date DATE COMMENT '购买日期',
    warranty_status TINYINT DEFAULT 1 COMMENT '保修状态:0保外 1保内',
    service_address VARCHAR(500) COMMENT '上门地址',
    service_type VARCHAR(20) COMMENT '服务类型:上门维修/返厂维修/远程指导',
    request_time DATETIME COMMENT '申请时间',
    expected_service_time DATETIME COMMENT '期望服务时间',
    priority VARCHAR(20) DEFAULT 'MEDIUM' COMMENT '优先级:URGENT/HIGH/MEDIUM/LOW',
    status TINYINT DEFAULT 0 COMMENT '状态:0待分配 1已分配 2处理中 3已完成 4已取消',
    service_user_id BIGINT COMMENT '服务人员ID',
    service_user_name VARCHAR(50) COMMENT '服务人员',
    service_time DATETIME COMMENT '服务时间',
    fault_cause TEXT COMMENT '故障原因',
    solution TEXT COMMENT '解决方案',
    parts_used TEXT COMMENT '更换配件JSON',
    service_fee DECIMAL(10,2) DEFAULT 0 COMMENT '维修费用',
    satisfaction TINYINT COMMENT '客户满意度:1-5分',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_no (tenant_id, request_no)
) COMMENT='维修申请表';

-- 维修配件表
CREATE TABLE aftersale_repair_part (
    part_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '配件ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    part_code VARCHAR(50) NOT NULL COMMENT '配件编码',
    part_name VARCHAR(200) NOT NULL COMMENT '配件名称',
    applicable_products TEXT COMMENT '适用产品JSON',
    part_type VARCHAR(20) COMMENT '配件类型',
    specification VARCHAR(200) COMMENT '规格型号',
    unit VARCHAR(20) COMMENT '单位',
    cost_price DECIMAL(10,2) DEFAULT 0 COMMENT '成本价',
    sale_price DECIMAL(10,2) DEFAULT 0 COMMENT '销售价',
    stock_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '库存数量',
    safety_stock DECIMAL(10,2) DEFAULT 0 COMMENT '安全库存',
    supplier_id BIGINT COMMENT '供应商ID',
    supplier_name VARCHAR(200) COMMENT '供应商名称',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_code (tenant_id, part_code)
) COMMENT='维修配件表';

-- 质检方案表
CREATE TABLE qms_inspection_scheme (
    scheme_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '方案ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    scheme_code VARCHAR(50) NOT NULL COMMENT '方案编码',
    scheme_name VARCHAR(200) NOT NULL COMMENT '方案名称',
    product_id BIGINT COMMENT '适用产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    inspection_type VARCHAR(20) COMMENT '检验类型:IQC-来料检验 IPQC-过程检验 FQC-最终检验 OQC-出货检验',
    inspection_items TEXT COMMENT '检验项目JSON',
    sample_ratio DECIMAL(5,2) DEFAULT 100 COMMENT '抽检比例',
    qualified_standard DECIMAL(5,2) DEFAULT 100 COMMENT '合格标准',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注',
    UNIQUE KEY uk_tenant_code (tenant_id, scheme_code)
) COMMENT='质检方案表';

-- 质检记录表
CREATE TABLE qms_inspection_record (
    record_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '记录ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    record_no VARCHAR(50) NOT NULL COMMENT '记录编号',
    inspection_type VARCHAR(20) NOT NULL COMMENT '检验类型',
    related_bill_type VARCHAR(20) COMMENT '关联单据类型',
    related_bill_id BIGINT COMMENT '关联单据ID',
    related_bill_no VARCHAR(50) COMMENT '关联单据号',
    product_id BIGINT NOT NULL COMMENT '产品ID',
    product_code VARCHAR(50) COMMENT '产品编码',
    product_name VARCHAR(200) COMMENT '产品名称',
    batch_no VARCHAR(50) COMMENT '批次号',
    inspection_quantity DECIMAL(10,2) NOT NULL COMMENT '检验数量',
    qualified_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '合格数量',
    unqualified_quantity DECIMAL(10,2) DEFAULT 0 COMMENT '不合格数量',
    unqualified_reason TEXT COMMENT '不合格原因',
    handle_method TEXT COMMENT '处理方式',
    inspector_id BIGINT COMMENT '检验员ID',
    inspector_name VARCHAR(50) COMMENT '检验员',
    inspection_time DATETIME COMMENT '检验时间',
    inspection_result VARCHAR(20) COMMENT '检验结果:QUALIFIED-合格 UNQUALIFIED-不合格',
    report_url VARCHAR(500) COMMENT '质检报告地址',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    UNIQUE KEY uk_tenant_no (tenant_id, record_no)
) COMMENT='质检记录表';
```

### 3. AI应用相关表

```sql
-- AI模型配置表
CREATE TABLE ai_model_config (
    config_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '配置ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    model_name VARCHAR(100) NOT NULL COMMENT '模型名称',
    model_type VARCHAR(50) NOT NULL COMMENT '模型类型',
    api_url VARCHAR(500) COMMENT 'API地址',
    api_key VARCHAR(200) COMMENT 'API密钥',
    max_tokens INT DEFAULT 0 COMMENT '最大令牌数',
    temperature DECIMAL(3,2) DEFAULT 0.7 COMMENT '温度参数',
    cost_per_token DECIMAL(10,6) DEFAULT 0 COMMENT '每令牌成本',
    daily_limit INT DEFAULT 0 COMMENT '每日调用限制',
    status TINYINT DEFAULT 0 COMMENT '状态:0启用 1禁用',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    update_by VARCHAR(64) DEFAULT '' COMMENT '更新者',
    update_time DATETIME COMMENT '更新时间',
    remark VARCHAR(500) COMMENT '备注'
) COMMENT='AI模型配置表';

-- AI调用记录表
CREATE TABLE ai_call_log (
    log_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '日志ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    model_name VARCHAR(100) COMMENT '模型名称',
    call_type VARCHAR(50) COMMENT '调用类型',
    request_text TEXT COMMENT '请求文本',
    response_text TEXT COMMENT '响应文本',
    token_count INT DEFAULT 0 COMMENT '令牌数量',
    cost DECIMAL(10,6) DEFAULT 0 COMMENT '成本',
    response_time INT DEFAULT 0 COMMENT '响应时间(毫秒)',
    status TINYINT DEFAULT 0 COMMENT '状态:0成功 1失败',
    error_message TEXT COMMENT '错误信息',
    user_id BIGINT COMMENT '用户ID',
    call_time DATETIME COMMENT '调用时间'
) COMMENT='AI调用记录表';

-- AI预测任务表
CREATE TABLE ai_prediction_task (
    task_id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '任务ID',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    task_type VARCHAR(50) NOT NULL COMMENT '任务类型',
    task_name VARCHAR(200) COMMENT '任务名称',
    prediction_period VARCHAR(20) COMMENT '预测周期',
    target_date DATE COMMENT '目标日期',
    parameters TEXT COMMENT '预测参数(JSON)',
    result_data TEXT COMMENT '预测结果(JSON)',
    accuracy_rate DECIMAL(5,2) COMMENT '准确率',
    status TINYINT DEFAULT 0 COMMENT '状态:0待执行 1执行中 2已完成 3失败',
    create_by VARCHAR(64) DEFAULT '' COMMENT '创建者',
    create_time DATETIME COMMENT '创建时间',
    execute_time DATETIME COMMENT '执行时间',
    finish_time DATETIME COMMENT '完成时间',
    error_message TEXT COMMENT '错误信息'
) COMMENT='AI预测任务表';
```

## 六、AI大模型应用场景详细说明

### 1. 智能采购助手

#### 1.1 需求预测
- **功能描述**：基于历史销售数据、季节性因素、市场趋势等，使用AI模型预测未来商品采购需求
- **数据输入**：
  - 历史销售数据（过去1-3年）
  - 商品季节性特征
  - 市场价格趋势
  - 库存周转数据
  - 促销计划
- **AI输出**：
  - 未来1-12个月的商品需求预测
  - 建议采购数量和采购时间
  - 预测置信度
- **应用场景**：
  - 自动生成月度采购计划
  - 提前预警库存不足
  - 优化采购时机

#### 1.2 智能比价
- **功能描述**：自动对比多家供应商的报价，推荐最优采购方案
- **数据输入**：
  - 供应商报价单
  - 历史采购价格
  - 商品质量评分
  - 供应商信用评级
  - 物流成本
- **AI输出**：
  - 价格对比分析报告
  - 综合评分排序
  - 谈判建议
- **应用场景**：
  - 采购决策支持
  - 降低采购成本
  - 供应商管理

### 2. 智能销售助手

#### 2.1 客户画像分析
- **功能描述**：通过分析客户购买行为，构建客户画像，识别客户价值
- **数据输入**：
  - 客户基本信息
  - 购买历史记录
  - 访问行为数据
  - 客服沟通记录
- **AI输出**：
  - 客户价值评分
  - 购买偏好标签
  - 流失风险预警
  - 个性化推荐
- **应用场景**：
  - 客户分层管理
  - 精准营销
  - 客户挽留

#### 2.2 销售预测
- **功能描述**：预测未来销售额，辅助制定销售目标和策略
- **数据输入**：
  - 历史销售数据
  - 市场环境数据
  - 促销活动计划
  - 销售团队数据
- **AI输出**：
  - 未来销售额预测
  - 销售趋势分析
  - 目标分解建议
- **应用场景**：
  - 销售目标制定
  - 销售策略优化
  - 绩效考核依据

### 3. 智能库存管理

#### 3.1 库存优化建议
- **功能描述**：基于销售预测和库存成本，给出最优库存策略
- **数据输入**：
  - 销售预测数据
  - 供应商交付周期
  - 库存持有成本
  - 缺货损失成本
- **AI输出**：
  - 安全库存建议
  - 补货点建议
  - 经济订购批量
  - 库存结构优化
- **应用场景**：
  - 降低库存成本
  - 避免缺货风险
  - 提高库存周转率

#### 3.2 临期预警
- **功能描述**：自动识别临期商品，推荐促销方案
- **数据输入**：
  - 商品有效期
  - 当前库存
  - 销售速度
  - 促销效果数据
- **AI输出**：
  - 临期商品清单
  - 促销方案建议
  - 预计减少损失
- **应用场景**：
  - 减少过期损失
  - 优化促销活动
  - 提高客户满意度

### 4. 智能CRM

#### 4.1 线索评分
- **功能描述**：AI自动评估线索质量，推荐跟进优先级
- **数据输入**：
  - 线索基本信息（行业、规模、预算）
  - 历史转化数据
  - 跟进记录
  - 外部数据补充
- **AI输出**：
  - 线索质量评分（0-100分）
  - 转化概率预测
  - 推荐跟进策略
  - 优先级排序
- **应用场景**：
  - 自动线索筛选
  - 销售资源优化分配
  - 提高转化率

#### 4.2 商机预测
- **功能描述**：预测商机赢单概率，预警流失风险
- **数据输入**：
  - 商机阶段历史数据
  - 客户行为特征
  - 竞争对手信息
  - 市场环境数据
- **AI输出**：
  - 赢单概率预测
  - 预计成交时间
  - 流失风险等级
  - 赢单/输单原因分析
- **应用场景**：
  - 销售漏斗优化
  - 重点关注商机识别
  - 提前干预高风险商机

#### 4.3 智能跟进
- **功能描述**：推荐最佳跟进时间和话术
- **数据输入**：
  - 客户互动历史
  - 跟进效果数据
  - 客户行为模式
- **AI输出**：
  - 最佳跟进时间推荐
  - 跟进方式建议
  - 话术模板推荐
  - 跟进频率建议
- **应用场景**：
  - 提高跟进效率
  - 提升客户体验
  - 优化销售流程

#### 4.4 客户细分
- **功能描述**：基于客户行为自动分群，支持精准营销
- **数据输入**：
  - 客户交易数据
  - 行为数据
  - 属性数据
- **AI输出**：
  - 客户群体分类
  - 群体特征分析
  - 营销策略推荐
  - 产品推荐
- **应用场景**：
  - 精准营销活动
  - 差异化服务
  - 客户生命周期管理

### 5. 智能客服

#### 5.1 智能问答
- **功能描述**：自动回答常见问题，提供7x24小时服务
- **功能特点**：
  - 自然语言理解
  - 多轮对话支持
  - 知识库自动更新
  - 情感识别
- **应用场景**：
  - 售前咨询
  - 售后服务
  - 订单查询

#### 5.2 工单智能分类
- **功能描述**：自动识别问题类型，智能分配处理人
- **数据输入**：
  - 工单描述
  - 历史工单数据
  - 处理人专长
- **AI输出**：
  - 问题分类
  - 处理人推荐
  - 优先级评估
  - 相似工单推荐
- **应用场景**：
  - 工单自动分类
  - 智能路由
  - 提高处理效率

#### 5.3 知识推荐
- **功能描述**：推荐相似问题的解决方案
- **数据输入**：
  - 历史工单
  - 知识库文档
  - 解决方案效果
- **AI输出**：
  - 相似问题匹配
  - 解决方案推荐
  - 成功率评估
- **应用场景**：
  - 辅助客服处理
  - 提高解决率
  - 知识库完善

### 6. 智能风控

#### 6.1 信用评估
- **功能描述**：评估客户和供应商的信用风险
- **评估维度**：
  - 财务状况
  - 交易历史
  - 行业背景
  - 外部信用数据
- **应用场景**：
  - 授信决策
  - 交易风险预警
  - 催收策略制定

#### 6.2 异常检测
- **功能描述**：自动识别异常交易和操作
- **监控内容**：
  - 异常大额订单
  - 异常退货
  - 价格异常波动
  - 库存异常变动
- **应用场景**：
  - 防止欺诈
  - 操作风险控制
  - 数据质量监控

## 七、技术架构说明

### 1. 后端技术栈
- **框架**：Spring Boot 2.5.15
- **持久层**：MyBatis + MySQL 5.7
- **缓存**：Redis
- **认证授权**：JWT + Spring Security
- **API文档**：Swagger 3.0
- **定时任务**：Quartz
- **连接池**：Druid

### 2. 前端技术栈
- **PC端**：Vue 2.6 + Element UI
- **移动端**：UniApp（支持多端）
- **状态管理**：Vuex
- **HTTP库**：Axios
- **构建工具**：Vue CLI

### 3. AI集成
- **模型接口**：支持多种AI模型API
- **向量数据库**：存储商品特征向量
- **实时计算**：流式处理实时数据
- **离线计算**：批量训练和预测

### 4. 部署架构
- **容器化**：Docker
- **编排**：Kubernetes（可选）
- **负载均衡**：Nginx
- **监控**：Prometheus + Grafana
- **日志**：ELK Stack

## 八、非功能性需求

### 1. 性能需求
- **响应时间**：普通查询<2秒，复杂报表<10秒
- **并发支持**：1000+并发用户
- **数据处理**：支持千万级数据
- **可用性**：99.9%系统可用性

### 2. 安全需求
- **数据加密**：敏感数据加密存储
- **传输安全**：HTTPS传输
- **访问控制**：细粒度权限控制
- **审计日志**：完整的操作审计

### 3. 可扩展性
- **模块化设计**：松耦合模块设计
- **多租户支持**：基于数据库隔离
- **水平扩展**：支持服务器集群
- **插件机制**：支持功能扩展

## 九、系统特色

### 1. 建材行业特色
- **多规格管理**：支持瓷砖等商品的多规格管理
- **批次追踪**：完整的批次追踪体系
- **多单位转换**：灵活的单位换算
- **区域定价**：支持不同区域差异化定价

### 2. AI赋能
- **智能决策**：AI辅助经营决策
- **自动优化**：自动优化库存和采购
- **预测分析**：精准的需求和销售预测
- **智能客服**：提升客户服务体验

### 3. 移动优先
- **移动办公**：支持移动端审批和查询
- **扫码操作**：便捷的扫码入库出库
- **实时提醒**：重要事件实时推送
- **离线模式**：支持部分离线操作

## 十、总结

本方案设计了一套完整的ERP SaaS系统，覆盖了平台管理、企业运营、移动办公三个层面。系统充分考虑了建材行业的特点，特别是瓷砖领域的业务需求。通过引入AI大模型技术，系统能够提供智能化的决策支持，帮助企业提升运营效率，降低成本，实现数字化转型。需要适当增加AI大模型的应用，丰富的chart图表。

系统的模块化设计和标准化接口，保证了良好的可扩展性和维护性。同时，基于成熟的开源技术栈，降低了开发和运维成本，为中小企业提供了一套高性价比的ERP解决方案。

当前框架已经完成了多租户的平台管理等功能，后续只需要考虑业务功能实现，后端请尽量不要破环原框架代码,增加erp模块。数据库请直接操作。