# JMeter 脚本使用说明模板

## 文件说明

- `{{jmx_file}}`：JMeter 压测脚本
- `{{csv_file}}`：参数化数据文件
- `results.jtl`：压测结果文件
- `report/`：HTML 报告目录

## 前置条件

- 已安装 Apache JMeter
- 已确认测试目标环境可压测
- 已准备账号池或业务测试数据
- 已确认网络、白名单和鉴权配置

## 变量配置

常见变量：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| protocol | http/https | 请求协议 |
| host | | 目标主机 |
| port | | 目标端口 |
| basePath | | 基础路径 |
| threads | | 并发线程数 |
| rampUp | | 启动时间 |
| duration | | 持续时间 |

## 命令行执行

```bash
jmeter -n -t {{jmx_file}} -l results.jtl -e -o report
```

如需覆盖变量：

```bash
jmeter -n -t {{jmx_file}} -Jhost=example.test -Jthreads=100 -Jduration=1800 -l results.jtl -e -o report
```

## 查看报告

执行完成后打开：

```text
report/index.html
```

## 注意事项

- 正式压测前先用 1-5 个线程进行冒烟验证。
- 大并发执行时避免启用重量级 GUI Listener。
- 不要在未授权环境或生产环境直接执行高并发压测。
- 若接口会产生真实业务数据，请提前确认清理方案。
