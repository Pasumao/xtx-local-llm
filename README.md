# 一块 7900 XTX 上的 1M 上下文 — Strata 部署实测站

一台 AMD RX 7900 XTX（gfx1100，24 GB）+ Strata-rdna3 社区 fork 跑 Qwen4-35B-A3B
（UD-IQ4_XS）的生产记录。内容只有三块：**配置、实测数据、走过的坑**，
外加一份「照做能跑」的部署清单和五条验收指纹。

> **2026-12-31 更新**：生产引擎升级到 main（`4d3b7d1a`）+ 移植上游 #2255 修复（会话缓存并发饿死，多会话 agent 并发复用率 25%→97%）；新增账本 `data/conversation-cache-fix.json`；会话缓存槽位拉满 256（= aifs 并发上限）。详见 [detail.html 第二节](detail.html#concurrent)。

- 站点入口：`index.html`（**摘要页**，刻意做小，方便 AI 读取不吃满上下文）+
  `detail.html`（全录十节 + 锚点导航，完整实测账本、坑、配置附录都在这里）
- 线上地址：`https://pasumao.github.io/xtx-local-llm/`
- 本仓库可直接作为 GitHub Pages 的仓库根发布（Pages 选 *Deploy from a branch* →
  `main` / `root` 即可，无需构建步骤）。

## 目录结构

```
index.html          摘要页（跑成了什么 / 部署要点 / 验收指纹 / 红线，各几条）
detail.html         全录十节（自包含：图表是预生成的内联 SVG，无 CDN、无 JS 依赖）
assets/style.css    样式
configs/            真机逐字抓取后脱敏的在跑配置（7 个文件 + 说明 + index.html）
data/               机器可读实测账本（5 个 JSON + index.html）
README.md           本文件
```

没有 `package.json`，没有构建脚本，没有外部依赖。页面里的图是构建期写死在
`detail.html` 里的 SVG，断网也能渲染。

## 本地预览

```bash
cd <仓库目录>
python -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/
```

Windows 上请用 `python`（`python3` 可能是商店占位 stub），中文输出建议加
`PYTHONUTF8=1`。直接双击 `index.html` 或 `detail.html` 也能看，只有
`configs/`、`data/` 的下载链接在 `file://` 下表现略差。

## 谁能照着复现

前提（正文第一节有完整表）：

1. 一块 **AMD RX 7900 XTX / gfx1100**（24 GB 显存），或同代 rdna3 卡并接受容量账重算；
2. Linux + ROCm（本站用的是 venv 内 pip SDK 路线，见 `configs/engine-qwen4-orig.json`
   的 `lib_dirs`）；
3. 64 GB 内存、`memlock` 不限（正文步骤 0 给了命令）；
4. 模型包 Qwen4-35B-A3B 的 UD-IQ4_XS 量化 pack + trunk40 成品表；
5. 自编译 Strata-rdna3，编译开关 `-DSTRATA_GEOMETRY=q4_lite`。

**没有这些权重与那个 fork，就复现不出这些数字**，但端口拓扑、systemd 托管形状、
验收指纹读法、以及「走过的坑」里的判断方法可以照搬。

## 数字口径（重要）

- 跨引擎版本（生产二进制戳 `f37edc6a` ≠ `v2.1.0`）**只并列、不相除**；
- prefill 与 decode 永远分列，不给合并 tok/s；
- 每个数字都带输出口径（completion 256 / 512 / 1024）与上下文档位（32K / 64K / 256K / 1M）；
- 推算值显式写「推算 / 未实测」，被推翻的结论集中放在第七节 E 组与第六节 6.6。

## 脱敏说明

主机名、Linux 用户名、家目录、内网 IP、PID 均已泛化（`/srv/llm/…`、`<用户>`、
`<LAN_IP>`、`<PID>`）；密钥位一律占位符（`<API_KEY>` / `<ADMIN_TOKEN>`），示例 key 只用 `sk-xxxxxxxx`。**端口号、进程名、文件名、
参数名、引擎日志原文保持真实**——复现需要它们逐字对上。

## 许可建议

建议以 **MIT** 发布（正文与配置样例可自由复用）。本站刻意**不附带 `LICENSE` 文件**，
由发布者按自己的许可偏好在仓库根补一份标准 MIT 文本（把 `<年份>` / `<版权人>` 填掉）；
模型权重、社区 fork 源码、第三方量化 pack 各自的许可证不受本建议覆盖，
沿用它们上游的条款。
