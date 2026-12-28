# Yamabiko 性能版客户端开发规范

先读 [项目说明](README.md)。维护 Windows 与 Linux 客户端，兼顾 TSUI 受管模式和独立运行。传输库实现位于相邻的 Tsubasa 仓库。

## 开发与验收

- 从 `internal/yamabiko/main.go` 追踪配置、启动和模式选择，SOCKS 入口见 `internal/yamabiko/socksmode.go`。核对节点、订阅、控制接口、DNS 与分流兼容性。控制接口可用时仍要确认安全会话和实际数据传输。
- 使用独立配置、临时进程和空闲回环端口，禁止抢占正式控制端口或修改生产 TUN、路由、自启动和系统服务。握手、代理监听、HTTPS 状态和载荷完整性分别验证，失败时保留脱敏诊断。
- 配套开发时显式使用 [go.work.perf9](go.work.perf9)，避免父目录的 go.work 干扰。在仓库根目录运行以下 Bash 命令。Windows Git Bash 用 `cygpath` 将路径传给原生 Go。

```bash
export GOFLAGS='-mod=readonly -pgo=off'
export GOWORK="$PWD/go.work.perf9"
if command -v cygpath >/dev/null; then export GOWORK="$(cygpath -aw -l "$GOWORK")"; fi
go test -count=1 ./internal/socks ./internal/names ./internal/yamabiko
go vet ./internal/socks ./internal/names ./internal/yamabiko
```

- 本地工作区引用相邻源码，不能保证与 [transport.lock](transport.lock) 完全一致。正式复现时在临时目录并排检出客户端和锁定的 Tsubasa 提交，核对 go.mod 与工作区替换版本。不要为了消除 SHA 差异而直接重写锁文件。
- 验证 Windows AMD64、Linux AMD64 和 ARM64 正式归档，核对版本、摘要、`commits.txt` 与传输库绑定。归档保留测试矩阵、复现步骤和脱敏结果，清理旧 `dist/` 前确认正式包可恢复。

## 分支与发布

- 这是个人性能版 Fork。先读 [贡献说明](CONTRIBUTING.md)，保留 [许可证](LICENSE)、[署名](NOTICE) 和第三方声明。核实 `origin` 指向 AFK-in-RL 上游、`personal` 指向对应的 cytusc 仓库。上游只读，推送前用 `git remote get-url --push --all personal` 核对目标。
- 从 `personal/dev` 构建候选，`personal/main` 为稳定首页。核对 `upstream.version` 对应的上游标签实际提交，标签移动时先保留旧引用并复核差异。双端使用同一个新性能版标签，候选版本见 [构建工作流](.github/workflows/custom-build.yml)。
- 先确定 Tsubasa 发布提交，再把完整 SHA 写入 Yamabiko 的 `transport.lock`。在 TSUI 仓库运行 `python -B -m scripts.release --perf "$perf"` 预检，`perf` 为待发标签。获准发布后才追加 `--publish`。按 Tsubasa、Yamabiko 的顺序发布，全部验包后快进两仓 `main`。分支分叉时保留双方提交，在 `dev` 合并并重验。回退使用已核验的历史标签附件，禁止重打标签或强推。

## 每次开始与交付

- 在仓库根目录执行 `git status -sb`、`git branch -vv` 和 `git worktree list`。先读相关实现、测试和已有改动。保留他人的修改，日志中隐藏真实地址、节点、订阅、口令和密钥。
- 日常开发、测试及性能优化使用 `dev`。若当前是 `main`，先定位已有开发工作树。只有工作区干净且没有其他工作树占用时才切换分支。修改保持单一目标，行为变化补回归测试。
- 交付前执行 `git diff --check` 和 `git status --short`，另查新增文件与暂存差异。说明影响、验证结果、未测项及回退方式。按授权提交、推送、发布或部署。提交使用中文摘要，显式选择本次文件。

## 归档与清理

- 临时构建和试验放在仓库外的独立临时目录。需要复用的成果集中保存到受限归档根目录下的 `<项目>/<日期>-<主题>/`，本机沿用 `E:\TSUI-backups`。归档附 README，记录基线提交、补丁顺序、环境、复现命令、结果、局限和恢复步骤。
- 保留源码、独有改动、脱敏数据和报告。生成 `SHA256SUMS` 后从归档目录运行 `sha256sum -c SHA256SUMS`，确认可恢复后再清理源副本。敏感配置和签名材料单独受限保存，禁止进入仓库、普通实验包和发布附件。
- 仅清理本次生成或明确授权的可再生产物。先核对真实路径、跟踪状态和占用情况，避免递归清理父目录。保留工作树、stash、上游引用、历史标签和必要回退副本。禁止用 `git clean -fdx` 或强制重置代替逐项检查。
