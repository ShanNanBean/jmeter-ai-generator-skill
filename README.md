# JMeter AI Generator Skill 说明文档

## 1. Skill 目标

`jmeter-ai-generator` 用于根据用户提供的接口资料、文件或对话信息，辅助完成 JMeter 压测脚本设计与生成。

它的核心目标不是直接把接口转换成 `.jmx`，而是先帮助用户完成压测方案设计，经过用户确认后，再生成可维护、可执行、可评审的 JMeter 脚本和配套文件。

核心流程：

```text
资料解析
→ 标准化输入模型
→ 输出压测方案
→ 用户评审
→ 修改方案或确认
→ 生成前校验
→ 生成 JMeter 脚本和配套文件
```

## 2. 适用场景

适用于以下需求：

- 根据接口文档设计 JMeter 压测方案
- 根据 OpenAPI / Swagger 生成 JMeter 脚本
- 根据 Postman Collection 转换压测脚本
- 根据 HAR 抓包分析业务链路并设计压测脚本
- 根据 curl 请求生成单接口或业务链路压测脚本
- 根据用户口述需求设计压测方案
- 审查、优化或扩展已有 `.jmx` 文件
- 输出压测执行说明、数据文件和报告生成命令

## 3. 支持的输入类型

Skill 支持从以下来源提取压测信息：

| 输入类型 | 支持能力 |
| --- | --- |
| 自然语言描述 | 识别业务场景、并发目标、压测目标、约束条件 |
| OpenAPI / Swagger | 解析接口路径、方法、参数、schema、鉴权、响应码 |
| Postman Collection | 解析请求分组、环境变量、Headers、Body、Tests、Pre-request Script |
| HAR 文件 | 解析真实请求顺序、Header、Cookie、Query、Body、会话流程 |
| curl 命令 | 解析单个请求的方法、URL、Header、Cookie、Body |
| Markdown / Word 风格接口文档 | 提取接口表格、参数说明、示例请求、示例响应 |
| 现有 `.jmx` | 分析线程组、Sampler、断言、提取器、定时器、变量配置 |
| CSV 数据说明 | 设计参数化数据文件和字段 |

## 4. 核心工作流

### 4.1 第一步：理解输入

Skill 会先读取用户提供的文件或对话信息，识别：

- 被压测系统
- 测试环境
- 授权上下文
- 接口清单
- 业务流程
- 鉴权方式
- 动态参数
- 压测目标
- 数据准备方式
- 成功标准
- 风险点

如果信息不足，Skill 应先提问，而不是直接生成脚本。

### 4.2 第二步：生成压测方案

Skill 会先输出压测方案，通常包含：

- 压测目标
- 接口文档解析结果
- 输入信息摘要
- 业务场景与接口流程
- 压测类型与负载模型
- JMeter 脚本结构
- 线程组、阶段与调度设计
- 参数化与测试数据设计
- 鉴权、会话与 Header 设计
- 关联提取与动态变量设计
- 断言与成功标准设计
- 定时器、吞吐控制、Pacing 与思考时间
- 超时、重试、错误处理与限流约束
- 数据准备、数据隔离与清理方案
- 缓存、幂等与环境依赖
- 结果收集、指标与报告
- 监控建议
- 风险点与前置条件
- 待确认事项

### 4.3 第三步：用户评审方案

Skill 不会在方案输出后立即生成 `.jmx`。

用户需要先评审方案：

- 如果方案不合理，用户指出问题，Skill 先修改方案
- 如果方案合理，用户回复“合理 / 确认 / 可以生成”等明确确认语句
- 只有在用户确认后，Skill 才生成 JMeter 脚本和配套文件

### 4.4 第四步：生成 JMeter 脚本

确认后，Skill 会根据方案生成：

- `.jmx` 压测脚本
- CSV 参数化数据文件
- README 使用说明
- 压测方案备份
- 执行记录说明
- 报告目录占位说明

## 5. 标准化输入模型

为了降低对模型自由发挥的依赖，Skill 会先把不同来源的信息整理成统一结构：

