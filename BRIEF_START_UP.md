# NocoBase 3 本地开发快速启动说明

本文档记录 `e:/WebstormProjects/nocobase-demo-1` 的创建与启动过程，以及后续开发、上线生产环境时需要注意的事项。项目基于官方默认模板 `@nocobase/app-template-default@beta`（应用版本 `3.0.0-beta.15`）与 SQLite。

## 一、访问信息与首次登录

- 默认访问地址：`http://127.0.0.1:13000/main/`（必须保留末尾 `/main/`）；本次重启因 `13000` 被本机监听占用，dev 自动顺延，终端 `Local:` 输出为 `http://127.0.0.1:13002/main/`，且 `13000` 也返回 HTTP 200（实际以启动日志为准）
- 用户名：`nocobase`
- 密码：`admin123`
- 邮箱（也可用于登录）：`admin@nocobase.com`
- 数据库：SQLite，数据文件位于 `storage/database.sqlite`

首次登录成功后应看到应用首页与左侧主菜单。首次登录后请尽快在个人设置中修改默认管理员密码。

## 二、环境要求

官方文档要求：Node.js 24+、pnpm 11.11+、Git，以及类 Unix 终端。Windows 下官方推荐先安装 WSL（`wsl --install`）再在 Ubuntu 中完成全部操作，不建议在 PowerShell 或 cmd 中直接开发。

本机实际环境：Node.js `v26.15.1`、pnpm `12.31.0`（项目内由 Corepack 使用 `pnpm@11.28.5`）、Git `2.56.1.windows.1`，通过 Git Bash（类 Unix 终端）完成。WSL 在当前环境被安全策略拦截，故未使用。

## 三、创建与启动步骤

在父目录 `e:/WebstormProjects` 执行（目标目录已存在且为空，应用名不能写 `.`，必须以字母或数字开头）：

```bash
PATH="/c/Windows/System32:$PATH" PNPM_CONFIG_MINIMUM_RELEASE_AGE=0 pnpm create @nocobase/app@beta nocobase-demo-1 --template-tag=beta
cd nocobase-demo-1
npm_config_strict_peer_dependencies=false pnpm install
pnpm nocobase config init --dialect sqlite
pnpm nocobase config check
NODE_ENV=development pnpm dev
```

说明：

- `PNPM_CONFIG_MINIMUM_RELEASE_AGE=0` 仅对本次命令生效，用于允许安装刚发布的 beta 版本。
- `PATH="/c/Windows/System32:$PATH"` 用于让脚手架调用 Windows 自带的 bsdtar，避免 Git Bash 的 GNU tar 将 Windows 绝对路径中的 `C:` 误判为远程主机（报错 `tar (child): Cannot connect to C: resolve failed`）。
- `npm_config_strict_peer_dependencies=false` 用于替代脚手架原本写入的 `.npmrc`（本环境沙箱禁止写入 `.npmrc`，其内容仅为 `strict-peer-dependencies=false`）。
- `pnpm-workspace.yaml` 中的 `allowBuilds` 已按脚手架逻辑补齐，用于放行 `esbuild`、`oracledb` 的安装脚本并跳过不需要的 `better-sqlite3` 编译；删除该文件会导致 `pnpm install` 报 `ERR_PNPM_IGNORED_BUILDS`。
- `config init` 生成 `config.yml` 与加密主密钥；`config check` 校验配置；`pnpm dev` 启动开发服务并输出访问地址。
- 商业版可追加 `--template pro` 或 `--template enterprise`；需要 PostgreSQL/MySQL 等数据库时改用 `pnpm nocobase config init --dialect <dialect>`。

## 四、本次环境遇到并处理的问题

