# Yamabiko 自编译性能版

[下载性能版](https://github.com/cytusc/yamabiko/releases/latest) · [上游官方版](https://github.com/AFK-in-RL/yamabiko/releases/latest) · [上游英文文档](https://github.com/AFK-in-RL/yamabiko/blob/main/README.md) · [日本語](README.ja.md)

本仓库是 [AFK-in-RL/Yamabiko](https://github.com/AFK-in-RL/yamabiko) 的非官方 Fork，由 [cytusc](https://github.com/cytusc) 维护自编译版本。Yamabiko 是基于 [Tsubasa](https://github.com/AFK-in-RL/tsubasa) 的客户端，支持 TUN 网卡、代理模式，以及按域名、地址和应用分流。

已有 `tsubasa://` 节点或订阅即可配置客户端。要自建节点，请先部署 [Tsubasa 服务端](https://github.com/cytusc/tsubasa)。

## 选择版本

| 使用场景 | 推荐下载 |
| --- | --- |
| Windows x64，需要托盘和 Web 面板 | [TSUI Windows ZIP](https://github.com/cytusc/tsui/releases/latest)，默认内置官方稳定内核，可在设置中切换到自编译版 |
| 需要原作者的发行包、桌面界面或其他平台支持 | [上游 Yamabiko Releases](https://github.com/AFK-in-RL/yamabiko/releases) |
| 只需要客户端内核，或与自编译服务端做对照测试 | [本仓库 Releases](https://github.com/cytusc/yamabiko/releases)，提供 Windows AMD64 ZIP 和 Linux AMD64 / ARM64 归档 |

本仓库的 Windows 包仅提供内核及配套文件。使用 TSUI 时，请避免同时启用独立 Yamabiko 系统服务，以免两个实例争用网卡或路由。

## Linux 独立客户端

在 root 终端执行。主机需有 Bash、wget、curl、tar、sha256sum、flock、iproute2、systemd 和 `/dev/net/tun`。脚本由 [TSUI](https://github.com/cytusc/tsui) 维护，可先[查看源码](https://github.com/cytusc/tsui/blob/main/install.sh)。

```bash
bash <(wget -qO- https://raw.githubusercontent.com/cytusc/tsui/main/install.sh) yamabiko
```

按提示粘贴节点或订阅，输入不回显。脚本校验正式包，将配置写入 `/etc/tsubasa/yamabiko.toml`，启动 `yamabiko.service` 并设为开机启动。**TUN 模式会改变路由**，远程操作前请确保有备用管理连接。

- 在安装命令末尾加 `--check` 可先查看目标版本与摘要。默认使用自编译版，`--kernel official` 选择上游官方版。
- 已部署同名服务时，加 `--manage` 仅安装 `yamabikoctl`。若原服务使用官方版，请同时加 `--kernel official` 保持更新渠道。
- 要部署带面板的 ARM64 旁路由，请按 [TSUI 网关指南](https://github.com/cytusc/tsui/blob/main/deploy/README.md) 操作。

### 常用命令

| 目的 | 命令 |
| --- | --- |
| 查看运行状态、版本和日志 | `yamabikoctl status`、`yamabikoctl version`、`yamabikoctl logs` |
| 启动、停止或重启 | `yamabikoctl start`、`yamabikoctl stop`、`yamabikoctl restart` |
| 检查与升级 | `yamabikoctl check`、`yamabikoctl update` |
| 固定目标版本 | `yamabikoctl upgrade v313.05-perf.3` |
| 从本机备份恢复 | `yamabikoctl rollback` |

升级和回退需要服务正在运行。切换程序时会重启服务，保留配置。升级后请检查实际连接与分流结果。配置项见[示例文件](yamabiko.example.toml)，域名和地址匹配顺序见[路由说明](docs/routing.md)。

## 与上游的关系

客户端、协议适配和路由功能源自 AFK-in-RL。此 Fork 对小型 Linux ARM64 设备的自动接收窗口做了调整，并使用配套的 [Tsubasa 性能版传输库](https://github.com/cytusc/tsubasa/tree/dev)。显式设置的连接窗口优先。效果取决于设备负载、丢包和排队情况，建议与官方版在同一线路对照测试。

`vX.Y-perf.N` 表示基于上游 `vX.Y` 的第 `N` 个自编译版本。以 `v313.05-perf.3` 为例，可对照[上游基线](https://github.com/AFK-in-RL/yamabiko/tree/ae31ce7755e535a6d773ce695a1a6fff30d68308)和[本仓库发布源码](https://github.com/cytusc/yamabiko/tree/v313.05-perf.3)。

- 性能版开发在 [dev](https://github.com/cytusc/yamabiko/tree/dev)。复现发行包时，按对应标签检出两个仓库，并用该标签下的 `transport.lock` 核对 Tsubasa 提交。构建使用 `go.work.perf9`，详见[构建工作流](https://github.com/cytusc/yamabiko/blob/dev/.github/workflows/custom-build.yml)。
- Release 中的 `SHA256SUMS-<版本>` 用于核对归档，`commits.txt` 记录客户端与传输库提交。[版本对应表](https://github.com/cytusc/tsui/blob/main/docs/kernel-channels.md)列出了已验证的组合。

## 反馈与许可

自编译相关问题请在[本仓库](https://github.com/cytusc/yamabiko)反馈，并提供系统、架构、双端版本和脱敏复现步骤。涉及安全问题请按 [安全说明](https://github.com/cytusc/yamabiko/blob/dev/SECURITY.md) 私下报告。提交改动前请阅读 [贡献条款](https://github.com/cytusc/yamabiko/blob/dev/CONTRIBUTING.md) 和 [威胁模型](THREAT-MODEL.md)。

感谢 AFK-in-RL 和上游贡献者。本项目沿用 [PolyForm Noncommercial License 1.0.0](LICENSE)（`PolyForm-Noncommercial-1.0.0`）。源码可见，使用、修改与再分发须符合许可规定的用途限制。商业使用需向上游权利人另行取得授权。

再分发时须随附许可条款或[许可网址](https://polyformproject.org/licenses/noncommercial/1.0.0)，并保留 [NOTICE](NOTICE) 中的原始声明。依赖遵循各自许可，发行包内的 `THIRD-PARTY-LICENSES.txt` 收录相关文本。

```text
Required Notice: Copyright 2026 AFK-in-RL (https://github.com/AFK-in-RL)
```
