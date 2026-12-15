# 基于SpringBoot+Vue的二手奢侈品鉴定与寄售交易系统

**项目编号** `NEW-024`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-024，基于SpringBoot+Vue的二手奢侈品鉴定与寄售交易系统」。具体材料以回复为准。

## 项目简介

建立「寄售申请—收货验货—鉴定出报告—定价上架—成交结算」的链路，鉴定报告结构化留档并随商品展示，成交后按比例结算给卖家，支持争议复检。

二手奢侈品交易最大的痛点是真假难辨，卖家想寄售但怕被压价，买家怕买到假货。鉴定师的意见散落在微信里，鉴定报告无法沉淀，平台也无法用数据证明自己的专业性。

#### 适用角色

- **卖家**　提交寄售、查看鉴定结果与定价、结算。
- **买家**　浏览、出价、查看鉴定报告。
- **鉴定师**　验货、拍照、出具鉴定结论。
- **运营**　定价、上架、争议处理、复检。

#### 核心功能

**交易与结算**

- **下单出价**　一口价或议价，议价需卖家确认。
- **结算**　确认收货 T+3 结算，佣金 10%-15%。

**争议处理**

- **复检申请**　收货 7 天内可申请。
- **第三方复检**　换鉴定师重新出报告。
- **结果处理**　假货全额退款并追责卖家。

#### 业务流程与规则

**核心业务流程**

卖家提交寄售申请并寄出实物。仓库收货，核对成色与配件，拍照建档。鉴定师验真并出具报告（真伪、成色、瑕疵点）。买家下单或出价，成交后平台发货。确认收货后按比例结算给卖家，争议可申请复检。

**寄售流程**

- **在线申请**　填写品牌型号、预期价、上传照片。
- **收货建档**　核对配件，拍摄全角度照片。
- **鉴定**　结构化录入真伪、成色、瑕疵。
- **定价上架**　参考历史成交价给出建议价。

**关键业务规则**

鉴定结论为假的商品不可上架。卖家预期价与建议价偏差超过 30% 需运营介入沟通。订单确认收货后 7 天内可申请复检，超期不受理。结算金额 = 成交价 × (1 - 佣金比例)，佣金 10%-15% 按品类。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **寄售单**　相关记录包括寄售单号、卖家、品牌、型号、卖家预期价、待收货、已收货、鉴定中、已定价、已上架、已售出、已退回、结算金额。
- **鉴定报告**　相关记录包括寄售单、鉴定师、1 真 2 假 3 存疑、成色等级、瑕疵点描述、细节照片、鉴定结论。
- **在售商品**　相关记录包括寄售单、标题、售价、主图、在售、已售、下架、浏览量。
- **订单**　相关记录包括订单号、商品、买家、成交价、佣金比例、卖家应得、待付、已付、已发货、已收货、已结算。
- **争议复检**　相关记录包括订单、申请人、申请理由、复检鉴定师、复检结论、待受理、复检中、已结案。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用寄售单、鉴定报告、在售商品定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-024/10.jpg)

### 功能要点

- 寄售流程

- 交易与结算

- 争议处理

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-024」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