```yaml
test_context:
  system: ""
  environment: ""
  authorization_confirmed: false
  base_url: ""
  jmeter_version:
    target: "5.6.x"
    user_specified: false
    compatibility_risk: []
  test_type: ""
  load_model: ""
  targets:
    concurrency: ""
    throughput: ""
    duration: ""
    ramp_up: ""
    response_time: ""
    error_rate: ""
  scenarios:
    - name: ""
      weight: ""
      steps: []
  api_inventory:
    - name: ""
      method: ""
      path: ""
      headers: []
      query: []
      body: ""
      response: ""
      auth_required: true
      dependencies: []
      extractors: []
      assertions: []
  data:
    parameter_files: []
    generated_values: []
    uniqueness: ""
    cleanup: ""
  execution:
    jmeter_mode: "cli"
    distributed: false
    plugins_required: []
  unknowns: []
  assumptions: []
```

这个模型用于：

- 生成压测方案
- 识别信息缺口
- 处理多来源冲突
- 生成 JMeter 脚本
- 输出说明文档

## 6. 资料解析优先级

当多个输入来源描述同一个接口或配置时，默认按以下优先级处理：

```text
现有 JMX
> 当前对话明确要求
> OpenAPI / Swagger
> Postman Collection
> HAR
> curl
> 非结构化文档
> 推断
```

如果资料之间存在冲突，Skill 会：

1. 优先采用高优先级来源
2. 在方案中列出冲突点
3. 如果冲突影响脚本正确性，先询问用户确认

## 7. 接口文档解析策略

### 7.1 OpenAPI / Swagger

解析内容：

- `servers`
- `paths`
- HTTP method
- request parameters
- request body schema
- response schema
- status codes
- security schemes
- examples

如果缺少示例请求体，Skill 可以根据 schema 生成候选 payload，但必须标记为待确认。

### 7.2 Postman Collection

解析内容：

- folder 结构
- request 顺序
- method / URL / headers / body
- collection variables
- environment variables
- pre-request scripts
- tests

如果环境变量缺失，生成脚本时应使用占位变量。

### 7.3 HAR 文件

解析内容：

- 请求发生顺序
- URL、Query、Header、Cookie、Body
- 登录态和 Cookie 变化
- 业务请求和静态资源请求

默认过滤：

- 图片
- CSS
- JS
- 字体
- favicon
- 其他非业务静态资源

除非用户明确要求保留。

### 7.4 curl

解析内容：

- method
- URL
- headers
- cookies
- body
- multipart / file upload hints

如果只提供一个 curl，默认只设计单请求压测，不臆造完整业务链路。

### 7.5 非结构化文档

解析内容：

- 接口表格
- 参数表
- 示例请求
- 示例响应
- 业务流程描述
- 字段说明

如果文档缺少接口调用顺序，Skill 会给出候选流程，并要求用户确认。

## 8. 压测设计考虑项

Skill 设计压测方案时，需要考虑的不只是接口转换，还包括：

### 8.1 压测类型

- 基准测试
- 负载测试
- 容量测试
- 压力测试
- 峰值测试
- 尖峰测试
- 稳定性测试
- 故障恢复测试
- 回归性能测试

### 8.2 负载模型

- 固定并发
- 阶梯加压
- 固定吞吐
- 峰值冲击
- 长时间稳定运行
- 混合业务场景
- 多角色用户比例
- 读写比例

### 8.3 数据模型

- 账号池
- 唯一数据
- 可复用数据
- 数据耗尽策略
- 数据清理策略
- 数据隔离
- 参数文件字段设计

### 8.4 鉴权与会话

- 登录接口
- Token 提取
- Token 刷新
- Cookie 管理
- CSRF Token
- nonce
- timestamp
- signature
- sessionId
- logout 行为

### 8.5 动态关联

常见动态变量：

- token
- userId
- orderId
- businessId
- traceId
- correlationId
- uploadId
- cartId
- paymentId
- pagination cursor

### 8.6 断言设计

断言不应只判断 HTTP 200，还应考虑：

- HTTP 状态码
- 业务状态码
- 响应字段
- JSON Path
- JSON Schema
- 响应内容
- 响应时间阈值
- 错误码白名单

