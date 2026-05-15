# 示例：登录 Token 关联流程

用户需求：

> 根据接口文档生成 JMeter 脚本，模拟用户登录后查询订单列表。并发 100，持续 20 分钟。

skill 应先输出方案，不直接生成 `.jmx`：

```markdown
## 压测目标

- 场景：登录后查询订单列表
- 并发：100
- 持续时间：20 分钟
- Ramp-up：建议 2 分钟

## 业务场景与接口流程

1. 登录接口 `POST /api/login`
2. 从响应 JSON 中提取 `token`
3. 查询订单列表 `GET /api/orders`
4. Header 中传入 `Authorization: Bearer ${token}`

## 参数化设计

- 使用 `users.csv` 提供 username、password
- 每个线程读取一组账号

## 关联提取设计

- 方案层面使用 JSON 提取器；生成 JMX 时必须使用 JMeter 5.6.x 的 `JSONPostProcessor` 节点，从登录响应中提取 `$.data.token` 到变量 `token`

## 断言设计

- 登录接口断言 HTTP 200，并断言 `code == 0`
- 查询订单接口断言 HTTP 200，并断言响应包含订单列表字段

## 待确认事项

1. 登录 token 的 JSON 路径是否为 `$.data.token`？
2. 是否已有可用于压测的账号池？
3. 查询订单是否会触发后端重计算或缓存穿透风险？

请确认以上压测方案是否符合预期。确认后我再生成 JMeter 脚本和配套文件。
```
