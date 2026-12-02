# CNAGENT v3.3.2

受控 Claude、本机独立 Magpie 与 JP 网络出口。新 CN 不获得 JP SSH 管理权限。

- [完整安装包](https://github.com/saltonzhang/cnagent/releases/download/v3.3.2/CN-MAC-AI-DEPLOYMENT-KIT.zip) · [SHA256](https://github.com/saltonzhang/cnagent/releases/download/v3.3.2/CN-MAC-AI-DEPLOYMENT-KIT.zip.sha256)
- **已有 CN 无需重装**：[仓库共享组件小更新](https://github.com/saltonzhang/cnagent/releases/download/v3.3.2/CN-MAC-REPO-SHARING-UPDATE.zip) · [SHA256](https://github.com/saltonzhang/cnagent/releases/download/v3.3.2/CN-MAC-REPO-SHARING-UPDATE.zip.sha256)
- [新 CN 安装提示词](AI-INSTALL-PROMPT.md) · [已有 CN 升级提示词](AI-UPDATE-PROMPT.md) · [管理员签发提示词](AI-ADMIN-PROMPT.md)
- [安装手册](CN-MAC-AI-DEPLOYMENT.md) · [仓库共享手册](fleet-kit/repo-sharing/README.md) · [JP 管理手册](JP-MAC-DEVICE-ENROLLMENT.md)

## v3.3.2 更新

管理员签发提示词更新：签发默认 --unlimited，真实额度由管理台额度池按份额控制；新设备份额取未分配部分均分；撤销设备要同时移出交付记录和管理台策略；已撤销的设备 ID 不可复用。管理台页面新增份额滑块，并取消月额度限制。

上一版：安装提示词简化：只检查 CN 专属的账户、端口和目录冲突，不询问本机其他服务；仓库共享只安装工具，不询问项目路径，之后用 share-repo 授权。软件版本、设备策略和 JP 配置与 v3.3.0 相同。

## 新 CN 安装提示词

把下面整段发给新 CN Mac 上的 AI（普通管理员账户，有终端权限）：

```text
请按 https://github.com/saltonzhang/cnagent/releases/tag/v3.3.2 实际安装本机受控 Claude 环境，不要只给方案。
下载同版 CN-MAC-AI-DEPLOYMENT-KIT.zip 和 SHA256，校验后阅读包内 CN-MAC-AI-DEPLOYMENT.md、适用 AGENTS.md，先检查系统、账户、端口及已有安装，安装所有必要软件。只检查 CN 专属项：cnagent/cnagentnet 账户、端口 3435/44337/18190、/Library/Application Support/CN-Agent-Egress、/Library/Application Support/CN-Agent-Installer-v3、/var/db/cn-agent-egress-net。用户 Downloads 下的 CN-Agent-Enrollment 是安装器自己的申请文件输出目录，里面的旧文件不是冲突，不要因此停止，也不要删除；发现前面列出的路径冲突时才停止，不删除状态绕过。本机其他已有软件和服务一律不接触、不询问、不在报告里描述。
按 162 当前配置规则：Claude 默认 model=sonnet；ANTHROPIC_DEFAULT_SONNET_MODEL、ANTHROPIC_DEFAULT_OPUS_MODEL、ANTHROPIC_DEFAULT_HAIKU_MODEL 全部指向 remote-magpie/group/cn-default，实际模型由 JP 统一选择。菜单可以保留多个 Custom 标签；不隐藏菜单、不新加模型白名单、不强制 effort。Claude 保持 2.1.198；新装 CN 前端 Magpie 为经验证的官方 0.1.4777；JP 定制核心不替换，不加入未接入的分类修复。
复用办公室现有 WireGuard 和 JP 10.9.8.30。CN 不 SSH 登录 JP，不索取其管理凭据。逐机生成私钥和 request.json，告诉我申请文件路径，等待管理员确认设备并设置、核验独立 Key 的额度后返回 access.json，管理员还需在 JP 管理台配置并启用该设备策略（普通 CN 不索要管理账号），再导入继续安装；不自行默认不限额，不共享其他设备 Key。
接入包含秘密，Key 默认自动配置；如管理员省略 Key，仅通过本机隐藏输入。不打印 Key、私钥、接入包正文，不上传到仓库。
失败不能回退国内直连。不要复制其他设备的身份、UID、路由或专用 SSH 授权；这些不属于通用基线。
使用 JP Agent Profile 或新建的 Start-JP-Agent-Fresh.command 进入专用账户；不要安装 iTerm Claude 集成或重置个人偏好。要退出旧 Claude 和旧父 shell，再新开会话，不能把恢复旧终端当作新沙箱。
实际验收 Claude 回答与工具调用、日本出口、普通账户不能借用受控入口、私钥不可读、readlink /etc/localtime 被拒绝、date 为 JST/+0900、普通账户保留系统时区、退格键和 TUI 正常。GUI 授权不足明确等待人工，未完成不能称为可用。
安装仓库共享组件工具，不询问项目，不共享任何项目，只在交付报告说明之后可用 share-repo 授权；不要自动扫描或开放 Home，也不要设置 safe.directory=*。默认仅 Git 已跟踪文件共享，提供 share-repo --refresh 一键刷新；保留 ignored、.env、SSH/GPG 凭据排除。优先 /Users/Shared 专用目录；如果需要 Home 父目录遍历，先说明影响再获取授权，不要擅自加 --allow-home-traverse。
仓库选择可用 --share-repo 与 --git-name/--git-email；导入访问包继续安装时也要重复传入这些参数。我另行提供项目时才使用这些参数。阅读包内 repo-sharing/README.md，使用临时仓库验证双方读写/提交，禁止对用户项目做试验提交。旧版用 install_repo_sharing.py 单组件升级，不重装、不改 UID/Key/网络。
不要执行 git push。交付版本、设备 ID、无秘密路径、真实验收结果、启动方法及诊断/回滚说明。
```

已有 CN 升级、管理员签发用的提示词见 [AI-UPDATE-PROMPT.md](AI-UPDATE-PROMPT.md)、[AI-ADMIN-PROMPT.md](AI-ADMIN-PROMPT.md)。

## 本机仓库共享

整合并改造用户提供的 share-git-repo.py：识别本机宿主账号，不写死 chase；宿主与 cnagent 可在同一个明确授权仓库里读写、提交，使用个人的提交身份。默认只给已跟踪文件增加 ACL；新文件 git add 或编辑器原子保存后，使用一键刷新。

```sh
"/Library/Application Support/CN-Agent-Egress/share-repo" /Users/Shared/projects/example --git-name 'Agent Name' --git-email 'agent@example.com'
"/Library/Application Support/CN-Agent-Egress/share-repo" /Users/Shared/projects/example --refresh
```

不自动共享 Home、宿主 SSH/Keychain/Token，不设置 safe.directory=*。默认敏感文件排除，有组/其他用户可读的敏感排除项会阻止处理，要求先核实权限。Git 对象库历史及 hooks/config 为共同信任范围，不承诺隔离历史秘密。推荐 /Users/Shared 专用目录；Home 父目录遍历必须明确接受影响，不能自动加权限。私有远端的推送仍需要 Agent 独立凭证，工具不提供远端授权。

安装 helper 本身不改变任何仓库权限。既有 CN 用小更新内 install_repo_sharing.py 预览／apply，只添加组件，不重启原模型/网络服务，不改变设备身份；旧试点只做此组件升级，不接管其服务状态。仓库变更有每账户私密操作记录及冲突保护回滚，不撤销后续提交。

## 设备接入

新 CN：下载并校验完整 ZIP → 安装依赖和独立账户 → 导出 request.json → 管理员确认、签发独立 access.json → 管理员在 JP 管理台启用设备策略 → CN 导入验收。源码目录不含软件大文件，不直接用它安装。每台一个 Key；设备证书与 Key 由当前 JP 入口绑定。普通 CN 不需要管理员网页账号或 JP SSH。

JP 管理台分别控制模型、effort 和每设备 5H Token 预算，并显示备注及每日用量。原生签发/额度脚本支持 --period 5h|day|week|month，或明确批准的 --unlimited，默认不擅自放开额度。上游服务 Key 与设备 Key 是不同层，禁止交换设备 Key。

## 验证与范围

77 项 setup 测试 + 9 项基础测试通过。真实 CN162 双账户/受控启动器测试覆盖：双方提交、原子保存及新跟踪文件刷新、忽略 .env 仍不可读、初次共享回滚。双方均用临时 HOME 和临时仓库；没有修改个人 Git 配置或真实项目。见 [验收证据](REPO-SHARING-VALIDATION.json)。这不是全新 CN 完整系统安装或 20 人压测。

软件基线保持 Claude 2.1.198、官方前端 Magpie 0.1.4777、Python 3.14.10、iTerm2；JP 定制核心及账户不替换。默认 model=sonnet，三个默认别名指向 remote-magpie/group/cn-default，实际模型/effort 由 JP 设备策略决定。普通 VS Code、Codex 工具链以及尚待确认的自动模式分类修复不宣称已支持。

时区与默认别名小更新继续提供，不改系统时区、网络或凭证。受控进程 JST、Agent localtime 文件读取限制等保留；这些不保证完整隐藏宿主位置。