### 8.7 稳定性与风险

需要考虑：

- 超时
- 重试
- 限流
- 缓存冷热
- 幂等性
- 数据污染
- 第三方依赖
- 数据库压力
- MQ 堆积
- 连接池耗尽
- 端口耗尽
- 回滚方案

## 9. 生成前校验清单

在生成 `.jmx` 前，Skill 应检查：

- [ ] 已定义 base URL 或 protocol/host/port 变量
- [ ] 至少有一个可执行的业务场景
- [ ] 每个场景都有明确请求顺序和请求数据
- [ ] 鉴权 / 会话处理已定义或确认不需要
- [ ] 后续请求依赖的动态值有提取器或数据来源
- [ ] 参数文件和字段已定义
- [ ] 断言和成功标准已定义
- [ ] 线程组、Ramp-up、持续时间 / 循环次数、Pacing 已定义
- [ ] 超时、重试、限流或默认策略已说明
- [ ] 正式压测使用轻量 Listener
- [ ] 真实密钥不会写入脚本
- [ ] 数据副作用、清理和环境保护已说明

如果缺少必需字段，Skill 不应生成看似完整但不可运行的脚本。

## 10. 降级模式

当输入信息不足或存在明显歧义时，Skill 使用安全降级策略。

| 模式 | 使用场景 | 行为 |
| --- | --- | --- |
| Design-only fallback | 信息不足但可设计方案 | 只输出方案和问题，不生成文件 |
| Skeleton fallback | 用户明确要求骨架 | 生成带占位符的非最终 `.jmx` 骨架 |
| Single-request fallback | 只提供单个 curl 或单接口 | 只生成单请求压测方案 |
| Review fallback | 提供已有 `.jmx` 但需求不清 | 先审查问题，不直接重写 |

Skill 必须明确说明当前输出是：

- 最终方案
- 候选方案
- 仅设计
- 骨架方案

## 11. 标准输出目录

确认生成后，默认输出结构：

```text
jmeter-output/
  README.md
  plans/
    test-plan.jmx
  data/
    users.csv
    test-data.csv
  reports/
    placeholder note
  notes/
    pressure-test-plan.md
    run-notes.md
```

说明：

| 路径 | 说明 |
| --- | --- |
| `README.md` | 使用说明、执行命令、变量说明 |
| `plans/` | JMeter `.jmx` 脚本 |
| `data/` | CSV 参数化数据 |
| `reports/` | 报告输出目录说明 |
| `notes/pressure-test-plan.md` | 已确认的压测方案 |
| `notes/run-notes.md` | 执行注意事项、冒烟验证、正式压测建议 |

## 12. JMeter 脚本生成规范

生成 `.jmx` 时应遵循：

- 使用清晰的 Test Plan 名称
- 使用 User Defined Variables 管理环境变量
- 使用 HTTP Request Defaults 管理协议、host、port、timeout；生成原始 JMX 时，底层 `ConfigTestElement` 必须包含 `HTTPsampler.Arguments` 的 `elementProp`，即使没有默认参数也要生成空 Arguments，避免 `Property HTTPsampler.Arguments is unset`。
- 使用 HTTP Header Manager 管理公共 Header
- 使用 HTTP Cookie Manager 管理 Cookie
- 需要缓存行为时使用 HTTP Cache Manager
- 使用 CSV Data Set Config 管理账号池和业务数据
- 使用 JMeter 5.6.x 兼容的 JSONPostProcessor 进行 JSON 提取，不要写成 `<JSONExtractor>`
- 使用 Response Assertion / JSON Assertion / Duration Assertion / JSR223 Assertion 设置断言
- 使用 Transaction Controller 包裹业务事务
- 使用 Timer 控制 think time、pacing、吞吐或集合点
- 正式压测避免重量级 GUI Listener
- 不硬编码真实密钥
- 调试配置与正式压测配置应区分

## 13. JMeter 版本兼容策略

默认目标版本为 JMeter 5.6.x，推荐使用 JMeter 5.6.3 执行生成脚本。

如果用户指定目标 JMeter 版本，Skill 应按用户指定版本生成，并在方案中声明：

