# configs/ 目录说明

这些是从真机（AMD 5700X + 64 GB（2×32 GB）DDR4-2999 + RX 7900 XTX 24 GB，
Ubuntu Server 裸机 + ROCm）**逐字抓下来再脱敏**的在跑配置，不是手写示例。
抓取时间 2026-12-30 15:30，全程只读。

| 文件 | 真机路径 | 作用 |
| --- | --- | --- |
| `engine-qwen4-orig.json` | `/srv/llm/strata-rdna3/qwen4.json` | Strata 引擎配置模板（UD-IQ4_XS 线）。引擎启动命令、端口/host、模型路径全部以它为准；改配置 = 改这份 + 重启引擎 |
| `proxy-config-in-use.json` | `/srv/llm/fairshare-ai/config.json` | 排队代理在用副本（权限 0600）。代理代码已迁到 `/srv/llm/aifs`，配置仍在旧目录。取证窗口（约 15:30）该文件的 clientKeys 正在被编辑——原引擎 key 那一条从 `qodercli` 改名为 `legacy`；本文件按最新结构记录（三把 key 全部脱敏） |
| `proxy-config.example.json` | `/srv/llm/aifs/config.example.json` | 仓库自带示例（本无明文 key，原样收录） |
| `systemd-fairshare-ai.live.service` | `/etc/systemd/system/fairshare-ai.service` | 生产 systemd 单元，与真机字节一致 |
| `systemd-fairshare-ai.repo-template.service` | `/srv/llm/aifs/deploy/fairshare-ai.service` | 仓库模板，比 live 版旧，注释里写明了 `Restart=always` 的理由（见坑 A3） |
| `client-providers-skeleton.json` | `/srv/llm/.qoder-cn/settings.json` 的 providers 段 | 骨架（key 名 + 非敏感值），演示客户端怎么指向 8080 |
| `port-topology-cheatsheet.txt` | `ss -ltnp` + `systemctl` 现场摘录 | 谁在哪个端口、什么进程 |

## 脱敏规则

- 密钥/令牌一律替换为 `<REDACTED_用途>`：引擎 api_key、代理 `upstream.apiKey`、
  `clientKeys.*`、`adminToken`。
- 内网 IP 泛化为 `<LAN_IP>`；ss 输出里的 PID 泛化为 `<PID>`
  （PID 是易变值，写死反而误导）。
- 保留未脱敏的：用户名 `llm`、绝对路径、模型 pack 名与社区量化包名。
  这几项技术上不算秘密但会暴露这台机器——公开前请自行过一遍。
