## 中间件・微信通知(支付结果/退款结果)
```
// middleware参数: 'pay'-支付结果通知<默认>, 'refund'-退款结果通知
// 需自行添加bodyParser接收post data;

// Express中使用
app.use(bodyParser.text({type: '*/xml'}));
app.use('/xxx', api.middlewareForExpress('pay'), (req, res) => {
  let info = req.weixin;
  // 回复SUCCESS
  res.reply();
  // 回复错误
  res.reply('错误信息');
})

// Koa中使用
app.use(bodyParser({
  enableTypes: ['json', 'form', 'text'],
  extendTypes: {
    text: ['text/xml', 'application/xml']
  }
}));
app.use('/xxx', app.middleware('refund'), async ctx => {
  let info = ctx.request.weixin;
  // 回复SUCCESS
  ctx.reply();
  // 回复错误
  ctx.reply('错误信息');
})
```