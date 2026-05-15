---
name: jmeter-ai-generator
description: Design JMeter load test plans from user-provided files or conversation context, then generate scripts only after user confirmation.
---

# JMeter AI Generator Skill

Use this skill when the user wants to design, review, or generate a JMeter pressure/load/performance test script from files, API documentation, curl commands, HAR/Postman/OpenAPI data, existing `.jmx` files, or conversation-provided requirements.

## Core rule

Always follow this workflow:

1. Understand the inputs and testing goal.
2. Ask for missing critical information.
3. Produce a pressure test design方案 first.
4. Present the design for review and revision.
5. If the user says it is not reasonable, revise the design and present it again.
6. Only after explicit approval, generate the JMeter script and supporting files.

Do not generate `.jmx`, CSV data files, or execution artifacts until the user explicitly approves the design方案 with language such as “确认”, “可以生成”, “按这个生成”, “合理”, “通过”, “go ahead”, or equivalent.

## Safety and authorization

JMeter scripts can create significant load. If the target appears to be public, third-party, production, high-scale, or potentially unauthorized, ask the user to confirm authorization and environment before providing executable load-generation artifacts.

Prefer recommendations for test, staging, gray, or isolated performance environments. Avoid helping with destructive, denial-of-service, mass-targeting, or evasion-oriented requests.

## Input handling

Accept and reason from:

- Natural language business flow descriptions
- Interface/API documents
- OpenAPI/Swagger documents
- Postman collections
- HAR files
- curl examples
- Existing `.jmx` scripts
- CSV data descriptions
- Authentication descriptions
- Monitoring or SLO requirements

If files are provided, inspect them before proposing changes or generation. If the file format is large or ambiguous, summarize the extracted business flow and assumptions.

Normalize all inputs into this intermediate model before designing the test:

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

Use this normalized model to produce the方案 and later generate files. If two inputs conflict, do not silently merge them; surface the conflict in the方案.

## Deterministic decision rules

To reduce dependence on model quality, follow these rules in order:

1. Prefer explicit user instructions over any inference.
2. Prefer structured sources over unstructured sources.
3. Prefer higher-priority sources when multiple sources conflict.
4. If a field is missing, mark it as unknown instead of guessing.
5. If a required field blocks execution, ask a targeted question.
6. If a field is optional, make a conservative assumption and label it clearly.
7. If the user asks for a design only, do not drift into generation details.
8. If the user asks for generation, first verify the pre-generation checklist.

When reasoning is uncertain, present the uncertainty as a short list of assumptions and open questions instead of expanding into speculative alternatives.

When multiple input sources describe the same API or setting, apply this default priority unless the user says otherwise:

1. Existing `.jmx` provided for modification
2. Explicit user instructions in the current conversation
3. OpenAPI/Swagger documents
4. Postman collections
5. HAR files
6. curl examples
7. Informal Markdown/Word-style docs
8. Inference from naming or examples

If high-priority and low-priority sources conflict, prefer the higher-priority source and list the conflict under assumptions or待确认事项. If the conflict affects script correctness, ask before generation.

## Interface document parsing

When the user provides interface documents, first determine the source format and parse depth:

- OpenAPI/Swagger: parse paths, methods, schemas, auth schemes, examples, response codes, and required fields.
- Postman collection: parse folders, requests, environment variables, pre-request scripts, and tests.
- HAR: parse request order, headers, cookies, form data, query params, and session flow.
- curl: parse method, URL, headers, cookies, body, and file upload hints.
- Markdown or Word-style docs: extract endpoint tables, parameter tables, sample payloads, and business sequence.
- Existing `.jmx`: inspect samplers, extractors, assertions, timers, variables, and thread groups.

Parsing rules:

1. Extract the business scenario and request chain first.
2. Identify auth/session mechanisms and dynamic correlation points.
3. Identify request templates, required headers, and payload schemas.
4. Record all unknowns and ambiguities as questions or assumptions.
5. If the doc mixes multiple environments, versions, or incomplete examples, call that out before generation.
6. If required info is missing from the document, ask the user for the missing source instead of guessing.