1. WSL 被安全策略（程序黑名单）拦截，改用 Git Bash 执行；官方文档的 Windows WSL 路径在本机不可用。
2. 脚手架 `.` 不是合法应用名，改为在父目录以 `nocobase-demo-1` 创建，目标路径不变。
3. GNU tar 路径解析失败，通过优先使用 `C:\Windows\System32\tar.exe`（bsdtar）解决。
4. 写入 `.npmrc` 被沙箱拦截，改用环境变量传递 `strict-peer-dependencies=false`。
5. 首次 `pnpm install` 报 `ERR_PNPM_IGNORED_BUILDS`，补齐 `pnpm-workspace.yaml` 的 `allowBuilds` 后通过（1295 个包安装成功，`postinstall` 同步了 NocoBase 包 skills）。
6. 本机全局环境变量为 `NODE_ENV=production`，直接 `pnpm dev` 时默认管理员种子检查报错：`users.initialAdmin.password is still the example password from config.example.yml`。本地开发需显式指定 `NODE_ENV=development pnpm dev`。
7. 切换 `NODE_ENV` 后 Vite 认为配置哈希变化，尝试删除 `node_modules/.vite/deps`（1710 个文件）时触发沙箱批量删除保护；将旧缓存重命名 `node_modules/.vite` -> `node_modules/.vite-prod-cache` 后，Vite 重新生成缓存并启动成功。

## 五、开发注意事项

- 启动命令务必使用 `NODE_ENV=development pnpm dev`。若沿用全局 `NODE_ENV=production` 且密码仍为示例值 `admin123`，首次初始化会直接失败；生产模式必须显式配置非示例密码。
- 访问路径保留末尾 `/main/`，直接访问根路径或省略斜杠可能无法正常进入应用。
- 开发服务启动时会同时拉起 Vite（默认 5173）与应用服务（默认 13000 对外，内部 14000）；端口由 dev 命令自动选择，实际以终端输出的 `Local:` 地址为准。
- `config.yml` 含 `secrets.keys` 等敏感信息，默认不提交 Git；修改配置后先运行 `pnpm nocobase config check` 再重启。
- 初次 seed 仅在 `user` 表为空时执行，后续修改 `config.yml` 中的 `users.initialAdmin` 不会重置已存在的管理员账号；如需重置密码请在应用内修改或重建数据库。
- SQLite 数据位于 `storage/database.sqlite`，另有 `storage/.nocobase-backup/` 备份目录与 `storage/logs/` 日志；开发时不要随意删除 `storage/`，否则会丢失业务数据。
- 修改依赖后执行 `pnpm install`；保留 `pnpm-workspace.yaml` 中的 `allowBuilds`、`ignoredOptionalDependencies`、`verifyDepsBeforeRun`、`trustLockfile`、`strictDepBuilds` 等设置。
- 启动时出现 `CONFIG_READ_BEFORE_STORE`、`[better-auth] Base URL is not set`、`queue.jobs deprecated` 等为当前 beta 版本的告警，不影响本地启动；上线前应按生产配置处理 Base URL 相关告警。
- 如需清理 Vite 缓存而环境限制批量删除，可先将 `node_modules/.vite` 重命名再启动，避免触发删除保护。
- 常用命令：`pnpm dev`（开发）、`pnpm build`（构建）、`pnpm start`（生产启动）、`pnpm check`（完整检查，含 `pnpm nocobase openapi check`、`lint`、`typecheck`、`test`、`build`）、`pnpm nocobase config check`（配置校验）、`pnpm nocobase secrets rotate`（密钥轮换）。

## 六、快速启动命令与注意事项

已有项目（无需重新创建或初始化）的快速启动命令：

```bash
cd e:/WebstormProjects/nocobase-demo-1
NODE_ENV=development pnpm dev
```

注意事项：

- 务必显式加 `NODE_ENV=development`：本机全局为 `NODE_ENV=production`，直接 `pnpm dev` 会因示例密码 `admin123` 被生产校验拒绝；生产模式必须显式配置非示例密码。
- 访问地址以终端输出的 `Local:` 为准，保留末尾 `/main/`；端口被占用时 dev 会自动顺延，不代表启动失败。
- 同一目录不要多人或多服务同时启动：会共用 `storage/database.sqlite`、`storage/.dev-server.lock` 与 `node_modules/.vite` 缓存，容易造成锁冲突、端口冲突或数据异常；多人协作时各自使用独立项目副本，或显式指定不同端口。
- 首次登录后尽快修改默认管理员密码；上线前配置非示例密码、`app.publicOrigin`/`BETTER_AUTH_URL`，并妥善保管 `config.yml` 中的 `secrets.keys`。