- 目标 JMeter 版本
- 是否为用户指定版本
- 使用的核心组件
- 是否使用插件组件
- 已知版本兼容风险

如果用户未指定版本，按 JMeter 5.6.x 生成，并明确说明“未指定 JMeter 版本，默认按 JMeter 5.6.x 生成”。

Skill 不应承诺兼容所有 JMeter 版本。对于低于 5.6.x 或无法确认兼容性的版本，应采用保守策略：

- 优先使用 HTTP Request、Header Manager、Cookie Manager、CSV Data Set Config、Response Assertion、基础 Timer 等核心组件
- 避免未经确认的插件组件、自定义线程组、第三方 Listener
- 对 JSON 提取、JSON 断言、JSR223、WebSocket/SSE 等版本敏感能力标记风险
- 如需严格兼容旧版本，建议用户提供该版本 JMeter 导出的可用 `.jmx` 样例作为参考
- 无法确认时，只生成明确标记的骨架脚本或先输出方案，不承诺可直接运行

## 14. JMX XML 兼容性规则

生成原始 `.jmx` XML 时，必须使用 JMeter 内部 test element 类名，不能直接使用界面显示名或臆造 XML 节点名。

JMeter `.jmx` 文件使用 `testElement` + 兄弟级 `hashTree` 交替结构。不要把 `<hashTree>` 写进 `ThreadGroup`、`OnceOnlyController`、`TransactionController`、`HTTPSamplerProxy`、`HeaderManager`、`JSONPostProcessor` 或断言等 test element 内部。

正确结构：

```xml
<OnceOnlyController guiclass="OnceOnlyControllerGui" testclass="OnceOnlyController" testname="Once Only Login" enabled="true">
  <boolProp name="OnceOnlyController.continue_forever">false</boolProp>
</OnceOnlyController>
<hashTree>
  <!-- 子 Sampler / Controller 放在这里 -->
</hashTree>
```

错误结构，会导致 `ListedHashTree cannot be cast to JMeterProperty` 之类加载错误：

```xml
<OnceOnlyController guiclass="OnceOnlyControllerGui" testclass="OnceOnlyController" testname="Once Only Login" enabled="true">
  <boolProp name="OnceOnlyController.continue_forever">false</boolProp>
  <hashTree>
    <!-- 错误：hashTree 被嵌入 controller 元素内部 -->
  </hashTree>
</OnceOnlyController>
```

每个 test element 生成后都应检查：

- test element 内部只包含支持的 `*Prop`、`elementProp`、`collectionProp` 或合法属性节点
- 子执行树必须放在紧随其后的兄弟级 `<hashTree>` 中
- 没有子节点时使用空的兄弟级 `<hashTree/>` 或 `<hashTree></hashTree>`
- `TestPlan`、`ThreadGroup`、`OnceOnlyController`、`TransactionController` 等容器元素也必须遵守兄弟级 `hashTree` 规则
- PostProcessor、PreProcessor、Assertion、Timer、Config Element、Listener 即使没有子节点，也应有对应的空兄弟级 `hashTree`

JMeter 5.6.x 中，JSON 提取器应生成：

```xml
<JSONPostProcessor guiclass="JSONPostProcessorGui" testclass="JSONPostProcessor" testname="Extract token" enabled="true">
  <stringProp name="JSONPostProcessor.referenceNames">token</stringProp>
  <stringProp name="JSONPostProcessor.jsonPathExprs">$.data.token</stringProp>
  <stringProp name="JSONPostProcessor.match_numbers">1</stringProp>
  <stringProp name="JSONPostProcessor.defaultValues">NOT_FOUND</stringProp>
</JSONPostProcessor>
```

不要生成：

```xml
<JSONExtractor>...</JSONExtractor>
```

JMeter Counter 也不能写成 `<Counter>`。JMeter 5.6.x 中计数器应使用 `CounterConfig`：