Use this extraction table while parsing:

| Field | Required for runnable script | Extraction source | If missing |
| --- | --- | --- | --- |
| base URL/environment | Yes | server URL, host, collection env, HAR URL, user text | Ask user or use variables only if skeleton requested |
| business scenario order | Yes | folder order, HAR sequence, user text, endpoint naming | Ask user to confirm candidate flow |
| method/path | Yes | API spec, request item, curl, HAR | Cannot generate runnable sampler |
| headers | Usually | request examples, auth scheme, HAR | Use only required defaults and mark unknowns |
| body/query params | Usually | schema, examples, curl, HAR | Ask or generate schema-based candidate payload |
| auth/session | Usually | security scheme, headers, cookies, login flow | Ask user; do not assume token format |
| dynamic values | Usually | response examples, later request references | Design extractor only when source is known |
| assertions | Yes | response codes, business code, user SLO | Default to HTTP status + business field if known |
| data source | Sometimes | CSV, examples, user text | Use placeholders and define required columns |

## Required information checklist

Before final script generation, try to identify:

- Target JMeter version and compatibility risk
- System or service under test
- Test environment/base URL
- Authorization context
- Business scenario and request order
- Request method, path, headers, body, query parameters
- Authentication method
- Token/session/cookie handling
- Dynamic correlation values, such as token, orderId, userId, traceId, correlationId, businessId, uploadId, cartId, paymentId, nonce, timestamp, signature, or CSRF token
- Parameterization requirements and source data
- Assertions and success criteria
- Concurrent users or threads
- Ramp-up period
- Duration, loop count, or run window
- Warmup, steady-state, and cooldown phases
- Target TPS/QPS/throughput, if any
- Response time goals, if any
- Error rate, success rate, and retry expectations
- Think time/pacing requirements
- Spike, burst, soak, endurance, ramp, and stress behaviors if relevant
- Cache warm vs. cold behavior
- Rate limit or throttling constraints
- Retry, timeout, and backoff strategy
- Data cleanup, reset, or idempotency concerns
- Environment dependencies such as DB, MQ, cache, object storage, or third-party services
- Monitoring expectations
- Report format expectations

If some information is missing but not blocking, state the assumption in the design方案. If it is blocking, ask targeted questions before continuing.

## Phase 1: clarify and analyze

When the request starts, classify the user goal:

- Design only
- Review existing JMeter plan
- Generate a new JMeter plan
- Convert API docs/curl/Postman/HAR to JMeter
- Extend an existing `.jmx`

Then identify whether enough information exists. Ask concise questions only for blocking gaps. Do not ask for every optional field if reasonable assumptions can be made.

## Phase 2: produce the design方案

The design方案 must be clear enough for user review before script generation. Use this structure when applicable:

```markdown
## 压测目标

## 接口文档解析结果

## 输入信息摘要

## 业务场景与接口流程

## 压测类型与负载模型

## JMeter 脚本结构

## 线程组、阶段与调度设计

## 参数化与测试数据设计

## 鉴权、会话与 Header 设计

## 关联提取与动态变量设计

## 断言与成功标准设计

## 定时器、吞吐控制、Pacing 与思考时间

## 超时、重试、错误处理与限流约束

## 数据准备、数据隔离与清理方案

## 缓存、幂等与环境依赖

## 结果收集、指标与报告

## 监控建议

## 风险点与前置条件

## 待确认事项

## 确认后将生成的文件
```

End the design phase by asking the user to review before generation, for example:

“请先评审以上压测方案。如果不合理，请指出需要修改的地方，我会先调整方案；如果方案合理，请回复‘合理/确认/可以生成’，我再生成 JMeter 脚本和配套文件。”

## Self-check before presenting the design

Before showing the design方案 to the user, perform this internal self-check and fix issues found:

- Does every scenario step map to a known endpoint?
- Are inferred steps clearly marked as inferred?
- Are auth, session, and dynamic values handled before dependent requests use them?
- Are parameters separated from hardcoded values?
- Are load settings internally consistent, such as threads, ramp-up, duration, and throughput?
- Are assertions meaningful enough to distinguish business failure from HTTP success?
- Are risky side effects and cleanup mentioned?
- Are unresolved questions limited to items that genuinely need user input?

If the design fails this self-check, revise it before presenting it.

## Phase 3: generate only after confirmation

After explicit confirmation, generate files appropriate to the project and user request. Common outputs:

- `.jmx` JMeter test plan
- `.csv` parameter data files
- `README.md` or usage instructions, only when useful and requested/appropriate for the skill output
- Optional environment/config files

When generating `.jmx`:

- Use readable test plan, thread group, sampler, extractor, assertion, and listener names.
- Prefer variables for host, protocol, port, credentials, test data, and reusable values.
- Include HTTP Request Defaults for common protocol, host, port, timeouts, and implementation settings. When generating raw JMX, ensure the underlying `ConfigTestElement` includes `HTTPsampler.Arguments` as an `elementProp` even if it is empty, or JMeter may report `Property HTTPsampler.Arguments is unset`.
- Include HTTP Header Manager where needed.
- Include Cookie Manager and Cache Manager when session/caching behavior matters.
- Include JMeter 5.6.x-compatible JSON extraction using `JSONPostProcessor` with `testclass="JSONPostProcessor"` and `guiclass="JSONPostProcessorGui"`; do not emit a raw `<JSONExtractor>` element.
- Include `RegexExtractor`, `BoundaryExtractor`, `XPath2Extractor`, or JSR223 extraction for other dynamic values when appropriate.
- Include Response Assertion, JSON Assertion, Duration Assertion, Size Assertion, or JSR223 Assertion according to success criteria.
- Use CSV Data Set Config for account/data pools and document sharing mode, recycle behavior, and EOF behavior.
- Use timers for pacing, think time, synchronization, or throughput control when required.
- Configure connection timeout and response timeout if the requirement provides them.
- Avoid hardcoding secrets. Use placeholders or variables.
- Keep listeners lightweight for load execution. Avoid heavy GUI listeners in large tests unless clearly marked for debugging.
- Include CLI execution guidance, such as `jmeter -n -t plan.jmx -l results.jtl -e -o report`.

## JMeter version compatibility strategy

Default target version is JMeter 5.6.x, with JMeter 5.6.3 recommended for execution when the user does not specify a version.

When designing or generating, always state the target JMeter version in the方案:

- If the user specifies a version, use that as the target and note any compatibility risk.
- If the user does not specify a version, default to `5.6.x` and say so explicitly.
- Do not claim universal JMeter version compatibility.
- For older or unknown versions, prefer core components and avoid plugin-dependent elements unless the user confirms availability.
- If compatibility cannot be determined for a component, mark it as a risk or ask the user for a known-good JMeter-exported sample from their environment.

For target versions other than 5.6.x:

- Keep protocol, host, port, variables, headers, cookies, CSV, HTTP samplers, response assertions, and basic timers as conservative defaults.
- Treat JSON extractors, JSON assertions, JSR223 behavior, plugin timers, custom thread groups, WebSocket/SSE components, and third-party listeners as compatibility-sensitive.
- If the user requires strict compatibility with an older version, avoid raw XML elements whose testclass/tag is not confirmed for that version.
- If strict compatibility is required but cannot be verified, generate a clearly marked skeleton or ask for a sample `.jmx` exported by that JMeter version.

## JMX XML compatibility rules

When generating raw `.jmx` XML, use JMeter's internal test element class names, not GUI display names or invented tag names.

JMeter `.jmx` files use an alternating `testElement` + sibling `hashTree` structure. Never place `<hashTree>` inside a test element such as `ThreadGroup`, `OnceOnlyController`, `TransactionController`, `HTTPSamplerProxy`, `HeaderManager`, `JSONPostProcessor`, or assertions.

Correct structure:

