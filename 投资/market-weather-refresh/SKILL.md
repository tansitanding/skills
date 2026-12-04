---
name: market-weather-refresh
description: 采集并更新 market-weather 股市气象站的公开研究快照，校验来源与时间、保留有效旧数据，并将结果发布到 state 分支供网页读取。用于该产品的定时刷新、手动刷新和刷新失败排查。
---

# 气象站采集与发布

在 market-weather 仓库执行。先读仓库 README 和 scripts/refresh_local.py，核对 origin 为 tansitanding/market-weather。方法来源及适用范围见 [能力整合](references/methods.md)。

## 运行

需要 Python 3.9+、Node.js 24+、Git 和已授权的 GitHub CLI。当前实现使用 macOS/Linux 文件锁；Windows 不直接运行此脚本。

交易日定时执行 `python3 scripts/refresh_local.py --trigger schedule --publish`。手动验证省略 `--publish`，手动发布使用 `--publish`。命令可能运行数分钟，应等待同一次进程结束；不要因暂时没有输出而重复采集。

脚本先读取远端 state 的最新快照和系统纸面记录，采集后导出有边界的公开简报，通过来源成功检查及前端类型检查，再普通推送 state 分支。行情响应、采集证据和缓存留在 .local；只发布 latest.json、tracking.json、health.json。网页直接读取 state 的 JSON，无需每次部署网页。

定时使用已核验的交易日历，休市跳过。年份未知时停止并报告需补日历，不假定所有工作日都是交易日。返回“已有采集运行”时跳过，不解除其他进程的锁。

## 失败和核验

- 来源失败与无结果分别处理；禁止使用搜索摘要、模型猜测或演示数据补行情字段。部分成功可发布，但保留模块状态、数据截至日和 carried_forward 标记。
- 仅派生模块计算成功不算采集成功；行业、A股、全球、新闻四类来源至少一类本次取得有效资料。全部失败时保留远端旧版本并报告。
- 日期、币种、百分比与基点按原数据语义保留。盘前午间的最近完整收盘不伪装成实时行情。
- 发布使用普通 push；如果并发更新导致拒绝，停止并检查远端，不强推、不覆盖别人的新数据。仅本次尚未发布且不足一小时的有效导出，可用 `--publish --publish-only` 核验后补发。
- 成功后核对远端 state 提交及公开 JSON 的 snapshot_id。CDN 有缓存延迟，有限次数重读即可；未观察到公开同步时明确报告，不能反复重发。

刷新任务只运行已提交的采集发布流程，不自动修改代码、选股规则、安装依赖、调整仓位、发布私人观察记录或执行交易。异常需要代码变更时留给单独维护任务。用户已授权的定时刷新可按既定范围发布，无须每次重新询问。
