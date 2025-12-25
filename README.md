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

### 8. 系统设置
#### 8.1 企业信息
- **基本信息**：
  - 企业名称、简称、Logo
  - 联系方式、地址
  - 银行账户信息
- **系统参数**：
  - 编码规则（商品、客户、单据）
  - 小数位数、货币符号
  - 库存计算方式

#### 8.2 用户管理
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

#### 8.3 审批流程
- **流程配置**：
  - 流程名称、适用单据
  - 审批节点、审批方式
  - 条件设置
- **审批记录**：
  - 单据类型、申请时间
  - 审批人、审批结果
  - 审批意见

### 9. AI应用（企业端）
#### 9.1 智能采购
- **需求预测**：
  - 基于历史销售数据预测采购需求
  - 考虑季节性因素、市场趋势
- **智能比价**：
  - 同一商品多家供应商价格对比
  - 推荐最优采购方案
- **采购建议**：
  - 库存不足自动提醒
  - 批量采购优化建议

#### 9.2 智能销售
- **客户画像**：
  - 客户购买行为分析
  - 客户价值评估
- **智能推荐**：
  - 相关商品推荐
  - 交叉销售建议
- **价格优化**：
  - 动态定价建议
  - 促销策略推荐

#### 9.3 智能库存
- **库存优化**：
  - 安全库存建议
  - 库存结构优化
- **智能预警**：
  - 临期商品提醒
  - 滞销商品分析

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

### 4. 单据处理
- **审批中心**：
  - 待审批单据列表
  - 查看详情、批准/驳回
  - 审批意见填写
- **我的单据**：
  - 我申请的单据
  - 单据状态跟踪
  - 单据详情查看

### 5. 消息中心
- **系统消息**：
  - 系统公告、更新通知
- **业务消息**：
  - 单据审批通知
  - 库存预警提醒
- **互动消息**：
  - 客户留言、供应商消息

### 6. 我的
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

### 4. 智能客服

#### 4.1 智能问答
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

#### 4.2 智能推荐
- **功能描述**：基于客户行为和偏好，推荐相关商品
- **数据输入**：
  - 浏览历史
  - 购买历史
  - 相似客户行为
  - 商品关联规则
- **AI输出**：
  - 个性化商品推荐
  - 搭配建议
  - 价格提醒
- **应用场景**：
  - 提升客单价
  - 改善购物体验
  - 增加复购率

### 5. 智能风控

#### 5.1 信用评估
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

#### 5.2 异常检测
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