```xml
<CounterConfig guiclass="CounterConfigGui" testclass="CounterConfig" testname="Counter" enabled="true">
  <stringProp name="CounterConfig.start">1</stringProp>
  <stringProp name="CounterConfig.end"></stringProp>
  <stringProp name="CounterConfig.incr">1</stringProp>
  <stringProp name="CounterConfig.name">counter</stringProp>
  <stringProp name="CounterConfig.format"></stringProp>
  <boolProp name="CounterConfig.per_user">false</boolProp>
  <boolProp name="CounterConfig.reset_on_tg_iteration">false</boolProp>
</CounterConfig>
<hashTree/>
```

不要生成：

```xml
<Counter>...</Counter>
```

常见 JMeter 5.6.x 元素映射：

| UI 名称 | JMX testclass | XML 节点 |
| --- | --- | --- |
| JSON Extractor | `JSONPostProcessor` | `<JSONPostProcessor>` |
| Regular Expression Extractor | `RegexExtractor` | `<RegexExtractor>` |
| Boundary Extractor | `BoundaryExtractor` | `<BoundaryExtractor>` |
| XPath2 Extractor | `XPath2Extractor` | `<XPath2Extractor>` |
| Response Assertion | `ResponseAssertion` | `<ResponseAssertion>` |
| JSON Assertion | `JSONPathAssertion` | `<JSONPathAssertion>` |
| HTTP Request | `HTTPSamplerProxy` | `<HTTPSamplerProxy>` |
| HTTP Header Manager | `HeaderManager` | `<HeaderManager>` |
| HTTP Cookie Manager | `CookieManager` | `<CookieManager>` |
| HTTP Cache Manager | `CacheManager` | `<CacheManager>` |
| CSV Data Set Config | `CSVDataSet` | `<CSVDataSet>` |
| Counter Config | `CounterConfig` | `<CounterConfig>` |

HTTP Request Defaults / `ConfigTestElement` 即使没有默认参数，也必须包含空的 `HTTPsampler.Arguments`：

```xml
<ConfigTestElement guiclass="HttpDefaultsGui" testclass="ConfigTestElement" testname="HTTP Request Defaults" enabled="true">
  <elementProp name="HTTPsampler.Arguments" elementType="Arguments" guiclass="HTTPArgumentsPanel" testclass="Arguments" testname="User Defined Variables" enabled="true">
    <collectionProp name="Arguments.arguments"/>
  </elementProp>
  <stringProp name="HTTPSampler.domain">${host}</stringProp>
  <stringProp name="HTTPSampler.protocol">${protocol}</stringProp>
  <stringProp name="HTTPSampler.port">${port}</stringProp>
</ConfigTestElement>
<hashTree/>
```

如果省略 `HTTPsampler.Arguments`，JMeter 可能出现 `Property HTTPsampler.Arguments is unset`。

JMX 中的属性标签类型必须匹配 JMeter XStream 加载器期望的值类型。不要把 `${batchSize}`、`${threads}`、`${__P(batchSize,1)}`、`${__groovy(...)}` 这类 JMeter 变量或函数写进 `<intProp>` / `<longProp>` 等数字属性标签，否则 JMeter 在加载 `.jmx` 时会先按 Java 数字解析，运行前就报错，例如：

```text
NumberFormatException: For input string: "${batchSize}"
```

Loop Controller 的循环次数应始终使用 `stringProp`，即使默认值是数字，也方便 `-J` 参数或 JMeter 变量覆盖：

```xml
<LoopController guiclass="LoopControlPanel" testclass="LoopController" testname="Business Loop" enabled="true">
  <boolProp name="LoopController.continue_forever">false</boolProp>
  <stringProp name="LoopController.loops">${__P(batchSize,1)}</stringProp>
</LoopController>
<hashTree>
  <!-- 子 Sampler / Controller 放在这里 -->
</hashTree>
```

不要生成这种无效写法：

```xml
<LoopController guiclass="LoopControlPanel" testclass="LoopController" testname="Business Loop" enabled="true">
  <boolProp name="LoopController.continue_forever">false</boolProp>
  <intProp name="LoopController.loops">${batchSize}</intProp>
</LoopController>
```

生成可配置负载参数时，遵循以下属性标签规则：

