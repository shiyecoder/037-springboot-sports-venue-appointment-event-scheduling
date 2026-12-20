# 体育场馆预约与赛事排期管理系统

**项目编号** `037`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 037，体育场馆预约与赛事排期管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统面向学校或社区体育场馆，管理场馆、场地、开放时段、个人/团体预约、候补、入场核验、赛事占场、裁判/工作人员、设备借用、场地维护和违约。不接入在线支付，可记录线下费用状态。

#### 适用角色

- **团体负责人**　提交团体预约、成员名单、活动/赛事申请和安全承诺。
- **场馆工作人员**　审核、入场核验、设备交接、场地检查和违规登记。
- **赛事管理员**　编排赛程、分配场地、裁判、记录成绩和结果。
- **系统管理员**　维护场馆、项目、时段、规则、物资、权限和统计。

#### 核心功能

- **时段管理**　按日期与项目创建可预约时段、人数/场次容量、保养禁用时段。
- **普通预约**　选择场地、时段、参与人数、项目和设备，后端锁定名额。
- **候补管理**　时段满额后可加入候补，有人取消时按先后通知确认。
- **入场核验**　使用预约码核验时段、场地和人员，记录到场和未到。
- **赛程冲突**　校验队伍、场地、裁判在同时段不重叠，保留最小休息间隔。
- **场地维护**　登记故障、保养、禁用时段，处理受影响预约的换场/取消。
- **违约评价**　无故未到、超时、违规使用和设备损坏记入诚信，可申诉。

预约与赛事排期列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统统一校验普通预约、赛事场次、布场时间、裁判资源和设备占用，对冲突给出具体资源和时间段，并推荐最近可用替代场馆。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **赛事排期甘特图**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **核销使用页**　单独呈现“预约与赛事资源冲突协同”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **预约**　待确认/待审批→待入场→使用中→待离场检查→已完成。
- 赛事占场优先级高于未确认普通预约，对已确认预约必须人工协调并记录。
- 违约限制在有效期内禁止新预约，申诉通过后撤销对应记录。

- **主流程**　预约申请→支付状态登记→场地确认→到场核销→使用完成→评价。

#### 系统设计

**技术要求**

场馆图片、赛事海报、安全材料、设备交接和损坏照片使用上传。所有预约与赛事共用同一时段冲突检查服务。

#### 可演示的业务场景

**统计与验收**

统计场地利用率、项目热度、时段热力、预约到场率、候补转正、赛事场次、设备损坏和违约申诉。验收覆盖容量锁定、候补、团体审批、入场核验、设备交接、赛程冲突、维护换场和违约申诉。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/037/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 037」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