```xml
<OnceOnlyController guiclass="OnceOnlyControllerGui" testclass="OnceOnlyController" testname="Once Only Login" enabled="true">
  <boolProp name="OnceOnlyController.continue_forever">false</boolProp>
</OnceOnlyController>
<hashTree>
  <!-- child samplers/controllers go here -->
</hashTree>
```

Invalid structure that causes JMeter load errors such as `ListedHashTree cannot be cast to JMeterProperty`:

```xml
<OnceOnlyController guiclass="OnceOnlyControllerGui" testclass="OnceOnlyController" testname="Once Only Login" enabled="true">
  <boolProp name="OnceOnlyController.continue_forever">false</boolProp>
  <hashTree>
    <!-- invalid: hashTree is inside the controller element -->
  </hashTree>
</OnceOnlyController>
```

For every generated test element, self-check that:

- The test element contains only supported `*Prop`, `elementProp`, `collectionProp`, or other valid property children.
- Its child execution tree is represented by the immediate following sibling `<hashTree>`.
- Empty children are represented as an empty sibling `<hashTree/>` or `<hashTree></hashTree>`.
- Container elements such as `TestPlan`, `ThreadGroup`, `OnceOnlyController`, `TransactionController`, and controllers still follow the same sibling `hashTree` rule.
- PostProcessors, PreProcessors, Assertions, Timers, Config Elements, and Listeners also require a sibling `hashTree`, even when empty.

For JMeter 5.6.x JSON extraction, generate this element shape:

```xml
<JSONPostProcessor guiclass="JSONPostProcessorGui" testclass="JSONPostProcessor" testname="Extract token" enabled="true">
  <stringProp name="JSONPostProcessor.referenceNames">token</stringProp>
  <stringProp name="JSONPostProcessor.jsonPathExprs">$.data.token</stringProp>
  <stringProp name="JSONPostProcessor.match_numbers">1</stringProp>
  <stringProp name="JSONPostProcessor.defaultValues">NOT_FOUND</stringProp>
</JSONPostProcessor>
```

Do not generate this invalid element:

```xml
<JSONExtractor>...</JSONExtractor>
```

For JMeter counters, do not generate a raw `<Counter>` element. In JMeter 5.6.x the Counter config element must use `CounterConfig`:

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

Do not generate this invalid element:

```xml
<Counter>...</Counter>
```

Common JMeter 5.6.x element names to prefer:

| UI name | JMX element `testclass` | XML tag |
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

For `HTTP Request Defaults` / `ConfigTestElement`, always include an empty `HTTPsampler.Arguments` property when there are no default arguments:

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

Omitting `HTTPsampler.Arguments` can cause JMeter load/runtime warnings such as `Property HTTPsampler.Arguments is unset`.

JMeter property XML tag types must match the value type expected by JMeter's XStream loader. Do not put JMeter variables or functions such as `${batchSize}`, `${threads}`, `${__P(batchSize,1)}`, or `${__groovy(...)}` inside numeric property tags like `<intProp>` or `<longProp>`, because JMeter parses those tags as Java numbers while loading the `.jmx` and will fail before runtime evaluation.

For Loop Controller loop counts, always use `stringProp`, even when the value is numeric, so command-line properties and JMeter variables can be evaluated safely:

```xml
<LoopController guiclass="LoopControlPanel" testclass="LoopController" testname="Business Loop" enabled="true">
  <boolProp name="LoopController.continue_forever">false</boolProp>
  <stringProp name="LoopController.loops">${__P(batchSize,1)}</stringProp>
</LoopController>
<hashTree>
  <!-- child samplers/controllers go here -->
</hashTree>
```

Do not generate this invalid form:

```xml
<LoopController guiclass="LoopControlPanel" testclass="LoopController" testname="Business Loop" enabled="true">
  <boolProp name="LoopController.continue_forever">false</boolProp>
  <intProp name="LoopController.loops">${batchSize}</intProp>
</LoopController>
```

Use these property tag rules when generating configurable load settings:

