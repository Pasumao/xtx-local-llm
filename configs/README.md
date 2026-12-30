# configs/ 目录说明

这些是从真机（AMD 5700X + 2×32 GB DDR4@3600 + RX 7900 XTX 24 GB，Ubuntu Server 裸机 + ROCm）**逐字抓下来再脱敏**的在跑配置，不是手写的示例。抓取时间 2026-12-30 15:30，全程只读。

| 文件 | 真机路径 | 说明 |
|---|---|---|
| `engine-qwen4-orig.json` | `/srv/llm/strata-rdna3/qwen4.json` | Strata 引擎模板 · 原版（审查版）线。**模板**，面板 apply 时叠加 profiles.full 生成 `panel-cfg/orig-full.json` |
| `engine-qwen4-ad-uncensored.json` | `/srv/llm/strata-rdna3/qwen4-ad.json` | 引擎模板 · 去审查线。容量参数与原版线不同档（见下表） |
| `proxy-config-in-use.json` | `/srv/llm/fairshare-ai/config.json` | aifs 代理**当前在用**的那份（权限 0600）。注意：代理代码已迁到 `/srv/llm/aifs`，配置仍留在旧目录。**取证期间（约 15:30）这份的 `clientKeys` 正在被改**——原引擎 key 的条目从 `qodercli` 改名成 `legacy`，`qodercli`/`default` 各换了新值；本文件按最新结构收录（三个键全脱敏）。 |
| `proxy-config.example.json` | `/srv/llm/aifs/config.example.json` | 仓库自带示例（本来就没有密钥，原样收录） |
| `systemd-fairshare-ai.live.service` | `/etc/systemd/system/fairshare-ai.service` | 生产单元，与真机**逐字节相同** |
| `systemd-fairshare-ai.repo-template.service` | `/srv/llm/aifs/deploy/fairshare-ai.service` | 仓库模板，比线上那份落后（WorkingDirectory/ExecStart 仍指旧 JS 目录），但注释里写了 `Restart=always` 的理由 |
| `server-panel-config.redacted.json` | `/srv/llm/server-panel/config.json` | 面板配置。`strataCtl.variants/profiles/presets` 保留真实数值，只替换密钥 |
| `client-providers-skeleton.json` | `/srv/llm/.qoder-cn/settings.json` 的 providers 段 | 骨架（键名 + 非敏感值），展示客户端是怎么接上 8080 的 |
| `port-topology-cheatsheet.txt` | `ss -ltnp` + `systemctl` 实况摘录 | 谁在哪个端口/进程 |

## 两条模板线的真实差异（容易误以为「只是换个模型」）

| 参数 | 原版线 | 去审查线 |
|---|---|---|
| `--expert-cache` | 10240（全专家） | auto |
| `--max-context` | 1048576 | 131072 |
| `--kv-resident` | 49152 | 4096 |
| `--vram-reserve-mib` | 640 | 16384（留给 ComfyUI） |
| `--conversation-cache-mib` / `-slots` | 24576 / 12 | 8192 / 4 |
| `--pcie-frac 0` | 有 | 无 |
| `--ple-io mmap` | 有 | 无（空闲 RAM 够 → 自动转 ram，14.3 GiB 锁死） |
| `--conversation-cache-min-free-mib` | 3072 | 无 |
| `env GPU_MAX_HW_QUEUES` | 16 | 6 |
| `env STRATA_PA_PAIR` | 0 | 未设 |
| `vision.gpu` | true | false |
| `host` / `port` | 127.0.0.1 / 8081 | 127.0.0.1 / 8081（两条线都已收口到回环） |

## 脱敏规则

所有密钥/令牌一律替换为 `<REDACTED_用途>`：引擎 `api_key`、代理 `upstream.apiKey`、`clientKeys.default` / `clientKeys.qodercli`、`adminToken`、面板 `auth.password`、`napcat.token`。另外把内网 IP 泛化成 `<LAN_IP>`、`ss` 输出里的 PID 泛化成 `<PID>`（PID 是易变值，写死反而误导）。

保留未脱敏的：用户名 `llm`、主机名位置（已写成 `<HOST>`，正文未出现真实值）、绝对路径、模型包名、社区量化包与去审查模型名。**这几项属于「技术上不是密钥、但会暴露这台机器」的信息，公开发布前请自己过一遍**，详见 `../deploy.md` 末尾「发布前须知」。
