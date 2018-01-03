## API 列表
- 某些API预设了某些必传字段的默认值, 调用时不传参数则使用默认值
- 初始化时已传入的参数无需调用时重复传入, 如`appid` `mchid`
- 签名(sign)会在调用API时自动处理, 无需手动传入
- 随机字符串(nonce_str)会在调用API时自动处理, 无需手动传入

### getPayParams: 获取微信JSSDK支付参数
```
let result = await api.getPayParams({
  out_trade_no: '商户内部订单号',
  body: '商品简单描述',
  total_fee: 100,
  openid: '付款用户的openid'
});
```
##### 相关默认值:
- `trade_type` - JSAPI

### micropay: 扫码支付
```
let result = await api.micropay({
  out_trade_no: '商户内部订单号',
  body: '商品简单描述',
  total_fee: 100,
  auth_code: '1234567890123'
});
```

### unifiedOrder: 微信统一下单
```
let result = await api.unifiedOrder({
  out_trade_no: '商户内部订单号',
  body: '商品简单描述',
  total_fee: 100,
  openid: '用户openid'
});
```
##### 相关默认值:
- `trade_type` - JSAPI
- `notify_url` - 默认为初始化时传入的值或空
- `spbill_create_ip` - 默认为初始化时传入的值或`127.0.0.1`

### orderQuery: 查询订单
```
let result = await api.orderQuery({
  // transaction_id: '微信的订单号',
  out_trade_no: '商户内部订单号'
});
```

### reverse: 撤消订单
```
let result = await api.reverse({
  // transaction_id: '微信的订单号',
  out_trade_no: '商户内部订单号'
});
```

### closeOrder: 关闭订单
```
let result = await api.closeOrder({
  out_trade_no: '商户内部订单号'
});
```

### refund: 申请退款
```
let result = await api.refund({
  // transaction_id: '微信的订单号',
  out_trade_no: '商户内部订单号',
  out_refund_no: '商户内部退款单号',
  total_fee: 100,
  refund_fee: 100
});
```
##### 相关默认值:
- `op_user_id` - 默认为商户号(mchid)

### refundQuery: 查询退款
```
let result = await api.refundQuery({
  // 以下参数4选1
  // transaction_id: '微信的订单号',
  // out_trade_no: '商户内部订单号',
  // out_refund_no: '商户内部退款单号',
  refund_id: '微信退款单号'
});
```

### downloadBill: 下载对帐单
```
// 新增一个format参数: true/false, 不传此参数则默认为false
// format = true时, 如果对帐单存在则会对数据进行格式化返回一个json: {total_title, total_data, list_title, list_data}
// total_title: 统计数据的标题数组["总交易单数","总交易额","总退款金额", ...];
// total_data: 统计数据的数组["3", "88.00", "0.00", ...]
// list_title: 详细数据的标题数组["﻿交易时间","公众账号ID","商户号", ...];
// list_data: 详细数据的二维数据[["2017-12-26 19:20:39","wx12345", "12345", ...], ...];

let result = await api.downloadBill({
  bill_date: '账单的日期'
}, format);
```
##### 相关默认值:
- `bill_type` - ALL
- `format` - false

### transfers: 企业付款
```
let result = await api.transfers({
  partner_trade_no: '商户内部付款订单号',
  openid: '用户openid',
  re_user_name: '用户真实姓名',
  amount: 100,
  desc: '企业付款描述信息'
});
```
##### 相关默认值:
- `check_name` - OPTION_CHECK
- `spbill_create_ip` - 默认为初始化时传入的值或`127.0.0.1`

### transfersQuery: 查询企业付款
```
let result = await api.transfersQuery({
  partner_trade_no: '商户内部付款订单号'
});
```

### sendRedpack: 发放普通红包
```
let result = await api.sendRedpack({
  // mch_billno和mch_autono二选一
  // mch_billno: '商户内部付款订单号',
  mch_autono: '10位当日唯一数字',
  send_name: '商户名称',
  re_openid: '用户openid',
  total_amount: <付款金额(分)>,
  wishing: '红包祝福语',
  act_name: '活动名称',
  remark: '备注信息'
});
```
##### 相关默认值和其它说明:
- `mch_billno` - 商户内部订单号(传入则mch_autono失效)
- `mch_autono` - 当日10位唯一数字, 用于自动处理商户内部订单号逻辑
- `total_num` - 1
- `client_ip` - 默认为初始化时的spbill_create_ip参数值或`127.0.0.1`
- `scene_id` - 空, 当红包金额大于`200元`时必传

### sendGroupRedpack: 发放裂变红包
```
let result = await api.sendGroupRedpack({
  // mch_billno和mch_autono二选一
  // mch_billno: '商户内部付款订单号',
  mch_autono: '10位当日唯一数字',
  send_name: '商户名称',
  re_openid: '种子用户openid',
  total_amount: <付款金额(分)>,
  wishing: '红包祝福语',
  act_name: '活动名称',
  remark: '备注信息'
});
```
##### 相关默认值和其它说明:
- `mch_billno` - 商户内部订单号(传入则mch_autono失效)
- `mch_autono` - 当日10位唯一数字, 用于自动处理商户内部订单号逻辑
- `total_num` - 3, 分裂红包要求值为3~20之间
- `amt_type` - ALL_RAND
- `scene_id` - 空, 当红包金额大于`200元`时必传(文档中未说明)

### redpackQuery: 查询红包记录
```
api.redpackQuery({
  mch_billno: '商户内部付款订单号'
});
```
##### 相关默认值:
- `bill_type` - MCHT