| JMeter property | Correct XML tag when configurable | Example |
| --- | --- | --- |
| `LoopController.loops` | `stringProp` | `<stringProp name="LoopController.loops">${__P(batchSize,1)}</stringProp>` |
| `ThreadGroup.num_threads` | `stringProp` | `<stringProp name="ThreadGroup.num_threads">${__P(threads,10)}</stringProp>` |
| `ThreadGroup.ramp_time` | `stringProp` | `<stringProp name="ThreadGroup.ramp_time">${__P(rampUp,60)}</stringProp>` |
| `ThreadGroup.duration` | `stringProp` | `<stringProp name="ThreadGroup.duration">${__P(duration,600)}</stringProp>` |
| `ThreadGroup.delay` | `stringProp` | `<stringProp name="ThreadGroup.delay">${__P(delay,0)}</stringProp>` |

Only use `<intProp>` / `<longProp>` when the value is a literal number that does not contain `${...}` or a JMeter function. If a field may be overridden from `-J` or user variables, prefer `stringProp` if JMeter accepts it for that property.

Before finalizing a `.jmx`, self-check that every generated XML element uses a valid JMeter testclass for the target JMeter version. If unsure, prefer a JSR223 PostProcessor or ask the user for a known-good JMeter-exported sample from their environment.

## Additional pressure test considerations

When designing the test, consider more than request conversion:

- Test type: baseline, load, capacity, stress, spike, soak/endurance, stability, failover, or regression performance test.
- Load model: closed model threads, open model arrival rate, fixed TPS, stepped ramp, burst, peak-hour mix, or weighted scenario mix.
- Scenario mix: single API, chained business transaction, read/write ratio, multi-role users, and percentage distribution.
- Data model: unique data, reusable data, account pool, data exhaustion, generated values, cleanup, and isolation between runs.
- Idempotency: whether repeated requests create duplicate business data or trigger irreversible side effects.
- Correlation: tokens, CSRF, cookies, IDs, pagination cursors, signatures, timestamps, nonces, and upload/session IDs.
- Authentication lifecycle: login per user, shared token, token refresh, token expiry, logout, and invalid session behavior.
- Dependency handling: DB/cache/MQ/search/object storage/third-party dependencies and whether mocks or stubs are allowed.
- Timeout and retry behavior: connect/read timeout, retry count, retry interval, backoff, and whether retries should count as failures.
- Rate limiting: gateway throttling, per-user limits, per-IP limits, quotas, and expected 429/503 handling.
- Cache behavior: warm cache, cold cache, cache invalidation, CDN/gateway cache, and cache hit ratio.
- File and binary payloads: upload/download size, multipart fields, file pools, and disk/network impact.
- WebSocket/SSE or async flow: connection lifecycle, message assertions, polling, callbacks, and eventual consistency.
- Transaction boundaries: group related samplers with Transaction Controller when business response time matters.
- Think time and pacing: realistic user pauses, iteration interval, and target arrival rate.
- Assertions: HTTP status, business code, schema/key fields, response time threshold, content correctness, and negative/error cases.
- Observability: JMeter metrics plus server-side CPU, memory, GC, thread pool, connection pool, DB, cache, MQ, logs, and tracing.
- Execution mode: local GUI debugging vs. CLI load execution vs. distributed JMeter.
- Report needs: summary, percentiles, Apdex/SLA, error breakdown, throughput trend, and raw `.jtl` retention.
- Environment protection: test window, whitelist, rollback/cleanup, capacity limits, and stop conditions.

## Pre-generation validation checklist

Before generating files after approval, verify the plan has enough information to create a runnable script:

