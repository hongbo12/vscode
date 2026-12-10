# 原生差异审阅的源码与兼容构建

功能源码维护在当前主仓库。补丁以官方 1.150.0 提交 `c1c08d4bc39acf595a956a93846b9cd257d466af` 为构建基线；主仓库继续保留 1.139.0，不需要切换分支或修改已安装的编辑器。

## 日常修改位置

- `src/vs/workbench/api/common/codexExternalEditBridge.ts`：插件事件、工作目录和手动审批。
- `src/vs/workbench/api/browser/mainThreadChatSessions.ts`：跨进程桥接和审阅会话注册。
- `src/vs/workbench/contrib/chat/browser/chatEditing/codexExternalEditReviewSession.ts`：修改前内容、保留、撤销、删除、新建和未保存内容保护。
- `src/vs/workbench/contrib/chat/browser/chatEditing/codexWorkspaceEditCapture.ts`：每轮开始前保存工作区文本基线，捕获通用工具和终端写文件的结果。
- 同目录的原生编辑器组件：显示和交互。
- `templates`：安装、验证、备份恢复脚本及包内说明。

不要编辑 `.build/native-codex-diff` 中自动生成的兼容源码或压缩产物。新增功能文件需要加入 `target.json` 中的文件清单。

## 一次构建并打包

先安装项目及构建工具的依赖。需要 Git(版本控制工具)、Node.js(脚本运行环境)、npm(软件包管理工具)、Corepack(包管理器版本启动工具) 和 Windows PowerShell(微软命令行脚本环境)。1.150.0 使用 pnpm(快速软件包管理工具) 锁文件，构建脚本通过启动工具使用官方声明的包管理器版本，冻结锁文件并跳过安装脚本；旧版本仍使用原有依赖安装方式。

在仓库根目录运行：

```powershell
git fetch https://github.com/microsoft/vscode.git c1c08d4bc39acf595a956a93846b9cd257d466af
node build/native-codex-diff/build.mjs all --official-app-dir 'D:\Microsoft VS Code\c1c08d4bc3\resources\app'
```

也可使用仓库快捷命令 `npm run native-diff:package -- --official-app-dir 'D:\Microsoft VS Code\c1c08d4bc3\resources\app'`。

命令读取当前工作区的源码内容，包含尚未提交的改动。它从 `target.json` 指定的开发基线提取功能差异，在独立的工作树上应用到官方 1.150.0，并使用该版本自身的锁文件安装构建依赖。发生合并冲突时停止，保留现场供检查。

构建以指定官方安装中的本地化文件为参考，保留旧消息编号；新增消息保留英文原文。目标版本或提交号不符、源码发生变化、产物被修改、哈希校验失败时停止打包。

产物位于 `dist/native-codex-diff/1.150.0-<源码哈希>-<打包工具哈希>/`，包含独立补丁目录和压缩包。根据指定的官方应用目录生成本机安装路径配置，重新安装时无需再次输入路径。打包命令会先执行包检查，以及临时安装副本上的安装、验证、重复安装和恢复测试。不会关闭或修改正在运行的编辑器。同一份产物已存在时停止，避免覆盖已有包。

也可分别执行 `prepare`(准备兼容源码)、`build`(编译) 和 `package`(打包)；后两个阶段仍需指定官方应用目录。源码变化后重新执行完整命令，不复用旧产物。

## 功能验证

```powershell
npm run transpile-client
.\scripts\test.bat --run src/vs/workbench/api/test/common/codexExternalEditBridge.test.ts --run src/vs/workbench/contrib/chat/test/browser/codexExternalEditReviewSession.test.ts
```

这些测试覆盖审批和实际文本模型、内存文件系统中的保留／撤销行为。安装测试不代替真实界面的点击验证。

升级官方目标版本时，需要更新 `target.json`、安装模板的版本限制，并重新验证兼容构建。开发基线用于提取本功能的完整修改，不能直接改成最新提交，否则已有功能可能从差异中消失。

1.150.0 的桌面主进程分为 `main.js`(启动入口) 和 `mainImpl.js`(实际读写工作区的入口)。打包时从指定安装目录读取两个官方文件，只改写静态导入的 `fs`(文件系统模块)，以便按磁盘内容读取工作区文件。构建和打包之间会核对两份输入、变换脚本和输出的哈希；安装与恢复验证覆盖全部七个载荷文件。

1.150.0 继续使用 `compatibility/chat-sessions-1.143.1.patch` 中的主线程审阅桥接适配，保留上游提取后的会话提交逻辑。修改主线程桥接功能后，需要同步更新这份版本补丁并重新构建。

1.150.0 沿用 1.144.0 的待审阅条目查找、导航和删除预览，以及 1.148.0 的桌面构建规则。与 1.149.1 相比，上游在扩展宿主协议中调整了链接打开和网关接口，审阅会话接口未变。工具栏继续使用 1.149.0 的补丁，支持自定义文本编辑器导航；普通代码编辑器继续在改动不在可见范围时显示“跳转到修改”。`compatibilityPatches`(版本补丁映射)指定每个文件使用哪份补丁。