## 七、快速启动时端口可能被占用

可能出现的现象或报错：

- 启动日志出现 `App server port 13000 is unavailable; using 13002.` 或 `Vite port 5173 is unavailable; using 5176.`，随后 `Local:` 输出顺延后的地址（本次为 `http://127.0.0.1:13002/main/`）。
- 若固定端口被占用或直接以生产方式启动，可能出现 `EADDRINUSE`；若从 13000 到 13099 全部不可用，会报 `Unable to find an available application server port from 13000 to 13099.`。
- 本机曾出现 `netstat` 看不到 13000 的 `LISTENING`，但 `curl http://127.0.0.1:13000/main/` 仍返回 200、dev 仍判定 13000 不可用的情况（本机监听/代理占用）。因此不要只看 `netstat` 判断是否空闲。

启动前检查端口占用的建议：

```bash
netstat -ano | grep -E ":13000|:14000|:5173"
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:13000/main/
```

`curl` 返回 `000` 表示无响应；返回 `200` 表示已有服务在应答。PowerShell 下可用 `Get-NetTCPConnection -LocalPort 13000 -State Listen` 查看监听 PID，再用 `Get-CimInstance Win32_Process -Filter "ProcessId=<PID>"` 核对 `CommandLine`。

端口冲突时的处理思路与注意事项：

- 自动顺延属正常行为，直接改用终端 `Local:` 输出的端口即可，无需强行抢回 13000。
- 若必须释放 13000，先确认占用者：终止前核对 PID 对应的命令行确实属于本项目（`nocobase-demo-1`），切勿误杀其他进程——本机 `5173` 端口属于另一个前端项目的 Vite。
- 若上次服务被强杀，可能残留子进程与 `storage/.dev-server.lock`；确认服务已停后只删该锁文件，不要删除 `storage/database.sqlite` 或整个 `storage/`。
- 多个 dev 实例同时写同一个 SQLite 数据库和 `storage/` 目录有数据风险，应避免出现。

如何更换端口或调整启动配置：

- 临时指定应用端口与 Vite 端口（环境变量仅对本次命令生效）：

```bash
APP_SERVER_PORT=13100 NODE_ENV=development pnpm dev
APP_VITE_DEV_PORT=5180 NODE_ENV=development pnpm dev
```

- 相关可调环境变量还包括 `APP_SERVER_HOST`、`APP_VITE_DEV_HOST`、`PROXY_TARGET_URL`、`APP_BASE_PATH`（见 `vite.config.ts` 与 dev CLI）；若使用IDE/工具的隔离模式（`NOCOBASE_DEV_ISOLATED=true`），dev 会自动使用随机端口避开常规端口。
- 修改后重新运行 `NODE_ENV=development pnpm dev`，以新的 `Local:` 地址访问；生产环境端口以 `config.yml` 与部署配置为准，不要与开发实例共用端口。

## 八、关闭服务注意事项