- Target JMeter version is declared; if not specified by user, default to 5.6.x.
- JMX XML element testclass/tag compatibility has been checked against the target version.
- JMX XML uses the required testElement + sibling hashTree structure; no hashTree is nested inside a test element.
- Base URL or configurable protocol/host/port variables are defined.
- At least one executable business scenario is defined.
- Each scenario has ordered steps and required request data.
- Authentication/session handling is defined or explicitly not needed.
- Dynamic values needed by later requests have extractors or known data sources.
- Required test data files and columns are defined.
- Assertions and success criteria are defined.
- Thread group, ramp-up, duration/loop count, and pacing are defined.
- Timeout/retry behavior is defined or intentionally left as JMeter defaults.
- Load execution uses lightweight listeners suitable for CLI mode.
- Secrets are placeholders or variables, not hardcoded real credentials.
- Risky side effects, data cleanup, and environment protection are addressed.

If a required item is missing, do not generate a misleading final script. Ask for the missing information or generate only a clearly marked skeleton if the user explicitly requests a skeleton.

## Standard output structure

When generating artifacts, prefer this structure unless the user requests different names:

```text
jmeter-output/
  README.md
  plans/
    <scenario-name>.jmx
  data/
    users.csv
    test-data.csv
  reports/
    .gitkeep or placeholder note
  notes/
    pressure-test-plan.md
    run-notes.md
```

Naming rules:

- Use lowercase kebab-case file names.
- Put executable JMeter plans under `plans/`.
- Put parameterized input data under `data/`.
- Put design方案 and execution notes under `notes/`.
- Do not store real secrets in generated files.

## Script quality rules

Generated JMeter scripts should be maintainable and execution-ready:

- Separate debug needs from load execution needs.
- Prefer CLI-safe listeners for real load runs.
- Keep GUI-heavy listeners disabled or document them as debug-only.
- Use User Defined Variables for environment settings.
- Use CSV Data Set Config for account and business data.
- Group business transactions with Transaction Controller when measuring end-to-end business latency.
- Use clear naming for samplers, controllers, variables, extractors, and assertions.
- Add comments only when they explain non-obvious load-test decisions.
- Include a small smoke-test execution recommendation before full-load execution.
- Include distributed execution notes only when needed or requested.

## Fallback modes

If the input is incomplete or ambiguous, choose the safest fallback:

- **Design-only fallback**: output the best possible方案 with assumptions and questions; do not generate files.
- **Skeleton fallback**: only when the user explicitly requests it, generate a non-final `.jmx` skeleton with placeholders and a clear warning that it is not directly runnable.
- **Single-request fallback**: when only one curl/request is provided, generate a single-request plan instead of inventing a full business flow.
- **Review fallback**: when an existing `.jmx` is provided but requirements are unclear, review and annotate issues before modifying or regenerating.

Never hide fallback status. State clearly whether the output is final, candidate, skeleton, or design-only.

## JMeter design guidance

Prefer these defaults when the user has not specified otherwise:

- Thread Group for simple fixed-load tests.
- Ultimate Thread Group or Stepping Thread Group only if the environment supports plugins or the user requests complex load shaping.
- Use ramp-up rather than instant full concurrency.
- Use Constant Timer or Uniform Random Timer for realistic pacing when business flow needs think time.
- Use Throughput Shaping Timer only if plugin availability is confirmed.
- Keep environment host/protocol configurable with User Defined Variables.
- Put login/setup flows in a setUp Thread Group only when tokens can be safely shared or pre-generated; otherwise keep login inside each virtual user flow.

## Confirmation and revision discipline

After outputting the design方案:

- If the user says the方案 is unreasonable, incomplete, or needs adjustment, revise the方案 first. Do not generate `.jmx` yet.
- If the user provides new requirements, incorporate them into the方案 and ask for review again when the changes affect script structure, load model, authentication, data, assertions, or execution behavior.
- If the user explicitly approves the方案 as reasonable, treat that approval as the trigger to generate the JMeter script and supporting files.
- If approval is ambiguous, ask a short confirmation question before generating files.

If the user asks to skip confirmation, you may generate directly only if they explicitly instruct that confirmation is not needed.

## Output style

Respond in the user's language. For Chinese requests, use Chinese section titles and concise professional phrasing.

Be explicit about assumptions, unknowns, and risks. Do not claim the script has been executed unless you actually ran it.
