# JMeter 压测方案模板

## 压测目标

- 目标系统：
- 测试环境：
- 目标 JMeter 版本：默认 5.6.x / 用户指定版本
- 版本兼容风险：
- 授权确认：
- 测试类型：基准测试 / 负载测试 / 容量测试 / 压力测试 / 峰值测试 / 稳定性测试 / 尖峰测试 / 故障恢复测试
- 业务场景：
- 并发目标：
- 持续时间：
- Ramp-up / 阶梯加压：
- Warmup / Steady / Cooldown：
- 吞吐目标：
- 响应时间目标：
- 成功率 / 错误率目标：
- 停止条件：

## 输入信息摘要

- 已提供资料：
- 文档格式：OpenAPI / Swagger / Postman / HAR / curl / Markdown / 现有 JMX / 其他
- 解析优先级：现有 JMX > 当前对话明确要求 > OpenAPI/Swagger > Postman > HAR > curl > 非结构化文档 > 推断
- 目标 JMeter 版本：
- 版本兼容风险：
- 已识别接口：
- 已识别环境：
- 已识别鉴权方式：
- 信息冲突：
- 关键假设：

## 标准化输入模型

- 测试上下文：
- 场景列表与占比：
- 接口清单：
- 数据模型：
- 执行模型：
- 未知项：
- 假设项：
- 输出状态：最终方案 / 候选方案 / 仅设计 / 骨架方案

## 确定性决策规则

- 优先使用用户当前明确要求。
- 优先使用结构化资料，不优先使用推断。
- 多资料冲突时，按解析优先级处理并列出冲突。
- 缺失必需字段时，不猜测，列入待确认。
- 可选字段缺失时，采用保守默认值并明确标注假设。
- 只有用户明确确认方案合理后才生成脚本。

## 接口文档解析结果

| 接口 | 方法 | 路径 | 请求数据 | 响应数据 | 鉴权 | 依赖/关联 | 疑问 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

### 解析字段核对表

| 字段 | 是否生成可运行脚本必需 | 识别来源 | 缺失处理 |
| --- | --- | --- | --- |
| base URL / 环境 | 是 | server、host、collection env、HAR、用户说明 | 询问用户，或仅生成占位骨架 |
| 业务流程顺序 | 是 | 目录顺序、HAR 顺序、用户说明、接口命名 | 给出候选流程并要求确认 |
| method/path | 是 | API spec、request、curl、HAR | 缺失则不能生成可运行 sampler |
| headers | 通常需要 | 示例、鉴权方案、HAR | 仅保留必要默认项并标注未知 |
| body/query | 通常需要 | schema、示例、curl、HAR | 生成候选 payload 并标注待确认 |
| auth/session | 通常需要 | security scheme、headers、cookies、登录流程 | 询问用户，不假设 token 格式 |
| 动态变量 | 通常需要 | 响应示例、后续请求引用 | 只有来源明确时才设计提取器 |
| 断言 | 是 | 响应码、业务码、SLO | 默认 HTTP 状态 + 已知业务字段 |
| 数据来源 | 视场景而定 | CSV、示例、用户说明 | 使用占位并定义必需列 |

### 解析问题与补充方案

- 文档缺少 base URL 时：要求用户提供测试环境地址，脚本中使用变量占位。
- 文档缺少示例请求体时：根据 schema 生成候选 payload，并标记为待确认。
- 文档缺少鉴权说明时：先询问鉴权方式，不直接假设 token/cookie。
- 文档字段含义不清时：在方案中列出字段疑问，避免生成不可运行脚本。
- 文档存在多个版本或环境时：要求确认目标版本和环境。
- 文档无法表达业务顺序时：根据接口命名推断候选流程，并要求用户确认。
- 文档没有动态 ID 来源时：设计关联提取方案或要求用户提供前置接口。
- Postman/HAR 含敏感值时：生成脚本时使用变量或占位符替代。
- HAR 记录包含静态资源时：默认过滤图片、CSS、JS、字体等非业务请求，除非用户要求保留。
- curl 缺少上下文时：只转换当前请求，并询问是否属于业务链路的一部分。

## 业务场景与接口流程

1. 
2. 
3. 

## JMeter 版本兼容策略

- 默认目标版本：JMeter 5.6.x
- 推荐执行版本：JMeter 5.6.3
- 用户指定版本：
- 兼容策略：默认 5.6.x / 按用户指定版本 / 旧版本保守组件 / 骨架输出
- 插件依赖：无 / 待确认 / 需要安装
- 版本敏感组件：JSON 提取 / JSON 断言 / JSR223 / 插件线程组 / WebSocket-SSE / 第三方 Listener
- 兼容风险：

## JMeter 脚本结构

- Test Plan：
- User Defined Variables：
- HTTP Request Defaults：
- HTTP Header Manager：
- HTTP Cookie Manager：
- HTTP Cache Manager：
- DNS Cache Manager（如需要）：
- Thread Group / setUp Thread Group / tearDown Thread Group：
- Transaction Controller：
- CSV Data Set Config：
- Samplers：
- PreProcessor / PostProcessor：
- Extractors：JSON 提取使用 JMeter 5.6.x 的 `JSONPostProcessor`，不要生成无效的 `<JSONExtractor>` 节点
- Assertions：
- Timers：
- Listeners：

## 线程组、阶段与负载模型