| JMeter 属性 | 可配置时的正确 XML 标签 | 示例 |
| --- | --- | --- |
| `LoopController.loops` | `stringProp` | `<stringProp name="LoopController.loops">${__P(batchSize,1)}</stringProp>` |
| `ThreadGroup.num_threads` | `stringProp` | `<stringProp name="ThreadGroup.num_threads">${__P(threads,10)}</stringProp>` |
| `ThreadGroup.ramp_time` | `stringProp` | `<stringProp name="ThreadGroup.ramp_time">${__P(rampUp,60)}</stringProp>` |
| `ThreadGroup.duration` | `stringProp` | `<stringProp name="ThreadGroup.duration">${__P(duration,600)}</stringProp>` |
| `ThreadGroup.delay` | `stringProp` | `<stringProp name="ThreadGroup.delay">${__P(delay,0)}</stringProp>` |

只有当值是纯数字字面量且不含 `${...}` 或 JMeter 函数时，才使用 `<intProp>` / `<longProp>`。如果字段可能通过 `-J` 或用户变量覆盖，并且 JMeter 支持该属性使用字符串表达式，应优先使用 `stringProp`。

生成后应检查所有 XML 节点是否是目标 JMeter 版本支持的 testclass。

## 15. 推荐执行命令

命令行执行：

```bash
jmeter -n -t plans/test-plan.jmx -l results.jtl -e -o reports/html
```

覆盖变量示例：

```bash
jmeter -n -t plans/test-plan.jmx \
  -Jprotocol=https \
  -Jhost=example.test \
  -Jport=443 \
  -Jthreads=100 \
  -Jduration=1800 \
  -l results.jtl \
  -e -o reports/html
```

正式压测前建议先冒烟验证：

```bash
jmeter -n -t plans/test-plan.jmx \
  -Jthreads=1 \
  -Jduration=60 \
  -l smoke-results.jtl
```

## 16. 安全边界

因为 JMeter 脚本可以产生大量请求，Skill 需要遵守以下边界：

- 对公网、第三方、生产环境或高并发目标，应先确认授权
- 优先建议在测试、预发、灰度或隔离环境压测
- 不帮助进行破坏性压测、拒绝服务、未授权目标测试或规避检测
- 不在脚本中写入真实密钥、真实密码或敏感 Token
- 对可能产生真实业务数据的接口，应要求确认清理方案

## 17. 用户确认规则

Skill 输出方案后，应提示：

```text
请先评审以上压测方案。
如果不合理，请指出需要修改的地方，我会先调整方案；
如果方案合理，请回复“合理 / 确认 / 可以生成”，我再生成 JMeter 脚本和配套文件。
```

触发生成的明确表达包括：

- 合理
- 确认
- 可以生成
- 按这个生成
- 通过
- go ahead

如果用户反馈“不合理”或提出修改意见，Skill 必须先修改方案，不得直接生成 `.jmx`。

## 18. 示例交互

用户：

```text
根据这个 OpenAPI 文档生成 JMeter 脚本，目标 200 并发，持续 30 分钟。
```

Skill 应先输出：

```markdown
## 压测目标
...

## 接口文档解析结果
...

## 业务场景与接口流程
...

## 参数化与测试数据设计
...

## 关联提取与动态变量设计
...

## 待确认事项
1. 登录 token 的 JSONPath 是否为 $.data.token？
2. 是否已有压测账号池？
3. 是否允许创建真实订单？

请先评审以上压测方案。如果不合理，请指出需要修改的地方；如果合理，请回复“确认/可以生成”。
```

用户：

```text
方案合理，可以生成。
```

Skill 再生成：

```text
jmeter-output/
  README.md
  plans/test-plan.jmx
  data/users.csv
  notes/pressure-test-plan.md
  notes/run-notes.md
```

## 19. 维护建议

后续可以继续增强：

- 增加更多 JMeter 组件模板
- 增加 OpenAPI 到 JMX 的专用映射规则
- 增加 Postman Collection 转换示例
- 增加 HAR 静态资源过滤规则示例
- 增加常见鉴权模板，如 JWT、OAuth2、Cookie Session、签名鉴权
- 增加分布式压测模板
- 增加 WebSocket / SSE 压测模板
- 增加数据库、MQ、缓存监控清单模板
