# 修复记录

## v0.1.62（修复版）：WorkBuddy 5.13.x「切换成功但账号没变」

在 WorkBuddy 5.13.x（安装目录新增 `versions\<版本>\` 增量布局、认证文件迁出
CodeBuddy 扩展目录）上，账号切换会出现「界面提示成功、备份也生成了，但登录账号不变，
重启后还会被客户端写回旧账号」。逐层排查后发现是三个缺陷叠加，本版本在源码层面全部修复，
不再需要外部目录 junction、守护启动器或手改 `workbuddy_exe.json` 之类的临时绕过。

### 修复 1：登录态文件路径（`crates/wb-switch-core/src/modules/variant.rs`）

- **现象**：切换返回成功、生成备份，但客户端账号不变。客户端自己的日志里可见
  `[auth] atomic_write FAILED`（运行中的客户端与外部写入抢同一个文件并互相写回）。
- **根因**：切换器把登录态写到旧路径
  `%LOCALAPPDATA%\CodeBuddyExtension\Data\Public\auth\workbuddy-desktop.info`
  （macOS / Linux 为对应的 CodeBuddy 扩展目录），而 WorkBuddy 5.13.x 已把认证文件
  迁到客户端数据根：`~/.workbuddy/auth/workbuddy-desktop.info`（旧目录只留下
  `workbuddy-desktop.info.migrated` 迁移标记）。切换器写的是客户端不再读取的旧位置。
- **修复**：`WbVariant::auth_file_path_at` 改为数据根布局（国内版 `.workbuddy/auth`，
  国际版 `.workbuddy-ai/auth`，与 `data_root()` 同构、三平台一致）。
  `WbVariant::auth_file_path` 变为生效路径：新布局文件存在（或两者都不存在）→ 新布局；
  只有旧布局存在 → 旧布局，旧客户端依旧兼容。读取、备份、写入、账号识别、
  会话归属判定全部走同一入口，一次修复覆盖全链路。

### 修复 2：进程检测 / 关闭 / 重启（`variant.rs`、`process.rs`）

- **现象**：切换器一直显示「未运行」，既不会结束客户端，也不会在写入后把它拉起来；
  运行中的客户端随后把旧登录态写回，覆盖切换结果。
- **根因**：Windows 进程检测只按映像名 `WorkBuddy`（`WorkBuddy.exe`）精确匹配，
  而 5.13.x 的常驻 GUI 进程是 `versions\<版本>\WorkBuddy-app.exe`（映像名
  `WorkBuddy-app`）；安装根的 `WorkBuddy.exe` 只是启动器。
- **修复**：
  - `CN_WINDOWS_IMAGES` 增补 `WorkBuddy-app`（国际版对称增补 `WorkBuddyAI-app`），
    进程检测、优雅关闭/强杀、注册表探测、单实例校验共用同一份映像名列表。
  - 新增 `resolve_windows_versioned_exe`：探测链（运行进程 → 缓存 → 注册表 → 兜底目录）
    命中安装根启动器时，解析到 `versions\` 下最新数字版本目录里的常驻主程序
    （`pick_latest_version_dir` 跳过 `.x.y.z.stub` 更新占位目录），启动直达常驻进程。
  - 新增 Windows 启动存活校验 `validate_windows_startup`（与 macOS 契约一致：500ms 轮询、
    总上限约 30s、出现后稳定运行 ≥10s 判成功、出现过随后消失立即报错）。

### 修复 3：启动环境消毒（`process.rs`）

- **现象**：从终端 / 自动化环境拉起时，WorkBuddy 启动即静默退出（exit 0），窗口不出现。
- **根因**：子进程继承了父环境的 `ELECTRON_RUN_AS_NODE=1`，Electron 主程序按纯 Node 模式
  运行后直接退出；`NODE_OPTIONS` 也可能注入不兼容标志。
- **修复**：新增 `build_windows_launch_cmd`，仅对子进程剔除 `ELECTRON_RUN_AS_NODE` 与
  `NODE_OPTIONS`；配合启动存活校验，失败时给出可读错误而不是静默成功。

### 测试

- `variant.rs`：三平台新布局路径、新/旧布局互不重叠、两档位同目录不同文件、新版映像名清单。
- `process.rs`：`WorkBuddy-app.exe` / `WorkBuddyAI-app.exe` 精确匹配且不跨档位误伤、
  注册表探测脚本包含新映像名、`pick_latest_version_dir` 选最新数字版本并跳过 stub、
  启动命令已剔除 Node 环境变量。

### 发布说明

- 本仓库的更新签名密钥独立生成（不再使用上游 `changexbc/workbuddy-switch` 的私钥），
  `tauri.conf.json` 的 updater `pubkey` 与 `endpoints` 已指向本仓库；从上游旧版本迁移的用户
  请直接下载本仓库 Release 的安装包覆盖安装一次，之后的自动更新由本仓库签名。
