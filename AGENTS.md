# Agent 工作指引（relay-bench）

在分析本仓库的评测结果或修改评测脚本时，请遵守以下约定：

1. **先读边界情况文档**：在解读 `verdict.md` / `summary.md` 中的 `⚠️` 或 `❌` 告警前，务必先阅读 [EDGE_CASES.md](./EDGE_CASES.md)。
2. **不要仅凭单表结论武断定性**：
   - 若出现「计费倍率波动」，先用 `results/<时间戳>/*.json` 的各档 token 与实际扣费做线性回归反推真实单价；若疑似 `cache_write` 按 1h 价计费但字段报 `5m`，**必须通过间隔 > 5 分钟的 TTL 实测**确认是真 1h 缓存还是假 1h。
   - 若 `cachebill` 出现数千倍以上的 `cache_read` 失真比值，先检查 `probe` / `auth` 是否存在套壳渠道的巨量固定系统提示词底噪。
   - 若 `iq` 扣分，先核对明细中的 `答=` 原文，区分算错与等价格式差异（如 LaTeX 分数）。
3. **持续沉淀新案例**：在后续评测中遇到新的中转站异常模式、字段偏差或脚本误判时，补充记录到 [EDGE_CASES.md](./EDGE_CASES.md)。
4. **安全底线**：
   - 严禁重新引入在本机执行中转站/模型返回代码（如 `subprocess` 执行生成代码）的逻辑。
   - 保持 `SafeRedirectHandler`（禁止跨域/降级重定向）、HTTPS 强制校验、响应体积/超时上限与密钥脱敏机制完整。
   - 严禁将 `config.json` 或 `results/` 提交到 Git。