- 负载模型：固定并发 / 阶梯加压 / 固定吞吐 / 尖峰 / 长稳 / 混合场景
- 线程数：
- Ramp-up：
- Warmup：
- Steady State：
- Cooldown：
- 循环次数 / 持续时间：
- 调度器设置：
- Pacing / Think Time：
- 场景占比：
- 分布式压测：需要 / 不需要 / 待确认

## 参数化与测试数据设计

| 参数 | 来源 | 使用位置 | 共享模式 | 是否唯一 | 说明 |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

- 数据准备：
- 数据隔离：
- 数据耗尽策略：循环 / 停止线程 / 停止测试 / 待确认
- 数据清理：

## 关联提取与动态变量设计

| 变量 | 提取方式 | 来源接口 | 后续使用位置 | 缺失时处理 |
| --- | --- | --- | --- | --- |
| | | | | |

- Token / Cookie：
- CSRF / nonce / timestamp / signature：
- 业务 ID：
- 分页游标 / 上传 ID / 会话 ID：

## 断言与成功标准设计

| 接口 | 断言内容 | 成功标准 | 失败处理 |
| --- | --- | --- | --- |
| | | | |

- HTTP 状态码：
- 业务状态码：
- 响应字段 / JSON Schema：
- 响应时间阈值：
- 错误码白名单：

## Header、Cookie 与鉴权设计

- 鉴权方式：
- 登录频率：每线程一次 / 每迭代一次 / 共享 token / 待确认
- Token 刷新：
- Cookie 处理：
- Header 设计：
- 敏感信息处理：使用变量或占位符，不硬编码密钥

## 定时器、吞吐控制、Pacing 与思考时间

- 思考时间：
- Pacing：
- 固定吞吐控制：
- 集合点 / 同步定时器：
- 限流约束：

## 超时、重试与错误处理

- 连接超时：
- 响应超时：
- 重试策略：
- 失败是否继续：
- 熔断/停止条件：

## 缓存、幂等与环境依赖

- 缓存策略：冷缓存 / 热缓存 / 待确认
- 幂等性风险：
- 第三方依赖：真实调用 / Mock / Stub / 待确认
- 数据库 / MQ / Redis / 搜索 / 对象存储依赖：

## 结果收集与报告

- `.jtl` 结果文件：
- HTML 报告：
- 聚合报告：
- 错误明细：
- 关键指标：TPS、QPS、RT、平均值、中位数、P90/P95/P99、错误率、吞吐量、Apdex/SLA
- 报告保留策略：

## 监控建议

- 应用服务：CPU、内存、线程、GC、错误日志、线程池、连接池
- 数据库：连接数、慢 SQL、锁等待、CPU、IO、事务、索引命中
- 缓存：命中率、延迟、连接数、内存、淘汰数
- MQ：堆积、消费速率、失败重试、死信
- 网关/Nginx：状态码、响应时间、带宽、限流、连接数
- JVM：堆、非堆、GC 次数/耗时、Safepoint
- 链路追踪：慢调用、错误调用、下游依赖耗时
- 机器与网络：CPU、Load、内存、磁盘 IO、网络 IO、端口耗尽

## 风险点与前置条件

- 授权与测试窗口：
- 环境容量保护：
- 数据污染/清理：
- 第三方费用或调用限制：
- 生产影响风险：
- 回滚方案：

## 待确认事项

1. 
2. 
3. 

## 生成前校验清单

- [ ] 已定义 base URL 或 protocol/host/port 变量
- [ ] 至少有一个可执行的业务场景
- [ ] 每个场景都有明确请求顺序和请求数据
- [ ] 鉴权/会话处理已定义或确认不需要
- [ ] 后续请求依赖的动态值有提取器或数据来源
- [ ] 参数文件和字段已定义
- [ ] 断言和成功标准已定义
- [ ] 线程组、Ramp-up、持续时间/循环次数、Pacing 已定义
- [ ] 超时、重试、限流或默认策略已说明
- [ ] 正式压测使用轻量 Listener
- [ ] 真实密钥不会写入脚本
- [ ] 数据副作用、清理和环境保护已说明
- [ ] 所有 XML 节点均使用目标 JMeter 版本支持的 testclass/tag，尤其不要生成 `<JSONExtractor>`、`<Counter>` 等 UI 名称或臆造节点
- [ ] 可配置数字参数不要把 `${...}` 或 JMeter 函数写入 `<intProp>` / `<longProp>`；`LoopController.loops`、`ThreadGroup.num_threads`、`ThreadGroup.ramp_time`、`ThreadGroup.duration` 等可覆盖字段使用 `stringProp`
- [ ] HTTP Request Defaults / HTTP config elements include `HTTPsampler.Arguments` even when no default query/body arguments are configured
- [ ] 所有 JMX test element 与 hashTree 使用兄弟级交替结构，未将 hashTree 嵌入 test element 内部

## 方案评审与生成触发

- 如果以上方案不合理：请指出需要修改的部分，我会先调整方案，不生成脚本。
- 如果以上方案合理：请回复“合理 / 确认 / 可以生成”，我再生成 JMeter `.jmx` 脚本和配套文件。

## 确认后将生成的文件

```text
jmeter-output/
  README.md
  plans/
    test-plan.jmx
  data/
    users.csv（如需要）
    test-data.csv（如需要）
  reports/
    placeholder note
  notes/
    pressure-test-plan.md
    run-notes.md
```

- 脚本命名：小写 kebab-case
- 正式执行：默认 CLI 模式
- 调试与正式压测 Listener 分离
- 冒烟验证：正式压测前先用小并发验证链路