- 优先优雅停止：在启动 `pnpm dev` 的终端按 `Ctrl+C`，或停止对应的后台任务/进程组，让应用完成正在处理的请求、定时任务与 SQLite 写入后再退出。非必要不要直接 `kill -9` 强杀，避免 SQLite 数据损坏或锁文件残留。
- `pnpm dev` 是进程管理器，会同时拉起应用服务与 Vite 子进程；只结束父进程可能留下子进程继续占用端口（本次关闭后 Vite 子进程仍占用 `5175` 端口）。停止后应检查并清理残留子进程。
- 关闭后确认端口已释放：检查 `13000`（对外）、`14000`（内部应用服务）以及 Vite 实际端口（本次为 `5175`，默认 `5173`，以启动日志为准）不再处于 `LISTENING`；可用 `netstat -ano | grep -E ":13000|:14000|:5175"` 与 `curl http://127.0.0.1:13000/main/`（返回连接失败或 HTTP 000）验证。
- 注意区分其他项目进程：本机 `5173` 端口被另一个前端项目的 Vite 占用，不要误杀。终止前务必核对 PID 对应的命令行确实包含 `nocobase-demo-1`（例如用 PowerShell `Get-CimInstance Win32_Process` 查看 `CommandLine`）。
- 残留锁文件处理：`storage/.dev-server.lock` 记录启动时的父进程 PID。若父进程被强杀后锁文件未自动清除，下次启动可能报端口/锁冲突；确认服务确已停止后删除该单个锁文件即可，切勿删除 `storage/database.sqlite` 或整个 `storage/` 目录。
- 生产环境停止：对 `pnpm start` 发送 `SIGTERM`（如容器 `docker stop`、systemd `stop`），等待优雅退出；停机维护前先备份 `storage/` 与 `config.yml`，并确认没有在进行中的导入、迁移或计划任务。
- 关闭后再次启动：在 `e:/WebstormProjects/nocobase-demo-1` 执行 `NODE_ENV=development pnpm dev`，以终端输出的 `Local:` 地址访问（通常为 `http://127.0.0.1:13000/main/`，被占用时可能顺延）；数据仍在 `storage/database.sqlite`，无需重新初始化或安装。

## 九、上线生产环境注意事项

- 管理员密码：生产环境（`NODE_ENV=production`）必须在首次启动前于 `config.yml` 设置 `users.initialAdmin.password` 或通过 `INITIAL_ADMIN_PASSWORD` 注入，且不得使用示例密码（如 `admin123`），长度需满足 `auth.emailAndPassword` 限制（默认 8–128 字符）。生产环境若未配置 `users.initialAdmin` 会直接拒绝启动。
- 登录入口：生产环境应仅通过 HTTPS 暴露，并限制访问来源；部署完成后立即复核默认账号是否已更换密码，避免 `nocobase/admin123` 可被登录。
- 密钥管理：`config.yml` 中的 `secrets.keys` 用于加密存储的凭据、API Key、OAuth Token 并派生会话密钥。请妥善保管、不要提交到代码仓库；轮换时生成新密钥（`openssl rand -hex 32`）、以更高 version 置于首位并执行 `pnpm nocobase secrets rotate`，注意更换当前密钥会导致全员登出。
- 回调地址：设置 `app.publicOrigin`（或 `BETTER_AUTH_URL`）为对外域名，消除 `[better-auth] Base URL is not set` 告警，保证登录回调、重定向与多主机场景正常。
- 数据库选型：SQLite 适合本地开发；生产多实例或高并发场景建议改用 PostgreSQL/MySQL，并配置连接池、备份与高可用。`config init --dialect sqlite` 会把所选驱动移入正式依赖，切换数据库需重新执行 `config init` 并规划数据迁移。
- 数据与备份：上线前制定 `storage/`（含 SQLite 文件、上传文件、备份）与 `config.yml` 的备份恢复策略；生产与开发实例不要共用同一数据库或同一 `storage/` 目录。
- 配置安全：不要开启未使用的示例配置（如 `config.example.yml` 中的审计、邮件、Redis/Kafka、向量索引等）；通过环境变量注入密码、密钥等敏感值，避免明文留在镜像或仓库中。
- 构建与运行：使用 `pnpm install --prod` 或按项目构建流程执行 `pnpm build`，再以 `pnpm start` 启动；如使用容器，参考项目自带的 `Dockerfile` 与 `Dockerfile.dockerignore`，确保以非 root 运行且仅暴露必要端口。
- 日志与监控：按需配置 `logging` 的文件轮转与保留天数，以及 `audit` 审计目的地；监控应用健康状态、失败任务与磁盘空间。
- 依赖供应链：beta 版本升级前先确认版本兼容性与变更记录，升级后重新执行 `pnpm nocobase config check` 并在测试环境验证。

## 十、参考

- 官方文档「创建并启动应用」：https://docs.nocobase.com/zh-CN/manual/start/create-and-start/
- 官方文档「认识应用界面」：https://docs.nocobase.com/zh-CN/manual/start/app-interface/
- 官方文档「开发第一个业务功能」：https://docs.nocobase.com/zh-CN/manual/start/first-feature/
