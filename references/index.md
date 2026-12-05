# 云星辰 API 文档总索引

首次接入从「指导文档 › 开发指南」开始。[本地开发指南](docs/指导文档/开发指南.md) · [金蝶官方开发指南](https://open.jdy.com/#/files/api/detail?index=3&categrayId=3cc8ee9a663e11eda5c84b5d383a2b93&id=adfe4a24712711eda0b307c6992ee459)

2026-12-03 通过 ego-lite 整理金蝶开放平台云星辰目录。共 402 篇，其中 396 篇列有请求方式与地址，另有 6 篇指南与资料。

## 业务分类

| 业务分类 | 文档数 |
| --- | ---: |
| [指导文档](categories/指导文档.md) | 3 |
| [审批流](categories/审批流.md) | 3 |
| [进销存云](categories/进销存云.md) | 166 |
| [自定义云](categories/自定义云.md) | 4 |
| [财税云](categories/财税云.md) | 58 |
| [零售云](categories/零售云.md) | 36 |
| [生产云](categories/生产云.md) | 21 |
| [基础资料](categories/基础资料.md) | 93 |
| [系统设置](categories/系统设置.md) | 18 |

## 按文档名或请求路径检索

| 业务目录 | 文档 | 请求方式与路径 |
| --- | --- | --- |
| 指导文档 | [开发指南](docs/指导文档/开发指南.md) | 指南或资料 |
| 指导文档 | [开发规范](docs/指导文档/开发规范.md) | 指南或资料 |
| 指导文档 | [隐私数据解密](docs/指导文档/隐私数据解密.md) | 指南或资料 |
| 审批流 | [查询审批记录](docs/审批流/查询审批记录.md) | `GET /jdy/v2/wf/get_approval_record` |
| 审批流 | [同意驳回接口](docs/审批流/同意驳回接口.md) | `POST /jdy/v2/wf/approval_consent` |
| 审批流 | [审批流撤回](docs/审批流/审批流撤回.md) | `POST /jdy/v2/wf/withdraw` |
| 进销存云 › 采购单据 › 采购发票 | [采购发票单详情](docs/进销存云/采购单据/采购发票/采购发票单详情.md) | `GET /jdy/v2/scm/pur_invoice_detail` |
| 进销存云 › 采购单据 › 采购发票 | [采购发票单保存](docs/进销存云/采购单据/采购发票/采购发票单保存.md) | `POST /jdy/v2/scm/pur_invoice` |
| 进销存云 › 采购单据 › 采购发票 | [采购发票单列表](docs/进销存云/采购单据/采购发票/采购发票单列表.md) | `GET /jdy/v2/scm/pur_invoice` |
| 进销存云 › 采购单据 › 收料通知单 | [收料通知单详情](docs/进销存云/采购单据/收料通知单/收料通知单详情.md) | `GET /jdy/v2/scm/pur_mat_rec_notice_detail` |
| 进销存云 › 采购单据 › 收料通知单 | [收料通知单保存](docs/进销存云/采购单据/收料通知单/收料通知单保存.md) | `POST /jdy/v2/scm/pur_mat_rec_notice` |
| 进销存云 › 采购单据 › 收料通知单 | [收料通知单列表](docs/进销存云/采购单据/收料通知单/收料通知单列表.md) | `GET /jdy/v2/scm/pur_mat_rec_notice` |
| 进销存云 › 采购单据 › 采购申请单 | [采购申请单列表](docs/进销存云/采购单据/采购申请单/采购申请单列表.md) | `GET /jdy/v2/scm/pur_request` |
| 进销存云 › 采购单据 › 采购申请单 | [采购申请单保存](docs/进销存云/采购单据/采购申请单/采购申请单保存.md) | `POST /jdy/v2/scm/pur_request` |
| 进销存云 › 采购单据 › 采购申请单 | [采购申请单详情](docs/进销存云/采购单据/采购申请单/采购申请单详情.md) | `GET /jdy/v2/scm/pur_request_detail` |
| 进销存云 › 采购单据 › 采购订单 | [采购订单列表](docs/进销存云/采购单据/采购订单/采购订单列表.md) | `GET /jdy/v2/scm/pur_order` |
| 进销存云 › 采购单据 › 采购订单 | [采购订单保存](docs/进销存云/采购单据/采购订单/采购订单保存.md) | `POST /jdy/v2/scm/pur_order` |
| 进销存云 › 采购单据 › 采购订单 | [采购订单详情](docs/进销存云/采购单据/采购订单/采购订单详情.md) | `GET /jdy/v2/scm/pur_order_detail` |
| 进销存云 › 采购单据 › 采购订单 | [采购订单取消](docs/进销存云/采购单据/采购订单/采购订单取消.md) | `POST /jdy/v2/scm/pur_order_cancel` |
| 进销存云 › 采购单据 › 采购入库 | [采购入库单列表](docs/进销存云/采购单据/采购入库/采购入库单列表.md) | `GET /jdy/v2/scm/pur_inbound` |
| 进销存云 › 采购单据 › 采购入库 | [采购入库单保存](docs/进销存云/采购单据/采购入库/采购入库单保存.md) | `POST /jdy/v2/scm/pur_inbound` |
| 进销存云 › 采购单据 › 采购入库 | [采购入库单详情](docs/进销存云/采购单据/采购入库/采购入库单详情.md) | `GET /jdy/v2/scm/pur_inbound_detail` |
| 进销存云 › 采购单据 › 采购退货 | [采购退货单列表](docs/进销存云/采购单据/采购退货/采购退货单列表.md) | `GET /jdy/v2/scm/pur_ret` |
| 进销存云 › 采购单据 › 采购退货 | [采购退货单详情](docs/进销存云/采购单据/采购退货/采购退货单详情.md) | `GET /jdy/v2/scm/pur_ret_detail` |
| 进销存云 › 采购单据 › 采购退货 | [采购退货单保存](docs/进销存云/采购单据/采购退货/采购退货单保存.md) | `POST /jdy/v2/scm/pur_ret` |
| 进销存云 › 销售单据 › 销售退货申请 | [销售退货申请单列表](docs/进销存云/销售单据/销售退货申请/销售退货申请单列表.md) | `GET /jdy/v2/scm/sal_in_bound_request` |
| 进销存云 › 销售单据 › 销售退货申请 | [销售退货申请单保存](docs/进销存云/销售单据/销售退货申请/销售退货申请单保存.md) | `POST /jdy/v2/scm/sal_in_bound_request` |
| 进销存云 › 销售单据 › 销售退货申请 | [销售退货申请单详情](docs/进销存云/销售单据/销售退货申请/销售退货申请单详情.md) | `GET /jdy/v2/scm/sal_in_bound_request_detail` |
| 进销存云 › 销售单据 › 销售换货申请单 | [销售换货申请单保存](docs/进销存云/销售单据/销售换货申请单/销售换货申请单保存.md) | `POST /jdy/v2/scm/sal_exchange_request` |
| 进销存云 › 销售单据 › 销售换货申请单 | [销售换货申请单列表](docs/进销存云/销售单据/销售换货申请单/销售换货申请单列表.md) | `GET /jdy/v2/scm/sal_exchange_request` |
| 进销存云 › 销售单据 › 销售换货申请单 | [销售换货申请单详情](docs/进销存云/销售单据/销售换货申请单/销售换货申请单详情.md) | `GET /jdy/v2/scm/sal_exchange_request_detail` |
| 进销存云 › 销售单据 › 发货通知单 | [发货通知单详情](docs/进销存云/销售单据/发货通知单/发货通知单详情.md) | `GET /jdy/v2/scm/sal_delivery_notice_detail` |
| 进销存云 › 销售单据 › 发货通知单 | [发货通知单保存](docs/进销存云/销售单据/发货通知单/发货通知单保存.md) | `POST /jdy/v2/scm/sal_delivery_notice` |
| 进销存云 › 销售单据 › 发货通知单 | [发货通知单列表](docs/进销存云/销售单据/发货通知单/发货通知单列表.md) | `GET /jdy/v2/scm/sal_delivery_notice` |
| 进销存云 › 销售单据 › 销售汇总表 | [销售汇总表列表](docs/进销存云/销售单据/销售汇总表/销售汇总表列表.md) | `GET /jdy/v2/sal/sal_summary_rpt_ims` |
| 进销存云 › 销售单据 › 销售报价单 | [销售报价单列表](docs/进销存云/销售单据/销售报价单/销售报价单列表.md) | `GET /jdy/v2/scm/sal_quota` |
| 进销存云 › 销售单据 › 销售报价单 | [销售报价单保存](docs/进销存云/销售单据/销售报价单/销售报价单保存.md) | `POST /jdy/v2/scm/sal_quota` |
| 进销存云 › 销售单据 › 销售报价单 | [销售报价单详情](docs/进销存云/销售单据/销售报价单/销售报价单详情.md) | `GET /jdy/v2/scm/sal_quota_detail` |
| 进销存云 › 销售单据 › 销售发票 | [销售发票单保存](docs/进销存云/销售单据/销售发票/销售发票单保存.md) | `POST /jdy/v2/scm/sal_invoice` |
| 进销存云 › 销售单据 › 销售发票 | [销售发票单详情](docs/进销存云/销售单据/销售发票/销售发票单详情.md) | `GET /jdy/v2/scm/sal_invoice_detail` |
| 进销存云 › 销售单据 › 销售发票 | [销售发票单列表](docs/进销存云/销售单据/销售发票/销售发票单列表.md) | `GET /jdy/v2/scm/sal_invoice_list` |
| 进销存云 › 销售单据 › 销售税票登记 | [销售税票登记列表接口](docs/进销存云/销售单据/销售税票登记/销售税票登记列表接口.md) | `GET /jdy/v2/scm/sal_kp_record` |
| 进销存云 › 销售单据 › 委托代销结算单 | [委托代销结算详情](docs/进销存云/销售单据/委托代销结算单/委托代销结算详情.md) | `GET /jdy/v2/scm/entrust_settle_detail` |
| 进销存云 › 销售单据 › 委托代销结算单 | [委托代销结算保存](docs/进销存云/销售单据/委托代销结算单/委托代销结算保存.md) | `POST /jdy/v2/scm/entrust_settle` |
| 进销存云 › 销售单据 › 委托代销结算单 | [委托代销结算列表](docs/进销存云/销售单据/委托代销结算单/委托代销结算列表.md) | `GET /jdy/v2/scm/entrust_settle` |
| 进销存云 › 销售单据 › 委托代销结算退货单 | [委托代销结算退货详情](docs/进销存云/销售单据/委托代销结算退货单/委托代销结算退货详情.md) | `GET /jdy/v2/scm/entrust_settle_rtn_detail` |
| 进销存云 › 销售单据 › 委托代销结算退货单 | [委托代销结算退货保存](docs/进销存云/销售单据/委托代销结算退货单/委托代销结算退货保存.md) | `POST /jdy/v2/scm/entrust_settle_rtn` |
| 进销存云 › 销售单据 › 委托代销结算退货单 | [委托代销结算退货列表](docs/进销存云/销售单据/委托代销结算退货单/委托代销结算退货列表.md) | `GET /jdy/v2/scm/entrust_settle_rtn` |
| 进销存云 › 销售单据 › 委托代销单 | [委托代销详情](docs/进销存云/销售单据/委托代销单/委托代销详情.md) | `GET /jdy/v2/scm/entrust_detail` |
| 进销存云 › 销售单据 › 委托代销单 | [委托代销保存](docs/进销存云/销售单据/委托代销单/委托代销保存.md) | `POST /jdy/v2/scm/entrust` |
| 进销存云 › 销售单据 › 委托代销单 | [委托代销列表](docs/进销存云/销售单据/委托代销单/委托代销列表.md) | `GET /jdy/v2/scm/entrust` |
| 进销存云 › 销售单据 › 委托代销退货单 | [委托代销退货保存](docs/进销存云/销售单据/委托代销退货单/委托代销退货保存.md) | `POST /jdy/v2/scm/entrust_rtn` |
| 进销存云 › 销售单据 › 委托代销退货单 | [委托代销退货列表](docs/进销存云/销售单据/委托代销退货单/委托代销退货列表.md) | `GET /jdy/v2/scm/entrust_rtn` |
| 进销存云 › 销售单据 › 委托代销退货单 | [委托代销退货详情](docs/进销存云/销售单据/委托代销退货单/委托代销退货详情.md) | `GET /jdy/v2/scm/entrust_rtn_detail` |
| 进销存云 › 销售单据 › 销售订单 | [销售订单列表](docs/进销存云/销售单据/销售订单/销售订单列表.md) | `GET /jdy/v2/scm/sal_order` |
| 进销存云 › 销售单据 › 销售订单 | [销售订单保存](docs/进销存云/销售单据/销售订单/销售订单保存.md) | `POST /jdy/v2/scm/sal_order` |
| 进销存云 › 销售单据 › 销售订单 | [销售订单详情](docs/进销存云/销售单据/销售订单/销售订单详情.md) | `GET /jdy/v2/scm/sal_order_detail` |
| 进销存云 › 销售单据 › 销售订单 | [销售订单锁库](docs/进销存云/销售单据/销售订单/销售订单锁库.md) | `POST /jdy/v2/scm/sail_order_lock` |
| 进销存云 › 销售单据 › 销售出库 | [销售出库单批量保存](docs/进销存云/销售单据/销售出库/销售出库单批量保存.md) | `POST /jdy/v2/scm/sal_out_bound_batch` |
| 进销存云 › 销售单据 › 销售出库 | [销售出库单列表](docs/进销存云/销售单据/销售出库/销售出库单列表.md) | `GET /jdy/v2/scm/sal_out_bound` |
| 进销存云 › 销售单据 › 销售出库 | [销售出库单保存](docs/进销存云/销售单据/销售出库/销售出库单保存.md) | `POST /jdy/v2/scm/sal_out_bound` |
| 进销存云 › 销售单据 › 销售出库 | [销售出库单详情](docs/进销存云/销售单据/销售出库/销售出库单详情.md) | `GET /jdy/v2/scm/sal_out_bound_detail` |
| 进销存云 › 销售单据 › 销售退货 | [销售退货单列表](docs/进销存云/销售单据/销售退货/销售退货单列表.md) | `GET /jdy/v2/scm/sal_in_bound` |
| 进销存云 › 销售单据 › 销售退货 | [销售退货单保存](docs/进销存云/销售单据/销售退货/销售退货单保存.md) | `POST /jdy/v2/scm/sal_in_bound` |
| 进销存云 › 销售单据 › 销售退货 | [销售退货单详情](docs/进销存云/销售单据/销售退货/销售退货单详情.md) | `GET /jdy/v2/scm/sal_in_bound_detail` |
| 进销存云 › 仓存单据 › 拣验货单 | [拣验货单列表](docs/进销存云/仓存单据/拣验货单/拣验货单列表.md) | `GET /jdy/v2/scm/inv_pick_inspect` |
| 进销存云 › 仓存单据 › 拣验货单 | [拣验货单详情](docs/进销存云/仓存单据/拣验货单/拣验货单详情.md) | `GET /jdy/v2/scm/inv_pick_inspect_detail` |
| 进销存云 › 仓存单据 › 拣验货单 | [拣验货单下推](docs/进销存云/仓存单据/拣验货单/拣验货单下推.md) | `POST /jdy/v2/scm/inv_pick_inspect_push` |
| 进销存云 › 仓存单据 › 拣验货单 | [拣验货单保存](docs/进销存云/仓存单据/拣验货单/拣验货单保存.md) | `POST /jdy/v2/scm/inv_pick_inspect_save` |
| 进销存云 › 仓存单据 › 分量盘点单 | [分量盘点单保存](docs/进销存云/仓存单据/分量盘点单/分量盘点单保存.md) | `POST /jdy/v2/scm/inv_multi_check` |
| 进销存云 › 仓存单据 › 分量盘点单 | [分量盘点单列表](docs/进销存云/仓存单据/分量盘点单/分量盘点单列表.md) | `GET /jdy/v2/scm/inv_multi_check` |
| 进销存云 › 仓存单据 › 分量盘点单 | [分量盘点单详情](docs/进销存云/仓存单据/分量盘点单/分量盘点单详情.md) | `GET /jdy/v2/scm/inv_multi_check_detail` |
| 进销存云 › 仓存单据 › 存货核算 | [成本调整单保存](docs/进销存云/仓存单据/存货核算/成本调整单保存.md) | `POST /jdy/v2/scm/inv_cost_adjust` |
| 进销存云 › 仓存单据 › 其它出库 | [其他出库单详情](docs/进销存云/仓存单据/其它出库/其他出库单详情.md) | `GET /jdy/v2/scm/inv_other_out_detail` |
| 进销存云 › 仓存单据 › 其它出库 | [其他出库单保存](docs/进销存云/仓存单据/其它出库/其他出库单保存.md) | `POST /jdy/v2/scm/inv_other_out` |
| 进销存云 › 仓存单据 › 其它出库 | [其他出库单列表](docs/进销存云/仓存单据/其它出库/其他出库单列表.md) | `GET /jdy/v2/scm/inv_other_out` |
| 进销存云 › 仓存单据 › 其它入库 | [其他入库单详情](docs/进销存云/仓存单据/其它入库/其他入库单详情.md) | `GET /jdy/v2/scm/inv_other_in_detail` |
| 进销存云 › 仓存单据 › 其它入库 | [其他入库单保存](docs/进销存云/仓存单据/其它入库/其他入库单保存.md) | `POST /jdy/v2/scm/inv_other_in` |
| 进销存云 › 仓存单据 › 其它入库 | [其他入库单列表](docs/进销存云/仓存单据/其它入库/其他入库单列表.md) | `GET /jdy/v2/scm/inv_other_in` |
| 进销存云 › 仓存单据 › 调拨出库 | [调拨差异处理](docs/进销存云/仓存单据/调拨出库/调拨差异处理.md) | `POST /jdy/v2/scm/inv_tfin_draw` |
| 进销存云 › 仓存单据 › 调拨出库 | [调拨差异单列表](docs/进销存云/仓存单据/调拨出库/调拨差异单列表.md) | `GET /jdy/v2/scm/inv_tfdiff` |
| 进销存云 › 仓存单据 › 调拨出库 | [调拨出库单保存](docs/进销存云/仓存单据/调拨出库/调拨出库单保存.md) | `POST /jdy/v2/scm/inv_tfout` |
| 进销存云 › 仓存单据 › 调拨出库 | [调拨出库单列表](docs/进销存云/仓存单据/调拨出库/调拨出库单列表.md) | `GET /jdy/v2/scm/inv_tfout` |
| 进销存云 › 仓存单据 › 调拨出库 | [调拨出库单详情](docs/进销存云/仓存单据/调拨出库/调拨出库单详情.md) | `GET /jdy/v2/scm/inv_tfout_detail` |
| 进销存云 › 仓存单据 › 调拨入库 | [调拨入库单详情](docs/进销存云/仓存单据/调拨入库/调拨入库单详情.md) | `GET /jdy/v2/scm/inv_tfin_detail` |
| 进销存云 › 仓存单据 › 调拨入库 | [调拨入库单保存](docs/进销存云/仓存单据/调拨入库/调拨入库单保存.md) | `POST /jdy/v2/scm/inv_tfin` |
| 进销存云 › 仓存单据 › 调拨入库 | [调拨入库单列表](docs/进销存云/仓存单据/调拨入库/调拨入库单列表.md) | `GET /jdy/v2/scm/inv_tfin` |
| 进销存云 › 仓存单据 › 移仓单 | [移仓单详情](docs/进销存云/仓存单据/移仓单/移仓单详情.md) | `GET /jdy/v2/scm/inv_tfmove_detail` |
| 进销存云 › 仓存单据 › 移仓单 | [移仓单保存](docs/进销存云/仓存单据/移仓单/移仓单保存.md) | `POST /jdy/v2/scm/inv_tfmove` |
| 进销存云 › 仓存单据 › 移仓单 | [移仓单列表](docs/进销存云/仓存单据/移仓单/移仓单列表.md) | `GET /jdy/v2/scm/inv_tfmove` |
| 进销存云 › 仓存单据 › 盘点单 | [盘点任务单保存](docs/进销存云/仓存单据/盘点单/盘点任务单保存.md) | `POST /jdy/v2/scm/inv_check_task` |
| 进销存云 › 仓存单据 › 盘点单 | [盘点单保存](docs/进销存云/仓存单据/盘点单/盘点单保存.md) | `POST /jdy/v2/scm/inv_check_bill` |
| 进销存云 › 仓存单据 › 盘点单 | [盘点单列表](docs/进销存云/仓存单据/盘点单/盘点单列表.md) | `GET /jdy/v2/scm/inv_check_bill` |
| 进销存云 › 仓存单据 › 盘点单 | [盘点单盈亏处理](docs/进销存云/仓存单据/盘点单/盘点单盈亏处理.md) | `POST /jdy/v2/scm/inv_check_bill_gain_loss_deal` |
| 进销存云 › 仓存单据 › 盘点单 | [盘点任务列表](docs/进销存云/仓存单据/盘点单/盘点任务列表.md) | `GET /jdy/v2/scm/inv_check_task` |
| 进销存云 › 仓存单据 › 盘点单 | [盘点单详情](docs/进销存云/仓存单据/盘点单/盘点单详情.md) | `GET /jdy/v2/scm/inv_check_bill_detail` |
| 进销存云 › 仓存单据 › 盘盈单 | [盘盈单详情](docs/进销存云/仓存单据/盘盈单/盘盈单详情.md) | `GET /jdy/v2/scm/inv_check_gail_bill_detail` |
| 进销存云 › 仓存单据 › 盘盈单 | [盘盈单保存](docs/进销存云/仓存单据/盘盈单/盘盈单保存.md) | `POST /jdy/v2/scm/inv_check_gail_bill` |
| 进销存云 › 仓存单据 › 盘盈单 | [盘盈单列表](docs/进销存云/仓存单据/盘盈单/盘盈单列表.md) | `GET /jdy/v2/scm/inv_check_gail_bill` |
| 进销存云 › 仓存单据 › 盘亏单 | [盘亏单详情](docs/进销存云/仓存单据/盘亏单/盘亏单详情.md) | `GET /jdy/v2/scm/inv_check_loss_bill_detail` |
| 进销存云 › 仓存单据 › 盘亏单 | [盘亏单保存](docs/进销存云/仓存单据/盘亏单/盘亏单保存.md) | `POST /jdy/v2/scm/inv_check_loss_bill` |
| 进销存云 › 仓存单据 › 盘亏单 | [盘亏单列表](docs/进销存云/仓存单据/盘亏单/盘亏单列表.md) | `GET /jdy/v2/scm/inv_check_loss_bill` |
| 进销存云 › 仓存单据 › 组装单 | [组装单详情](docs/进销存云/仓存单据/组装单/组装单详情.md) | `GET /jdy/v2/scm/inv_assemble_detail` |
| 进销存云 › 仓存单据 › 组装单 | [组装单保存](docs/进销存云/仓存单据/组装单/组装单保存.md) | `POST /jdy/v2/scm/inv_assemble` |
| 进销存云 › 仓存单据 › 组装单 | [组装单列表](docs/进销存云/仓存单据/组装单/组装单列表.md) | `GET /jdy/v2/scm/inv_assemble` |
| 进销存云 › 仓存单据 › 拆卸单 | [拆卸单保存](docs/进销存云/仓存单据/拆卸单/拆卸单保存.md) | `POST /jdy/v2/scm/inv_disassemble` |
| 进销存云 › 仓存单据 › 拆卸单 | [拆卸单列表](docs/进销存云/仓存单据/拆卸单/拆卸单列表.md) | `GET /jdy/v2/scm/inv_disassemble` |
| 进销存云 › 仓存单据 › 拆卸单 | [拆卸单详情](docs/进销存云/仓存单据/拆卸单/拆卸单详情.md) | `GET /jdy/v2/scm/inv_disassemble_detail` |
| 进销存云 › 仓存单据 › 组装拆卸模板 | [组装拆卸模板列表](docs/进销存云/仓存单据/组装拆卸模板/组装拆卸模板列表.md) | `GET /jdy/v2/scm/assemble_tpl` |
| 进销存云 › 仓存单据 › 组装拆卸模板 | [组装拆卸模板详情](docs/进销存云/仓存单据/组装拆卸模板/组装拆卸模板详情.md) | `GET /jdy/v2/scm/assemble_tpl_detail` |
| 进销存云 › 仓存单据 › 生产领料 | [生产领料单保存](docs/进销存云/仓存单据/生产领料/生产领料单保存.md) | `POST /jdy/v2/scm/inv_pick` |
| 进销存云 › 仓存单据 › 生产领料 | [生产领料单详情](docs/进销存云/仓存单据/生产领料/生产领料单详情.md) | `GET /jdy/v2/scm/inv_pick_detail` |
| 进销存云 › 仓存单据 › 生产领料 | [生产领料单列表](docs/进销存云/仓存单据/生产领料/生产领料单列表.md) | `GET /jdy/v2/scm/inv_pick` |
| 进销存云 › 仓存单据 › 生产退料 | [生产退料单保存](docs/进销存云/仓存单据/生产退料/生产退料单保存.md) | `POST /jdy/v2/scm/inv_pick_ret` |
| 进销存云 › 仓存单据 › 生产退料 | [生产退料单列表](docs/进销存云/仓存单据/生产退料/生产退料单列表.md) | `GET /jdy/v2/scm/inv_pick_ret` |
| 进销存云 › 仓存单据 › 生产退料 | [生产退料单详情](docs/进销存云/仓存单据/生产退料/生产退料单详情.md) | `GET /jdy/v2/scm/inv_pick_ret_detail` |
| 进销存云 › 仓存单据 › 产品入库 | [产品入库单保存](docs/进销存云/仓存单据/产品入库/产品入库单保存.md) | `POST /jdy/v2/scm/inv_product` |
| 进销存云 › 仓存单据 › 产品入库 | [产品入库单详情](docs/进销存云/仓存单据/产品入库/产品入库单详情.md) | `GET /jdy/v2/scm/inv_product_detail` |
| 进销存云 › 仓存单据 › 产品入库 | [产品入库单列表](docs/进销存云/仓存单据/产品入库/产品入库单列表.md) | `GET /jdy/v2/scm/inv_product` |
| 进销存云 › 仓存单据 › 产品退库 | [产品退库单保存](docs/进销存云/仓存单据/产品退库/产品退库单保存.md) | `POST /jdy/v2/scm/inv_product_ret` |
| 进销存云 › 仓存单据 › 产品退库 | [产品退库单详情](docs/进销存云/仓存单据/产品退库/产品退库单详情.md) | `GET /jdy/v2/scm/inv_product_ret_detail` |
| 进销存云 › 仓存单据 › 产品退库 | [产品退库单列表](docs/进销存云/仓存单据/产品退库/产品退库单列表.md) | `GET /jdy/v2/scm/inv_product_ret` |
| 进销存云 › 仓存报表 | [库存查询表](docs/进销存云/仓存报表/库存查询表.md) | `GET /jdy/v2/inv/inv_inventory_ims` |
| 进销存云 › 仓存报表 | [库存同步列表](docs/进销存云/仓存报表/库存同步列表.md) | `GET /jdy/v2/inv/inv_synchronous` |
| 进销存云 › 仓存报表 | [商品收发明细表列表](docs/进销存云/仓存报表/商品收发明细表列表.md) | `GET /jdy/v2/scm/inv_detail` |
| 进销存云 › 仓存报表 | [商品仓库库存查询](docs/进销存云/仓存报表/商品仓库库存查询.md) | `GET /jdy/v2/scm/inventory_stock` |
| 进销存云 › 仓存报表 | [商品库存列表](docs/进销存云/仓存报表/商品库存列表.md) | `GET /jdy/v2/scm/inventory` |
| 进销存云 › 仓存报表 | [库存占用释放](docs/进销存云/仓存报表/库存占用释放.md) | `POST /jdy/v2/scm/inv_release_occupy` |
| 进销存云 › 仓存报表 | [库存占用](docs/进销存云/仓存报表/库存占用.md) | `POST /jdy/v2/scm/inv_occupy` |
| 进销存云 › 仓存报表 | [批次保质期及库存列表](docs/进销存云/仓存报表/批次保质期及库存列表.md) | `GET /jdy/v2/scm/batch_kfperiod_inventory` |
| 进销存云 › 应收单据 › 收款单 | [收款单详情](docs/进销存云/应收单据/收款单/收款单详情.md) | `GET /jdy/v2/arap/ar_credit_detail` |
| 进销存云 › 应收单据 › 收款单 | [收款单保存](docs/进销存云/应收单据/收款单/收款单保存.md) | `POST /jdy/v2/arap/ar_credit` |
| 进销存云 › 应收单据 › 收款单 | [收款单列表](docs/进销存云/应收单据/收款单/收款单列表.md) | `GET /jdy/v2/arap/ar_credit` |
| 进销存云 › 应收单据 › 收款退款单 | [收款退款单列表](docs/进销存云/应收单据/收款退款单/收款退款单列表.md) | `GET /jdy/v2/arap/ar_credit_ret` |
| 进销存云 › 应收单据 › 收款退款单 | [收款退款单详情](docs/进销存云/应收单据/收款退款单/收款退款单详情.md) | `GET /jdy/v2/arap/ar_credit_ret_detail` |
| 进销存云 › 应收单据 › 收款退款单 | [收款退款单保存](docs/进销存云/应收单据/收款退款单/收款退款单保存.md) | `POST /jdy/v2/arap/ar_credit_ret` |
| 进销存云 › 应收单据 › 其他收入单 | [其他收入单详情](docs/进销存云/应收单据/其他收入单/其他收入单详情.md) | `GET /jdy/v2/arap/ar_other_credit_detail` |
| 进销存云 › 应收单据 › 其他收入单 | [其他收入单保存](docs/进销存云/应收单据/其他收入单/其他收入单保存.md) | `POST /jdy/v2/arap/ar_other_credit` |
| 进销存云 › 应收单据 › 其他收入单 | [其他收入单列表](docs/进销存云/应收单据/其他收入单/其他收入单列表.md) | `GET /jdy/v2/arap/ar_other_credit` |
| 进销存云 › 应收单据 › 其他收入退款单 | [其他收入退款单保存](docs/进销存云/应收单据/其他收入退款单/其他收入退款单保存.md) | `POST /jdy/v2/arap/ar_other_credit_ret` |
| 进销存云 › 应收单据 › 其他收入退款单 | [其他收入退款单列表](docs/进销存云/应收单据/其他收入退款单/其他收入退款单列表.md) | `GET /jdy/v2/arap/ar_other_credit_ret` |
| 进销存云 › 应收单据 › 其他收入退款单 | [其他收入退款单详情](docs/进销存云/应收单据/其他收入退款单/其他收入退款单详情.md) | `GET /jdy/v2/arap/ar_other_credit_ret_detail` |
| 进销存云 › 应收单据 › 预收款单 | [预收款单保存](docs/进销存云/应收单据/预收款单/预收款单保存.md) | `POST /jdy/v2/arap/ar_pre_credit` |
| 进销存云 › 应收单据 › 预收款单 | [预收款单列表](docs/进销存云/应收单据/预收款单/预收款单列表.md) | `GET /jdy/v2/arap/ar_pre_credit` |
| 进销存云 › 应收单据 › 预收款单 | [预收款单详情](docs/进销存云/应收单据/预收款单/预收款单详情.md) | `GET /jdy/v2/arap/ar_pre_credit_detail` |
| 进销存云 › 应收单据 › 预收退款单 | [预收退款单详情](docs/进销存云/应收单据/预收退款单/预收退款单详情.md) | `GET /jdy/v2/arap/ar_pre_credit_ret_detail` |
| 进销存云 › 应收单据 › 预收退款单 | [预收退款单保存](docs/进销存云/应收单据/预收退款单/预收退款单保存.md) | `POST /jdy/v2/arap/ar_pre_credit_ret` |
| 进销存云 › 应收单据 › 预收退款单 | [预收退款单列表](docs/进销存云/应收单据/预收退款单/预收退款单列表.md) | `GET /jdy/v2/arap/ar_pre_credit_ret` |
| 进销存云 › 应付单据 › 付款单 | [付款单详情](docs/进销存云/应付单据/付款单/付款单详情.md) | `GET /jdy/v2/arap/ap_credit_detail` |
| 进销存云 › 应付单据 › 付款单 | [付款单保存](docs/进销存云/应付单据/付款单/付款单保存.md) | `POST /jdy/v2/arap/ap_credit` |
| 进销存云 › 应付单据 › 付款单 | [付款单列表](docs/进销存云/应付单据/付款单/付款单列表.md) | `GET /jdy/v2/arap/ap_credit` |
| 进销存云 › 应付单据 › 其他支出单 | [其他支出单详情](docs/进销存云/应付单据/其他支出单/其他支出单详情.md) | `GET /jdy/v2/arap/ap_other_credit_detail` |
| 进销存云 › 应付单据 › 其他支出单 | [其他支出单保存](docs/进销存云/应付单据/其他支出单/其他支出单保存.md) | `POST /jdy/v2/arap/ap_other_credit` |
| 进销存云 › 应付单据 › 其他支出单 | [其他支出单列表](docs/进销存云/应付单据/其他支出单/其他支出单列表.md) | `GET /jdy/v2/arap/ap_other_credit` |
| 进销存云 › 应付单据 › 付款退款单 | [付款退款单详情](docs/进销存云/应付单据/付款退款单/付款退款单详情.md) | `GET /jdy/v2/arap/ap_pay_ret_detail` |
| 进销存云 › 应付单据 › 付款退款单 | [付款退款单列表](docs/进销存云/应付单据/付款退款单/付款退款单列表.md) | `GET /jdy/v2/arap/ap_pay_ret` |
| 进销存云 › 应付单据 › 付款退款单 | [付款退款单保存](docs/进销存云/应付单据/付款退款单/付款退款单保存.md) | `POST /jdy/v2/arap/ap_pay_ret` |
| 进销存云 › 应付单据 › 预付款单 | [预付款单详情](docs/进销存云/应付单据/预付款单/预付款单详情.md) | `GET /jdy/v2/arap/ap_pre_credit_detail` |
| 进销存云 › 应付单据 › 预付款单 | [预付款单保存](docs/进销存云/应付单据/预付款单/预付款单保存.md) | `POST /jdy/v2/arap/ap_pre_credit` |
| 进销存云 › 应付单据 › 预付款单 | [预付款单列表](docs/进销存云/应付单据/预付款单/预付款单列表.md) | `GET /jdy/v2/arap/ap_pre_credit` |
| 进销存云 › 应付单据 › 预付退款单 | [预付退款单详情](docs/进销存云/应付单据/预付退款单/预付退款单详情.md) | `GET /jdy/v2/arap/ap_pre_credit_ret_detail` |
| 进销存云 › 应付单据 › 预付退款单 | [预付退款单保存](docs/进销存云/应付单据/预付退款单/预付退款单保存.md) | `POST /jdy/v2/arap/ap_pre_credit_ret` |
| 进销存云 › 应付单据 › 预付退款单 | [预付退款单列表](docs/进销存云/应付单据/预付退款单/预付退款单列表.md) | `GET /jdy/v2/arap/ap_pre_credit_ret` |
| 进销存云 › 往来报表 | [客户交易数据接口](docs/进销存云/往来报表/客户交易数据接口.md) | `GET /jdy/v2/arap/customer_business` |
| 进销存云 › 往来报表 | [客户交易次数](docs/进销存云/往来报表/客户交易次数.md) | `GET /jdy/v2/arap/customer_pay_number` |
| 进销存云 › 往来报表 | [客户应收统计表](docs/进销存云/往来报表/客户应收统计表.md) | `GET /jdy/v2/arap/ar_report` |
| 进销存云 › 往来报表 | [应收账款明细表](docs/进销存云/往来报表/应收账款明细表.md) | `GET /jdy/v2/arap/ar_order_statement_report` |
| 进销存云 › 往来报表 | [客户欠款余额](docs/进销存云/往来报表/客户欠款余额.md) | `GET /jdy/v2/arap/customer_debt` |
| 进销存云 › 往来报表 | [供应商/客户对账单](docs/进销存云/往来报表/供应商／客户对账单.md) | `GET /jdy/v2/arap/reconciliation_statement` |
| 进销存云 › 往来报表 | [应付账款汇总表](docs/进销存云/往来报表/应付账款汇总表.md) | `GET /jdy/v2/arap/ap_summary_report` |
| 进销存云 › 往来报表 | [应收应付余额表](docs/进销存云/往来报表/应收应付余额表.md) | `GET /jdy/v2/arap/arap_balance` |
| 进销存云 › 往来报表 | [应收账款汇总表](docs/进销存云/往来报表/应收账款汇总表.md) | `GET /jdy/v2/arap/ar_summary_report` |
| 自定义云 › 自定义 › 自定义接口 | [自定义接口保存](docs/自定义云/自定义/自定义接口/自定义接口保存.md) | `POST /jdy/v2/cust/save` |
| 自定义云 › 自定义 › 自定义接口 | [自定义通用操作](docs/自定义云/自定义/自定义接口/自定义通用操作.md) | `POST /jdy/v2/cust/operate` |
| 自定义云 › 自定义 › 自定义接口 | [自定义接口详情](docs/自定义云/自定义/自定义接口/自定义接口详情.md) | `POST /jdy/v2/cust/detail` |
| 自定义云 › 自定义 › 自定义接口 | [自定义接口列表](docs/自定义云/自定义/自定义接口/自定义接口列表.md) | `POST /jdy/v2/cust/list` |
| 财税云 › 工资 › 工资单 | [工资单保存](docs/财税云/工资/工资单/工资单保存.md) | `POST /jdy/v2/fi/sa_bill` |
| 财税云 › 工资 › 工资单 | [工资单列表](docs/财税云/工资/工资单/工资单列表.md) | `GET /jdy/v2/fi/sa_bill` |
| 财税云 › 工资 › 工资单 | [工资单详情](docs/财税云/工资/工资单/工资单详情.md) | `GET /jdy/v2/fi/sa_bill_detail` |
| 财税云 › 工资 › 工资项目 | [工资项目保存](docs/财税云/工资/工资项目/工资项目保存.md) | `POST /jdy/v2/fi/sa_item` |
| 财税云 › 工资 › 工资项目 | [工资项目列表](docs/财税云/工资/工资项目/工资项目列表.md) | `GET /jdy/v2/fi/sa_item` |
| 财税云 › 资产 › 资产变动 | [资产变动列表](docs/财税云/资产/资产变动/资产变动列表.md) | `GET /jdy/v2/fi/fa_alter_list` |
| 财税云 › 资产 › 资产变动 | [资产变动详情](docs/财税云/资产/资产变动/资产变动详情.md) | `GET /jdy/v2/fi/fa_alter_detail` |
| 财税云 › 资产 › 资产变动 | [资产变动保存](docs/财税云/资产/资产变动/资产变动保存.md) | `POST /jdy/v2/fi/fa_alter_save` |
| 财税云 › 资产 › 资产资料 › 变动方式 | [变动方式保存](docs/财税云/资产/资产资料/变动方式/变动方式保存.md) | `POST /jdy/v2/fi/fa_altermode_save` |
| 财税云 › 资产 › 资产资料 › 变动方式 | [变动方式列表](docs/财税云/资产/资产资料/变动方式/变动方式列表.md) | `GET /jdy/v2/fi/fa_altermode` |
| 财税云 › 资产 › 资产资料 › 资产类别 | [资产类别列表](docs/财税云/资产/资产资料/资产类别/资产类别列表.md) | `GET /jdy/v2/fi/fa_group` |
| 财税云 › 资产 › 资产资料 › 资产类别 | [资产类别保存](docs/财税云/资产/资产资料/资产类别/资产类别保存.md) | `POST /jdy/v2/fi/fa_group_save` |
| 财税云 › 资产 › 资产资料 › 存放地点 | [存放地点保存](docs/财税云/资产/资产资料/存放地点/存放地点保存.md) | `POST /jdy/v2/fi/fa_location_save` |
| 财税云 › 资产 › 资产资料 › 存放地点 | [存放地点列表](docs/财税云/资产/资产资料/存放地点/存放地点列表.md) | `GET /jdy/v2/fi/fa_location` |
| 财税云 › 资产 › 资产资料 › 变动方式分类 | [变动方式分类列表](docs/财税云/资产/资产资料/变动方式分类/变动方式分类列表.md) | `GET /jdy/v2/fi/fa_modegroup` |
| 财税云 › 资产 › 资产资料 › 使用状态 | [使用状态保存](docs/财税云/资产/资产资料/使用状态/使用状态保存.md) | `POST /jdy/v2/fi/fa_usestatus_save` |
| 财税云 › 资产 › 资产资料 › 使用状态 | [使用状态列表](docs/财税云/资产/资产资料/使用状态/使用状态列表.md) | `GET /jdy/v2/fi/fa_usestatus` |
| 财税云 › 资产 › 资产新增 | [资产列表](docs/财税云/资产/资产新增/资产列表.md) | `GET /jdy/v2/fi/fa_card` |
| 财税云 › 资产 › 资产新增 | [资产保存](docs/财税云/资产/资产新增/资产保存.md) | `POST /jdy/v2/fi/fa_card_save` |
| 财税云 › 资产 › 资产新增 | [资产详情](docs/财税云/资产/资产新增/资产详情.md) | `GET /jdy/v2/fi/fa_card_detail` |
| 财税云 › 资产 › 资产清理 | [资产清理保存](docs/财税云/资产/资产清理/资产清理保存.md) | `POST /jdy/v2/fi/fa_clean_save` |
| 财税云 › 资产 › 资产清理 | [资产清理列表](docs/财税云/资产/资产清理/资产清理列表.md) | `GET /jdy/v2/fi/fa_clean` |
| 财税云 › 资产 › 资产清理 | [资产清理详情](docs/财税云/资产/资产清理/资产清理详情.md) | `GET /jdy/v2/fi/fa_clean_detail` |
| 财税云 › 费用报销 › 报销管理 | [报销单详情](docs/财税云/费用报销/报销管理/报销单详情.md) | `GET /jdy/v2/ebx/reimb_detail` |
| 财税云 › 出纳 | [出纳资金收支趋势](docs/财税云/出纳/出纳资金收支趋势.md) | `GET /jdy/v2/fi/ca_debit_and_credit_trend` |
| 财税云 › 出纳 | [出纳资金余额](docs/财税云/出纳/出纳资金余额.md) | `GET /jdy/v2/fi/ca_account_balance` |
| 财税云 › 出纳 › 日记账 | [日记账详情](docs/财税云/出纳/日记账/日记账详情.md) | `GET /jdy/v2/fi/journal_detail` |
| 财税云 › 出纳 › 日记账 | [日记账保存](docs/财税云/出纳/日记账/日记账保存.md) | `POST /jdy/v2/fi/journal` |
| 财税云 › 出纳 › 日记账 | [日记账列表](docs/财税云/出纳/日记账/日记账列表.md) | `GET /jdy/v2/fi/journal` |
| 财税云 › 账簿 | [辅助核算类别列表](docs/财税云/账簿/辅助核算类别列表.md) | `GET /jdy/v2/fi/assist_type_list` |
| 财税云 › 账簿 | [核算项目明细账](docs/财税云/账簿/核算项目明细账.md) | `POST /jdy/v2/fi/assistdetail_report` |
| 财税云 › 账簿 | [数量金额总账](docs/财税云/账簿/数量金额总账.md) | `GET /jdy/v2/fi/qty_sum` |
| 财税云 › 账簿 | [明细账](docs/财税云/账簿/明细账.md) | `GET /jdy/v2/fi/sub_ledger_report` |
| 财税云 › 账簿 | [科目余额表](docs/财税云/账簿/科目余额表.md) | `GET /jdy/v2/fi/account_balance_report` |
| 财税云 › 报表 | [资产负债表](docs/财税云/报表/资产负债表.md) | `GET /jdy/v2/fi/balancesheet` |
| 财税云 › 报表 | [利润表](docs/财税云/报表/利润表.md) | `GET /jdy/v2/fi/profit_report` |
| 财税云 › 凭证 | [凭证保存](docs/财税云/凭证/凭证保存.md) | `POST /jdy/v2/fi/voucher` |
| 财税云 › 凭证 | [凭证列表](docs/财税云/凭证/凭证列表.md) | `GET /jdy/v2/fi/voucher` |
| 财税云 › 凭证 | [凭证详情](docs/财税云/凭证/凭证详情.md) | `GET /jdy/v2/fi/voucher_detail` |
| 财税云 › 凭证 › 凭证附件 | [凭证附件列表](docs/财税云/凭证/凭证附件/凭证附件列表.md) | `GET /jdy/v2/fi/voucher_attachment` |
| 财税云 › 凭证 › 凭证附件 | [凭证附件上传](docs/财税云/凭证/凭证附件/凭证附件上传.md) | `POST /jdy/v2/fi/voucher_attachment_upload` |
| 财税云 › 凭证 | [凭证冲销](docs/财税云/凭证/凭证冲销.md) | `POST /jdy/v2/fi/voucher_reverse` |
| 财税云 › 凭证 › 外部单据 | [外部单据自定义字段设置](docs/财税云/凭证/外部单据/外部单据自定义字段设置.md) | `POST /jdy/v2/fi/custom_field_save` |
| 财税云 › 凭证 › 外部单据 | [外部单据详情](docs/财税云/凭证/外部单据/外部单据详情.md) | `GET /jdy/v2/fi/virtual_detail` |
| 财税云 › 凭证 › 外部单据 | [外部单据保存](docs/财税云/凭证/外部单据/外部单据保存.md) | `POST /jdy/v2/fi/virtual` |
| 财税云 › 凭证 › 外部单据 | [外部单据列表](docs/财税云/凭证/外部单据/外部单据列表.md) | `GET /jdy/v2/fi/virtual` |
| 财税云 › 凭证 › 外部单据分类 | [外部单据分类保存](docs/财税云/凭证/外部单据分类/外部单据分类保存.md) | `POST /jdy/v2/fi/virtual_type` |
| 财税云 › 凭证 › 外部单据分类 | [外部单据分类列表](docs/财税云/凭证/外部单据分类/外部单据分类列表.md) | `GET /jdy/v2/fi/virtual_type` |
| 财税云 › 税务管理 › 外部单据开票 | [外部单据开票保存](docs/财税云/税务管理/外部单据开票/外部单据开票保存.md) | `POST /jdy/v2/fi/invoice_ext` |
| 财税云 › 税务管理 › 外部单据开票 | [外部单据开票列表](docs/财税云/税务管理/外部单据开票/外部单据开票列表.md) | `GET /jdy/v2/fi/invoice_ext` |
| 财税云 › 税务管理 › 税收分类编码 | [税收分类编码列表](docs/财税云/税务管理/税收分类编码/税收分类编码列表.md) | `GET /jdy/v2/fi/tax_category_data` |
| 财税云 › 税务管理 › 税收分类编码类别 | [税收分类编码类别列表](docs/财税云/税务管理/税收分类编码类别/税收分类编码类别列表.md) | `GET /jdy/v2/fi/tax_category_type` |
| 财税云 › 税务管理 › 开票管理 | [销售出库单查询发票信息](docs/财税云/税务管理/开票管理/销售出库单查询发票信息.md) | `GET /jdy/v2/fp/invoice_kp_query` |
| 财税云 › 税务管理 › 开票管理 | [手工开票详情](docs/财税云/税务管理/开票管理/手工开票详情.md) | `GET /jdy/v2/fp/invoice_kp_detail` |
| 财税云 › 税务管理 › 开票管理 | [手工开票保存](docs/财税云/税务管理/开票管理/手工开票保存.md) | `POST /jdy/v2/fp/invoice_kp` |
| 财税云 › 税务管理 › 开票管理 | [手工开票列表](docs/财税云/税务管理/开票管理/手工开票列表.md) | `GET /jdy/v2/fp/invoice_kp` |
| 财税云 › 税务管理 › 开票管理 | [发票详情](docs/财税云/税务管理/开票管理/发票详情.md) | `GET /jdy/v2/fi/invoice_detail` |
| 财税云 › 税务管理 › 开票管理 | [发票列表](docs/财税云/税务管理/开票管理/发票列表.md) | `GET /jdy/v2/fi/invoice_fp` |
| 零售云 › 零售资料 › 配方管理 | [配方保存](docs/零售云/零售资料/配方管理/配方保存.md) | `POST /jdy/v2/ls/formula` |
| 零售云 › 零售资料 › 配方管理 | [配方列表](docs/零售云/零售资料/配方管理/配方列表.md) | `GET /jdy/v2/ls/formula` |
| 零售云 › 积分储值 | [充值赠送规则](docs/零售云/积分储值/充值赠送规则.md) | `GET /jdy/v2/ls/mall_recharge_rule` |
| 零售云 › 积分储值 | [积分规则查询](docs/零售云/积分储值/积分规则查询.md) | `GET /jdy/v2/ls/point_rule` |
| 零售云 › 积分储值 | [积分流水查询](docs/零售云/积分储值/积分流水查询.md) | `GET /jdy/v2/ls/integral_record` |
| 零售云 › 积分储值 | [储值流水查询](docs/零售云/积分储值/储值流水查询.md) | `GET /jdy/v2/ls/recharge_record` |
| 零售云 › 门店管理 | [优惠券核销](docs/零售云/门店管理/优惠券核销.md) | `GET /jdy/v2/ls/coupons_write_off` |
| 零售云 › 门店管理 › 要货单 | [要货单详情](docs/零售云/门店管理/要货单/要货单详情.md) | `GET /jdy/v2/ls/order_bill_detail` |
| 零售云 › 门店管理 › 要货单 | [要货单保存](docs/零售云/门店管理/要货单/要货单保存.md) | `POST /jdy/v2/ls/order_bill` |
| 零售云 › 门店管理 › 要货单 | [要货单列表](docs/零售云/门店管理/要货单/要货单列表.md) | `GET /jdy/v2/ls/order_bill_query` |
| 零售云 › 门店管理 › 要货单 | [审核要货单](docs/零售云/门店管理/要货单/审核要货单.md) | `POST /jdy/v2/ls/order_bill/audit` |
| 零售云 › 门店管理 › 零售结存单 | [零售结存单列表](docs/零售云/门店管理/零售结存单/零售结存单列表.md) | `GET /jdy/v2/ls/balance_bill` |
| 零售云 › 门店管理 › 零售结存单 | [零售结存单详情](docs/零售云/门店管理/零售结存单/零售结存单详情.md) | `GET /jdy/v2/ls/balance_order_detail` |
| 零售云 › 门店管理 | [门店保存](docs/零售云/门店管理/门店保存.md) | `POST /jdy/v2/ls/store` |
| 零售云 › 门店管理 › 零售单 | [零售单汇总查询](docs/零售云/门店管理/零售单/零售单汇总查询.md) | `GET /jdy/v2/ls/retail_bill_statistic` |
| 零售云 › 门店管理 › 零售单 | [零售单退货](docs/零售云/门店管理/零售单/零售单退货.md) | `POST /jdy/v2/ls/retail_bill_return` |
| 零售云 › 门店管理 › 零售单 | [零售单详情](docs/零售云/门店管理/零售单/零售单详情.md) | `GET /jdy/v2/ls/retail_bill_detail` |
| 零售云 › 门店管理 › 零售单 | [零售单保存](docs/零售云/门店管理/零售单/零售单保存.md) | `POST /jdy/v2/ls/retail_bill` |
| 零售云 › 门店管理 › 零售单 | [零售单列表](docs/零售云/门店管理/零售单/零售单列表.md) | `GET /jdy/v2/ls/retail_bill` |
| 零售云 › 门店管理 › 零售单 | [零售退款保存](docs/零售云/门店管理/零售单/零售退款保存.md) | `POST /jdy/v2/ls/refundSave` |
| 零售云 › 门店管理 | [发货单列表](docs/零售云/门店管理/发货单列表.md) | `GET /jdy/v2/ls/delivery` |
| 零售云 › 门店管理 | [门店商品列表](docs/零售云/门店管理/门店商品列表.md) | `GET /jdy/v2/ls/material` |
| 零售云 › 门店管理 | [商品上下架列表](docs/零售云/门店管理/商品上下架列表.md) | `GET /jdy/v2/ls/shelf` |
| 零售云 › 门店管理 | [门店列表](docs/零售云/门店管理/门店列表.md) | `GET /jdy/v2/ls/store` |
| 零售云 › 门店管理 | [预核销](docs/零售云/门店管理/预核销.md) | `POST /jdy/v2/ls/mall_pre_write_off` |
| 零售云 › 门店管理 | [反预核销](docs/零售云/门店管理/反预核销.md) | `POST /jdy/v2/ls/mall_pre_write_off_cancel` |
| 零售云 › 会员资料 | [会员充值](docs/零售云/会员资料/会员充值.md) | `POST /jdy/v2/ls/mall_recharge` |
| 零售云 › 会员资料 | [会员账户余额查询](docs/零售云/会员资料/会员账户余额查询.md) | `GET /jdy/v2/ls/account_balance_info` |
| 零售云 › 会员资料 | [领劵中心查询](docs/零售云/会员资料/领劵中心查询.md) | `GET /jdy/v2/ls/coupon_center` |
| 零售云 › 会员资料 | [优惠券发放(领用)](docs/零售云/会员资料/优惠券发放（领用）.md) | `POST /jdy/v2/ls/coupons_distribute` |
| 零售云 › 会员资料 | [会员优惠券查询](docs/零售云/会员资料/会员优惠券查询.md) | `GET /jdy/v2/ls/coupons` |
| 零售云 › 会员资料 | [会员积分调整](docs/零售云/会员资料/会员积分调整.md) | `POST /jdy/v2/ls/integral_adjust` |
| 零售云 › 会员资料 | [会员详情](docs/零售云/会员资料/会员详情.md) | `GET /jdy/v2/ls/member_detail` |
| 零售云 › 会员资料 | [会员保存](docs/零售云/会员资料/会员保存.md) | `POST /jdy/v2/ls/member` |
| 零售云 › 会员资料 | [会员列表](docs/零售云/会员资料/会员列表.md) | `GET /jdy/v2/ls/member` |
| 零售云 › 会员资料 | [会员级别列表](docs/零售云/会员资料/会员级别列表.md) | `GET /jdy/v2/ls/mb_level` |
| 生产云 › 生产管理 › 倒冲单据生成 | [倒冲单据生成](docs/生产云/生产管理/倒冲单据生成/倒冲单据生成.md) | `POST /jdy/v2/pm/backflush_generate` |
| 生产云 › 生产管理 › 生产任务单 | [生产任务单保存](docs/生产云/生产管理/生产任务单/生产任务单保存.md) | `POST /jdy/v2/pm/mo_task_bill` |
| 生产云 › 生产管理 › 生产任务单 | [材料分录联动查询](docs/生产云/生产管理/生产任务单/材料分录联动查询.md) | `POST /jdy/v2/pm/bom_material` |
| 生产云 › 生产管理 › 生产任务单 | [根据产品查询BOM](docs/生产云/生产管理/生产任务单/根据产品查询BOM.md) | `POST /jdy/v2/pm/bom` |
| 生产云 › 生产管理 › 生产任务单 | [生产任务单列表](docs/生产云/生产管理/生产任务单/生产任务单列表.md) | `GET /jdy/v2/pm/mo_taskbill` |
| 生产云 › 生产管理 › 生产任务单 | [生产任务单详情](docs/生产云/生产管理/生产任务单/生产任务单详情.md) | `GET /jdy/v2/pm/mo_taskbill_detail` |
| 生产云 › 委外管理 › 委外加工单 | [委外加工单保存](docs/生产云/委外管理/委外加工单/委外加工单保存.md) | `POST /jdy/v2/pm/subm_workorder` |
| 生产云 › 委外管理 › 委外加工单 | [委外加工单详情](docs/生产云/委外管理/委外加工单/委外加工单详情.md) | `GET /jdy/v2/pm/subm_workorder_detail` |
| 生产云 › 委外管理 › 委外加工单 | [委外加工单列表](docs/生产云/委外管理/委外加工单/委外加工单列表.md) | `GET /jdy/v2/pm/subm_workorder` |
| 生产云 › 委外管理 › 委外发料单 | [委外发料单保存](docs/生产云/委外管理/委外发料单/委外发料单保存.md) | `POST /jdy/v2/pm/mat_issue_order_save` |
| 生产云 › 委外管理 › 委外发料单 | [委外发料单详情](docs/生产云/委外管理/委外发料单/委外发料单详情.md) | `GET /jdy/v2/pm/mat_issue_order_detail` |
| 生产云 › 委外管理 › 委外发料单 | [委外发料单列表](docs/生产云/委外管理/委外发料单/委外发料单列表.md) | `GET /jdy/v2/pm/mat_issue_order` |
| 生产云 › 委外管理 › 委外退料单 | [委外退料单保存](docs/生产云/委外管理/委外退料单/委外退料单保存.md) | `POST /jdy/v2/pm/mat_order_ret` |
| 生产云 › 委外管理 › 委外退料单 | [委外退料单列表](docs/生产云/委外管理/委外退料单/委外退料单列表.md) | `GET /jdy/v2/pm/mat_order_ret` |
| 生产云 › 委外管理 › 委外退料单 | [委外退料单详情](docs/生产云/委外管理/委外退料单/委外退料单详情.md) | `GET /jdy/v2/pm/mat_order_ret_detail` |
| 生产云 › 委外管理 › 委外产品入库单 | [委外产品入库单保存](docs/生产云/委外管理/委外产品入库单/委外产品入库单保存.md) | `POST /jdy/v2/pm/subm_prodin` |
| 生产云 › 委外管理 › 委外产品入库单 | [委外产品入库单列表](docs/生产云/委外管理/委外产品入库单/委外产品入库单列表.md) | `GET /jdy/v2/pm/subm_prodin` |
| 生产云 › 委外管理 › 委外产品入库单 | [委外产品入库单详情](docs/生产云/委外管理/委外产品入库单/委外产品入库单详情.md) | `GET /jdy/v2/pm/subm_prodin_detail` |
| 生产云 › 委外管理 › 委外产品退货单 | [委外产品退货单列表](docs/生产云/委外管理/委外产品退货单/委外产品退货单列表.md) | `GET /jdy/v2/pm/subm_prod_rtn` |
| 生产云 › 委外管理 › 委外产品退货单 | [委外产品退货单详情](docs/生产云/委外管理/委外产品退货单/委外产品退货单详情.md) | `GET /jdy/v2/pm/subm_prod_rtn_detail` |
| 生产云 › 委外管理 › 委外产品退货单 | [委外产品退货单保存](docs/生产云/委外管理/委外产品退货单/委外产品退货单保存.md) | `POST /jdy/v2/pm/subm_prod_rtn` |
| 基础资料 › 价格资料 › 商品价格资料 | [客户价格资料新增](docs/基础资料/价格资料/商品价格资料/客户价格资料新增.md) | `POST /jdy/v2/bd/customer_price` |
| 基础资料 › 价格资料 › 商品价格资料 | [客户价格资料列表](docs/基础资料/价格资料/商品价格资料/客户价格资料列表.md) | `GET /jdy/v2/bd/customer_price` |
| 基础资料 › 价格资料 › 商品价格资料 | [客户价格资料详情](docs/基础资料/价格资料/商品价格资料/客户价格资料详情.md) | `GET /jdy/v2/bd/customer_price_detail` |
| 基础资料 › 商品资料 › 商品品牌分类 | [商品品牌分类保存](docs/基础资料/商品资料/商品品牌分类/商品品牌分类保存.md) | `POST /jdy/v2/bd/material_brand_group` |
| 基础资料 › 商品资料 › 商品品牌分类 | [商品品牌分类列表](docs/基础资料/商品资料/商品品牌分类/商品品牌分类列表.md) | `GET /jdy/v2/bd/material_brand_group` |
| 基础资料 › 商品资料 › 标签中心 | [商品标签保存](docs/基础资料/商品资料/标签中心/商品标签保存.md) | `POST /jdy/v2/bd/material_label` |
| 基础资料 › 商品资料 › 辅助属性 | [辅助属性保存](docs/基础资料/商品资料/辅助属性/辅助属性保存.md) | `POST /jdy/v2/bd/aux_attribute` |
| 基础资料 › 商品资料 › 辅助属性 | [辅助属性列表](docs/基础资料/商品资料/辅助属性/辅助属性列表.md) | `GET /jdy/v2/bd/aux_attribute` |
| 基础资料 › 商品资料 › 辅助属性分类 | [辅助属性分类保存](docs/基础资料/商品资料/辅助属性分类/辅助属性分类保存.md) | `POST /jdy/v2/bd/aux_type` |
| 基础资料 › 商品资料 › 辅助属性分类 | [辅助属性分类列表](docs/基础资料/商品资料/辅助属性分类/辅助属性分类列表.md) | `GET /jdy/v2/bd/aux_type` |
| 基础资料 › 商品资料 › 商品标签 | [标签保存](docs/基础资料/商品资料/商品标签/标签保存.md) | `POST /jdy/v2/bd/label` |
| 基础资料 › 商品资料 › 商品标签 | [标签列表](docs/基础资料/商品资料/商品标签/标签列表.md) | `GET /jdy/v2/bd/label` |
| 基础资料 › 商品资料 › 商品标签 | [标签详情](docs/基础资料/商品资料/商品标签/标签详情.md) | `GET /jdy/v2/bd/label_detail` |
| 基础资料 › 商品资料 › 商品标签 | [商品标签保存](docs/基础资料/商品资料/商品标签/商品标签保存.md) | `POST /jdy/v2/bd/material_label` |
| 基础资料 › 商品资料 › 商品标签 | [商品标签列表](docs/基础资料/商品资料/商品标签/商品标签列表.md) | `GET /jdy/v2/bd/material_label` |
| 基础资料 › 商品资料 › 商品标签分类 | [标签分类保存](docs/基础资料/商品资料/商品标签分类/标签分类保存.md) | `POST /jdy/v2/bd/label_group` |
| 基础资料 › 商品资料 › 商品标签分类 | [标签分类列表](docs/基础资料/商品资料/商品标签分类/标签分类列表.md) | `GET /jdy/v2/bd/label_group` |
| 基础资料 › 商品资料 › 商品信息 | [外部商品库列表](docs/基础资料/商品资料/商品信息/外部商品库列表.md) | `GET /jdy/v2/bd/outside_material` |
| 基础资料 › 商品资料 › 商品信息 | [商品详情](docs/基础资料/商品资料/商品信息/商品详情.md) | `GET /jdy/v2/bd/material_detail` |
| 基础资料 › 商品资料 › 商品信息 | [商品保存](docs/基础资料/商品资料/商品信息/商品保存.md) | `POST /jdy/v2/bd/material` |
| 基础资料 › 商品资料 › 商品信息 | [商品列表](docs/基础资料/商品资料/商品信息/商品列表.md) | `GET /jdy/v2/bd/material` |
| 基础资料 › 商品资料 › 商品信息 | [商品图片删除](docs/基础资料/商品资料/商品信息/商品图片删除.md) | `DELETE /jdy/v2/bd/material_picture` |
| 基础资料 › 商品资料 › 商品品牌 | [商品品牌保存](docs/基础资料/商品资料/商品品牌/商品品牌保存.md) | `POST /jdy/v2/bd/material_brand` |
| 基础资料 › 商品资料 › 商品品牌 | [商品品牌列表](docs/基础资料/商品资料/商品品牌/商品品牌列表.md) | `GET /jdy/v2/bd/material_brand` |
| 基础资料 › 商品资料 › 商品品牌 | [商品品牌详情](docs/基础资料/商品资料/商品品牌/商品品牌详情.md) | `GET /jdy/v2/bd/material_brand_detail` |
| 基础资料 › 商品资料 › 商品分类 | [商品分类保存](docs/基础资料/商品资料/商品分类/商品分类保存.md) | `POST /jdy/v2/bd/material_group` |
| 基础资料 › 商品资料 › 商品分类 | [商品分类列表](docs/基础资料/商品资料/商品分类/商品分类列表.md) | `GET /jdy/v2/bd/material_group` |
| 基础资料 › 商品资料 › 商品分类 | [商品分类详情](docs/基础资料/商品资料/商品分类/商品分类详情.md) | `GET /jdy/v2/bd/material_group_detail` |
| 基础资料 › 商品资料 › 计量单位 | [计量单位保存](docs/基础资料/商品资料/计量单位/计量单位保存.md) | `POST /jdy/v2/bd/measure_unit` |
| 基础资料 › 商品资料 › 计量单位 | [计量单位列表](docs/基础资料/商品资料/计量单位/计量单位列表.md) | `GET /jdy/v2/bd/measure_unit` |
| 基础资料 › 商品资料 › 计量单位 | [计量单位详情](docs/基础资料/商品资料/计量单位/计量单位详情.md) | `GET /jdy/v2/bd/measure_unit_detail` |
| 基础资料 › 商品资料 › 计量单位 | [商品单位列表](docs/基础资料/商品资料/计量单位/商品单位列表.md) | `GET /jdy/v2/bd/material_unit` |
| 基础资料 › 商品资料 › 计量单位 | [商品单位详情](docs/基础资料/商品资料/计量单位/商品单位详情.md) | `GET /jdy/v2/bd/material_unit_detail` |
| 基础资料 › 商品资料 › 价格资料 | [商品价格策略](docs/基础资料/商品资料/价格资料/商品价格策略.md) | `GET /jdy/v2/bd/material_price` |
| 基础资料 › 业务资料 › 收入类别分类 | [收入类别分类列表](docs/基础资料/业务资料/收入类别分类/收入类别分类列表.md) | `GET /jdy/v2/bd/income_categorization` |
| 基础资料 › 业务资料 › 支出类别分类 | [支出类别分类列表](docs/基础资料/业务资料/支出类别分类/支出类别分类列表.md) | `GET /jdy/v2/bd/pay_out_type_group_list` |
| 基础资料 › 业务资料 › 辅助资料 | [辅助资料详情](docs/基础资料/业务资料/辅助资料/辅助资料详情.md) | `GET /jdy/v2/bd/aux_info_detail` |
| 基础资料 › 业务资料 › 辅助资料 | [辅助资料保存](docs/基础资料/业务资料/辅助资料/辅助资料保存.md) | `POST /jdy/v2/bd/aux_info` |
| 基础资料 › 业务资料 › 辅助资料 | [辅助资料列表](docs/基础资料/业务资料/辅助资料/辅助资料列表.md) | `GET /jdy/v2/bd/aux_info` |
| 基础资料 › 业务资料 › 辅助资料分类 | [辅助资料分类详情](docs/基础资料/业务资料/辅助资料分类/辅助资料分类详情.md) | `GET /jdy/v2/bd/aux_info_type_detail` |
| 基础资料 › 业务资料 › 辅助资料分类 | [辅助资料分类保存](docs/基础资料/业务资料/辅助资料分类/辅助资料分类保存.md) | `POST /jdy/v2/bd/aux_info_type` |
| 基础资料 › 业务资料 › 辅助资料分类 | [辅助资料分类列表](docs/基础资料/业务资料/辅助资料分类/辅助资料分类列表.md) | `GET /jdy/v2/bd/aux_info_type` |
| 基础资料 › 业务资料 › 客户 | [客户保存](docs/基础资料/业务资料/客户/客户保存.md) | `POST /jdy/v2/bd/customer` |
| 基础资料 › 业务资料 › 客户 | [客户列表](docs/基础资料/业务资料/客户/客户列表.md) | `GET /jdy/v2/bd/customer` |
| 基础资料 › 业务资料 › 客户 | [客户详情](docs/基础资料/业务资料/客户/客户详情.md) | `GET /jdy/v2/bd/customer_detail` |
| 基础资料 › 业务资料 › 客户分类 | [客户分类保存](docs/基础资料/业务资料/客户分类/客户分类保存.md) | `POST /jdy/v2/bd/customer_group` |
| 基础资料 › 业务资料 › 客户分类 | [客户分类列表](docs/基础资料/业务资料/客户分类/客户分类列表.md) | `GET /jdy/v2/bd/customer_group` |
| 基础资料 › 业务资料 › 部门 | [部门详情](docs/基础资料/业务资料/部门/部门详情.md) | `GET /jdy/v2/bd/department_detail` |
| 基础资料 › 业务资料 › 部门 | [部门保存](docs/基础资料/业务资料/部门/部门保存.md) | `POST /jdy/v2/bd/department` |
| 基础资料 › 业务资料 › 部门 | [部门列表](docs/基础资料/业务资料/部门/部门列表.md) | `GET /jdy/v2/bd/department` |
| 基础资料 › 业务资料 › 职员 | [职员详情](docs/基础资料/业务资料/职员/职员详情.md) | `GET /jdy/v2/bd/emp_detail` |
| 基础资料 › 业务资料 › 职员 | [职员保存](docs/基础资料/业务资料/职员/职员保存.md) | `POST /jdy/v2/bd/emp` |
| 基础资料 › 业务资料 › 职员 | [职员列表](docs/基础资料/业务资料/职员/职员列表.md) | `GET /jdy/v2/bd/emp` |
| 基础资料 › 业务资料 › 物流公司 | [物流公司详情](docs/基础资料/业务资料/物流公司/物流公司详情.md) | `GET /jdy/v2/bd/logistics_company_detail` |
| 基础资料 › 业务资料 › 物流公司 | [物流公司保存](docs/基础资料/业务资料/物流公司/物流公司保存.md) | `POST /jdy/v2/bd/logistics_company` |
| 基础资料 › 业务资料 › 物流公司 | [物流公司列表](docs/基础资料/业务资料/物流公司/物流公司列表.md) | `GET /jdy/v2/bd/logistics_company` |
| 基础资料 › 业务资料 › 收入类别 | [收入类别保存](docs/基础资料/业务资料/收入类别/收入类别保存.md) | `POST /jdy/v2/bd/income_type` |
| 基础资料 › 业务资料 › 收入类别 | [收入类别列表](docs/基础资料/业务资料/收入类别/收入类别列表.md) | `GET /jdy/v2/bd/income_type` |
| 基础资料 › 业务资料 › 支出类别 | [支出类别保存](docs/基础资料/业务资料/支出类别/支出类别保存.md) | `POST /jdy/v2/bd/payout_type` |
| 基础资料 › 业务资料 › 支出类别 | [支出类别列表](docs/基础资料/业务资料/支出类别/支出类别列表.md) | `GET /jdy/v2/bd/payout_type` |
| 基础资料 › 业务资料 › 结算周期 | [结算期限保存](docs/基础资料/业务资料/结算周期/结算期限保存.md) | `POST /jdy/v2/bd/settling_term` |
| 基础资料 › 业务资料 › 结算周期 | [结算期限列表](docs/基础资料/业务资料/结算周期/结算期限列表.md) | `GET /jdy/v2/bd/settling_term` |
| 基础资料 › 业务资料 › 结算周期 | [结算期限详情](docs/基础资料/业务资料/结算周期/结算期限详情.md) | `GET /jdy/v2/bd/settling_term_detail` |
| 基础资料 › 业务资料 › 仓位 | [仓位详情](docs/基础资料/业务资料/仓位/仓位详情.md) | `GET /jdy/v2/bd/space_detail` |
| 基础资料 › 业务资料 › 仓位 | [仓位保存](docs/基础资料/业务资料/仓位/仓位保存.md) | `POST /jdy/v2/bd/space` |
| 基础资料 › 业务资料 › 仓位 | [仓位列表](docs/基础资料/业务资料/仓位/仓位列表.md) | `GET /jdy/v2/bd/spaces` |
| 基础资料 › 业务资料 › 仓库 | [仓库详情](docs/基础资料/业务资料/仓库/仓库详情.md) | `GET /jdy/v2/bd/store_detail` |
| 基础资料 › 业务资料 › 仓库 | [仓库保存](docs/基础资料/业务资料/仓库/仓库保存.md) | `POST /jdy/v2/bd/store` |
| 基础资料 › 业务资料 › 仓库 | [仓库列表](docs/基础资料/业务资料/仓库/仓库列表.md) | `GET /jdy/v2/bd/store` |
| 基础资料 › 业务资料 › 仓库分类 | [仓库分类保存](docs/基础资料/业务资料/仓库分类/仓库分类保存.md) | `POST /jdy/v2/bd/store_group` |
| 基础资料 › 业务资料 › 仓库分类 | [仓库分类列表](docs/基础资料/业务资料/仓库分类/仓库分类列表.md) | `GET /jdy/v2/bd/store_group` |
| 基础资料 › 业务资料 › 仓库分类 | [仓库分类详情](docs/基础资料/业务资料/仓库分类/仓库分类详情.md) | `GET /jdy/v2/bd/store_group_detail` |
| 基础资料 › 业务资料 › 供应商 | [供应商详情](docs/基础资料/业务资料/供应商/供应商详情.md) | `GET /jdy/v2/bd/supplier_detail` |
| 基础资料 › 业务资料 › 供应商 | [供应商保存](docs/基础资料/业务资料/供应商/供应商保存.md) | `POST /jdy/v2/bd/supplier` |
| 基础资料 › 业务资料 › 供应商 | [供应商列表](docs/基础资料/业务资料/供应商/供应商列表.md) | `GET /jdy/v2/bd/supplier` |
| 基础资料 › 业务资料 › 供应商分类 | [供应商分类保存](docs/基础资料/业务资料/供应商分类/供应商分类保存.md) | `POST /jdy/v2/bd/supplier_group` |
| 基础资料 › 业务资料 › 供应商分类 | [供应商分类列表](docs/基础资料/业务资料/供应商分类/供应商分类列表.md) | `GET /jdy/v2/bd/supplier_group` |
| 基础资料 › BOM单 | [产品查询BOM](docs/基础资料/BOM单/产品查询BOM.md) | `GET /jdy/v2/bd/bom_query` |
| 基础资料 › BOM单 | [BOM单详情](docs/基础资料/BOM单/BOM单详情.md) | `GET /jdy/v2/bd/bom_detail` |
| 基础资料 › BOM单 | [BOM单保存](docs/基础资料/BOM单/BOM单保存.md) | `POST /jdy/v2/bd/bom` |
| 基础资料 › BOM单 | [BOM单列表](docs/基础资料/BOM单/BOM单列表.md) | `GET /jdy/v2/bd/bom` |
| 基础资料 › 财务资料 › 币别 | [币别保存](docs/基础资料/财务资料/币别/币别保存.md) | `POST /jdy/v2/bd/currency` |
| 基础资料 › 财务资料 › 币别 | [币别列表](docs/基础资料/财务资料/币别/币别列表.md) | `GET /jdy/v2/bd/currency` |
| 基础资料 › 财务资料 › 币别 | [币别详情](docs/基础资料/财务资料/币别/币别详情.md) | `GET /jdy/v2/bd/currency_detail` |
| 基础资料 › 财务资料 › 账户管理 | [账户保存](docs/基础资料/财务资料/账户管理/账户保存.md) | `POST /jdy/v2/bd/settlement_account` |
| 基础资料 › 财务资料 › 账户管理 | [账户列表](docs/基础资料/财务资料/账户管理/账户列表.md) | `GET /jdy/v2/bd/settlement_account` |
| 基础资料 › 财务资料 › 结算方式 | [结算方式保存](docs/基础资料/财务资料/结算方式/结算方式保存.md) | `POST /jdy/v2/bd/settlement_type` |
| 基础资料 › 财务资料 › 结算方式 | [结算方式列表](docs/基础资料/财务资料/结算方式/结算方式列表.md) | `GET /jdy/v2/bd/settlement_type` |
| 基础资料 › 财务资料 › 科目 | [科目详情](docs/基础资料/财务资料/科目/科目详情.md) | `GET /jdy/v2/fi/account_detail` |
| 基础资料 › 财务资料 › 科目 | [科目保存](docs/基础资料/财务资料/科目/科目保存.md) | `POST /jdy/v2/fi/account` |
| 基础资料 › 财务资料 › 科目 | [科目列表](docs/基础资料/财务资料/科目/科目列表.md) | `GET /jdy/v2/fi/account` |
| 基础资料 › 财务资料 › 科目类别 | [科目类别列表](docs/基础资料/财务资料/科目类别/科目类别列表.md) | `GET /jdy/v2/fi/account_type` |
| 基础资料 › 财务资料 | [凭证字列表](docs/基础资料/财务资料/凭证字列表.md) | `GET /jdy/v2/fi/voucher_type` |
| 系统设置 | [申请或释放网络锁](docs/系统设置/申请或释放网络锁.md) | `POST /jdy/v2/sys/mutex_operate` |
| 系统设置 | [变动项类型](docs/系统设置/变动项类型.md) | 指南或资料 |
| 系统设置 | [查询网络锁](docs/系统设置/查询网络锁.md) | `GET /jdy/v2/sys/mutex_list` |
| 系统设置 | [第三方消息](docs/系统设置/第三方消息.md) | `POST /jdy/v2/sys/outside_msg` |
| 系统设置 | [自定义字段查询（支持多表体）](docs/系统设置/自定义字段查询（支持多表体）.md) | `GET /jdy/v2/sys/custom_mult_field` |
| 系统设置 | [图片上传](docs/系统设置/图片上传.md) | `POST /jdy/v2/basedata/image_upload` |
| 系统设置 | [获取当前用户功能权限](docs/系统设置/获取当前用户功能权限.md) | `GET /jdy/v2/sys/user_func_perm_list` |
| 系统设置 › 单据追溯 | [单据全链路追溯](docs/系统设置/单据追溯/单据全链路追溯.md) | `POST /jdy/v2/sys/track_all` |
| 系统设置 | [省市区查询](docs/系统设置/省市区查询.md) | `GET /jdy/v2/sys/division_load` |
| 系统设置 | [国家行政区域查询](docs/系统设置/国家行政区域查询.md) | `GET /jdy/v2/sys/country_load` |
| 系统设置 | [自定义字段使用指南](docs/系统设置/自定义字段使用指南.md) | 指南或资料 |
| 系统设置 | [通用操作(审核\反审核\删除)](docs/系统设置/通用操作（审核／反审核／删除）.md) | `POST /jdy/v2/sys/common_operate` |
| 系统设置 | [当前用户信息查询](docs/系统设置/当前用户信息查询.md) | `GET /jdy/v2/sys/current_user_info` |
| 系统设置 | [单据下推](docs/系统设置/单据下推.md) | `POST /jdy/v2/sys/bill_push` |
| 系统设置 | [系统参数查询](docs/系统设置/系统参数查询.md) | `GET /jdy/v2/sys/system_param` |
| 系统设置 | [用户信息列表](docs/系统设置/用户信息列表.md) | `GET /jdy/v2/sys/user_list` |
| 系统设置 | [基础资料及单据类型](docs/系统设置/基础资料及单据类型.md) | 指南或资料 |
| 系统设置 | [附件上传](docs/系统设置/附件上传.md) | `POST /jdy/v2/sys/attachment_upload` |
