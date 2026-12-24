# MCP SuperAssistant Enterprise 完整使用教程

本教程面向希望在 **Google Gemini Enterprise（`https://enterprise.gemini.google.com`）** 中使用本地 MCP 工具（如读写文件、搜索代码、执行命令）的用户，基于 [srbhptl39/MCP-SuperAssistant](https://github.com/srbhptl39/MCP-SuperAssistant) `v0.7.3`（提交 `30bb204`，MIT 协议）进行最小化精准适配。

> **免责与安全提醒**
> - 本项目非 Google 官方产品，也不隶属于上游原作者。
> - 接入 `desktop-commander` 等本地 MCP 工具等同于向网页端对话开放本机文件读写与终端执行能力。**请勿在未获授权的企业账号中使用**，并建议初次使用时保持 **Auto-Execute / Auto-Submit 关闭**，手动核对参数后再点击 **Run**。
> - 本仓库 Releases 提供的预构建包在构建时留空了 PostHog / GA4 Key，默认**不会**发送使用统计遥测。

---

## 一、这个版本改动了什么

原版 `MCP-SuperAssistant v0.7.3` 虽然会在 `*://*.gemini.google.com/*` 上注入内容脚本，但在 `enterprise.gemini.google.com` 上存在三个核心问题：

1. **找不到 MCP 按钮挂载点**：控制台报错 `Could not find insertion point after 15 attempts`，因为企业版使用独立 Angular 前端（`app-chat-input-area` / `composer-bottom-row`），与消费版 `gemini.google.com` 的 DOM 不同。
2. **站内切换对话判定失效**：`isSupported()` 正则写死了 `gemini.google.com`，且 `SidebarManager.isNavigationEvent()` 未包含 `/cid/`。
3. **原版 0.7.3 自动化开关错位**：`GeminiAdapter.createToggleStateManager()` 中 `autoInsert` 错误地读写了 `autoSubmit`，`setAutoExecute` 为空实现。

本分支仅改动 5 个源码文件（`+113 / -43`）：

| 文件 | 改动说明 |
| --- | --- |
| `pages/content/src/plugins/adapters/gemini.adapter.ts` | 支持 `enterprise.gemini.google.com` 与 `/u/<n>/cid/...` 路径；新增企业版专属选择器优先级（输入框 `div.composer-ce-input[contenteditable="true"]`、底部栏 `.composer-bottom-row`、`+` 按钮容器 `.composer-menu-wrapper`、发送按钮 `button.composer-send-btn` / `button[ai-element-send]`、上传组件等）；补充 `InputEvent` 派发与 `aria-disabled` / `aria-busy` 判断；修复 `autoInsert` / `autoSubmit` / `autoExecute` 读写错位。 |
| `pages/content/src/plugins/adapters/defaultConfigs/gemini.config.ts` | 同步补充企业版默认选择器。 |
| `pages/content/src/components/sidebar/SidebarManager.tsx` | `isNavigationEvent()` 识别 `enterprise.gemini.google.com` 的 `/cid/` 导航，避免误销毁侧边栏。 |
| `pages/content/src/services/input-chips.ts` | 补充 `enterprise.gemini.google.com` 的字体与圆角主题映射。 |
| `pages/content/src/render_prescript/src/renderer/styles.ts` | 补充 `enterprise.gemini.google.com` 的工具卡片字体与圆角样式映射。 |

---

## 二、环境准备

- **浏览器**：推荐使用 **Google Chrome**（或 Edge 等 Chromium 浏览器），支持开发者模式永久加载未打包扩展。
  - *注：正式版 Firefox 不支持永久加载未签名扩展，仅能通过 `about:debugging` →「此 Firefox」→「临时载入附加组件」临时调试。*
- **Node.js**：用于运行本地 MCP 代理服务（建议 Node.js 20+；若自行从源码构建需 Node.js 22.12+ 与 pnpm 9.15.1+）。

---

## 三、安装浏览器扩展（零构建）

1. 前往本仓库 **Releases** 页面，下载最新 `mcp-superassistant-enterprise-chrome.zip`。
2. 将压缩包解压到一个**不会被误删的固定目录**，例如：
   - Windows：`C:\Users\<你的用户名>\.mcp-superassistant\chrome-extension-enterprise`
   - macOS / Linux：`~/.mcp-superassistant/chrome-extension-enterprise`
3. 打开 Chrome，地址栏访问 `chrome://extensions/`。
4. 开启右上角的 **开发者模式**。
5. 点击左上角 **加载已解压的扩展程序**，选中刚刚解压的目录（该目录内应直接看到 `manifest.json`）。
6. 确认扩展卡片显示 **MCP SuperAssistant 0.7.3** 且已启用。

### Firefox 加载方式（临时调试）

1. 在 Releases 下载 `mcp-superassistant-enterprise-firefox.zip` 并解压到固定目录（例如 `~/.mcp-superassistant/firefox-extension-enterprise`）。
2. 地址栏打开 `about:debugging` → 左侧点击 **此 Firefox** → **临时载入附加组件**。
3. 选中解压目录中的 `manifest.json`（该包的 `gecko.id` 已改为 `mcp-superassistant-enterprise@local`，避免与原版 AMO 扩展冲突）。
4. *注意：正式版 Firefox 重启后会移除临时载入的未签名扩展；如需永久安装，建议使用 Chrome，或使用 Firefox Developer Edition / Nightly / ESR。*

---

## 四、配置并启动本地 MCP 代理

浏览器扩展不能直接启动本机 stdio MCP 进程，需要通过官方代理 `@srbhptl39/mcp-superassistant-proxy` 将本地工具暴露为 SSE 服务（默认 `http://localhost:3006/sse`）。

### 1. 安装代理与 MCP Server（示例：Desktop Commander）

```bash
npm install -g @srbhptl39/mcp-superassistant-proxy@0.1.9 @wonderwhy-er/desktop-commander@0.3.7
```

> 如果只想先做最小权限测试，也可以把 `@wonderwhy-er/desktop-commander` 换成 `@modelcontextprotocol/server-filesystem`，仅授权一个测试目录。

### 2. 创建配置文件 `config.json`

建议放在用户目录下的独立文件夹（例如 `~/.mcp-superassistant/config.json` 或 Windows 的 `%USERPROFILE%\.mcp-superassistant\config.json`），不要放进业务代码仓库。

**通用方式（npx）：**
```json
{
  "mcpServers": {
    "desktop-commander": {
      "command": "npx",
      "args": ["-y", "@wonderwhy-er/desktop-commander"]
    }
  }
}
```

**Windows 推荐直连 node 方式（更稳，避免 `npx` / `.ps1` 兼容问题）：**

先查看全局包安装路径：
```powershell
npm root -g
```
假设返回 `E:\nvm\v24.24.0\node_modules`，则 `config.json` 写法为：
```json
{
  "mcpServers": {
    "desktop-commander": {
      "command": "node",
      "args": [
        "E:\\nvm\\v24.24.0\\node_modules\\@wonderwhy-er\\desktop-commander\\dist\\index.js"
      ]
    }
  }
}
```

**最小权限示例（仅允许读写指定目录）：**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\<你的用户名>\\.mcp-superassistant\\sandbox"
      ]
    }
  }
}
```

### 3. 启动代理

```bash
mcp-superassistant-proxy --config ~/.mcp-superassistant/config.json --outputTransport sse --port 3006 --healthEndpoint /healthz
```

**Windows PowerShell 一键启动脚本 `start-proxy.ps1`：**
```powershell
$ErrorActionPreference = "Stop"
$configPath = Join-Path $PSScriptRoot "config.json"
mcp-superassistant-proxy --config $configPath --outputTransport sse --port 3006 --healthEndpoint /healthz
```

> 若未全局安装代理，把命令开头的 `mcp-superassistant-proxy` 换成 `npx -y @srbhptl39/mcp-superassistant-proxy@0.1.9`。

### 4. 验证代理是否正常

在另一个终端或浏览器打开：
- 健康检查：`http://localhost:3006/healthz` → 应返回 `ok`
- SSE 端点：`http://localhost:3006/sse` → 代理日志应显示 `Connected to server: desktop-commander` 及工具数量（25 个）

---

## 五、在 Gemini Enterprise 中使用

1. 打开你的 Gemini Enterprise 对话页面：
   `https://enterprise.gemini.google.com/u/<序号>/cid/<会话ID>`
   并刷新一次页面。
2. 打开右侧 **MCP SuperAssistant 侧边栏**：
   - 传输协议选择 **SSE**
   - Server URL 填入 `http://localhost:3006/sse`
   - 点击 **Connect**，确认状态变为绿点 **Connected**。
3. 切换到 **Tools** 标签页，**按需勾选要启用的工具**（工具越少，提示词越短，模型越稳定；初次测试可只留 `list_directory`、`read_file`）。
4. 看输入框左下角 **`+` 按钮右侧**，应出现 **`MCP`** 按钮：
   - 悬停或点击 **MCP** 按钮，通过 **Insert** 将 **MCP Instructions** 芯片挂到输入框上方；
   - 或从侧边栏 **Instructions** 标签页复制指令后手动粘贴发送。
5. 发出一次无害测试指令，例如：
   > 用 `desktop-commander.list_directory` 列出 `C:\Users\<你的用户名>\.mcp-superassistant` 目录
6. AI 按约定 `jsonl` 格式输出后，页面会渲染出紧凑工具卡片：
   - **手动模式（推荐先试）**：点击 **Run** → 展开结果后点 **Insert**（或 **Copy** 手动粘贴）→ 发送；
   - **全自动模式**：在 **MCP** 按钮菜单中按需开启 **Auto-Execute**、**Auto-Insert**、**Auto-Submit**。

---

## 5.5、补齐「网页测试 + 交付截图 + 图片自动回传」工作流（v0.7.3-enterprise.2 新增）

从 `v0.7.3-enterprise.2` 起，本分支支持**自动提取 MCP 返回的 `image` 内容块（PNG / JPEG / WebP，单图 ≤ 4 MiB、单次最多 4 张，校验真实文件头）**：

- 在工具结果卡片中**直接渲染缩略图预览**，并提供 **`Attach Images (N)`** 手动挂图按钮；
- 开启 **Auto-Insert**（以及可选 **Auto-Submit**）后，**自动通过企业版 `input.composer-file-input[type="file"]` 把截图挂为附件**（支持回退到拖拽模拟），再把 `<function_result>` 文本一起发回 Gemini Enterprise 做视觉验收；
- 不会再把几十上百 KB 的原始 base64 文本塞进输入框。

### 1. 在同一个 `config.json` 中接入 `@playwright/mcp`

```bash
npm install -g @playwright/mcp@0.0.88
```

在 `config.json` 中并列加入 `playwright`（示例为 Windows 直连 `node`，`--headless` + `--isolated` + `--image-responses allow`，截图同时保存到 `screenshots` 目录）：

```json
{
  "mcpServers": {
    "desktop-commander": {
      "command": "node",
      "args": [
        "E:\\nvm\\v24.24.0\\node_modules\\@wonderwhy-er\\desktop-commander\\dist\\index.js"
      ]
    },
    "playwright": {
      "command": "node",
      "args": [
        "E:\\nvm\\v24.24.0\\node_modules\\@playwright\\mcp\\cli.js",
        "--browser", "chrome",
        "--headless",
        "--isolated",
        "--image-responses", "allow",
        "--viewport-size", "1280x800",
        "--output-dir", "C:\\Users\\<你的用户名>\\.mcp-superassistant\\screenshots"
      ]
    }
  }
}
```

> **省 token 建议**：接入后总工具数会变成 50 个，请在侧边栏 **Tools** 中只勾选核心子集（例如 `browser_navigate`、`browser_snapshot`、`browser_click`、`browser_type`、`browser_console_messages`、`browser_network_requests`、`browser_resize`、`browser_take_screenshot`、`browser_close`），保持网页端模型稳定。

### 2. 可直接粘贴进 `Instructions → Custom Instructions` 的验收模板

打开右侧侧边栏 **Instructions → Custom Instructions** 并勾选启用，贴入以下内容：

```markdown
涉及网页或界面改动时，按以下交付验收流程执行：
1. 使用 playwright.browser_navigate 打开目标 URL。
2. 检查控制台错误（browser_console_messages）和失败网络请求（browser_network_requests）。
3. 使用 browser_snapshot 验证核心元素和文案，并按需要执行关键点击/输入交互。
4. 分别在桌面视口（1280x800）和窄屏视口（390x844）调用 browser_resize + browser_take_screenshot 截图，结合回传图片检查视觉布局与对齐。
5. 测试完成后调用 browser_close 释放浏览器。
6. 最终交付时必须交代：测试 URL、视口、控制台错误数、核心交互结果、截图路径及未覆盖项。未完成测试与截图前不得宣称验收完成。
```

---

## 六、常见问题排查

### 1. 侧边栏显示 `Connected`，但输入框旁没有 `MCP` 按钮
- 先按 `Ctrl+F5` 硬刷新当前页面。
- 打开 F12 控制台，若出现 `Could not find insertion point after 15 attempts`，说明 Google 更新了企业版前端类名，请在 DevTools 查看器中检查输入框所在的底部容器是否仍为 `.composer-bottom-row` 与 `.composer-menu-wrapper`，并欢迎提 Issue 贴出输入框外部 HTML。

### 2. 点了 `Run` 有结果，但 Gemini 说“没收到返回结果”
- 手动模式下点 `Run` 只会在本机执行并把结果显示在卡片上，**不会**自动发送给模型。
- 点击卡片左下角 **Insert** 将 `<function_result>` 填进输入框后再发送，或者点 **Copy** 手动粘贴发送。
- 若希望自动回填和发送，请在 **MCP** 菜单中同时开启 **Auto-Insert** 和 **Auto-Submit**。

### 3. 开启 Auto-Insert 后，发送按钮没有变亮或 Auto-Submit 没触发
- 企业版基于 Angular / Material，`contenteditable` 文本写入后若未能触发变更检测，可先手动点一下输入框或按一下空格确认。
- 如果仍无法触发，欢迎在 Issue 中附上 F12 控制台日志与发送按钮的实时 HTML 属性（尤其是 `disabled`、`aria-disabled`、`aria-busy`）。

### 4. 模型没有按工具格式输出 / 忘了格式
- 新开对话后必须**重新插入一次 MCP Instructions**。
- 在侧边栏 **Tools** 中只启用当前任务需要的工具，减少干扰。
- 使用推理能力更强的模型，并在提示中明确点出工具名。

### 5. 代理端口或连接失败
- 确认代理终端窗口仍在运行，关闭终端或重启电脑后需重新运行 `start-proxy.ps1`。
- 检查 `3006` 端口是否被占用；若冲突可改用 `--port 3007` 并在侧边栏同步修改地址。
- 检查 Windows `config.json` 中反斜杠是否已双写转义（`\\`）。

---

## 七、从源码自行构建

如果你想自己修改选择器或定制功能：

### 环境要求
- Node.js 22.12+
- pnpm 9.15.1+（建议通过 `corepack enable` 或全局安装）

### 构建步骤

```bash
git clone https://github.com/Micah123321/MCP-SuperAssistant-Enterprise.git
cd MCP-SuperAssistant-Enterprise

# 复制环境变量模板（保持 Telemetry 为空即默认关闭遥测）
cp .example.env .env
# 把 .env 中 CLI_CEB_DEV=true 改为 CLI_CEB_DEV=false

# 安装依赖
pnpm install --ignore-scripts

# 构建 Chrome 扩展（产物在 dist/）
pnpm base-build

# 可选：内容脚本类型检查
pnpm --filter @extension/content-script type-check
```

> **Windows 提示**：若 `dist/manifest.json` 中仍存在 `browser_specific_settings` 字段，或提示缺少 `icon-16.png`，可手动删除 `browser_specific_settings` 并将 `icon-34.png` 复制为 `icon-16.png`（注意保存 `manifest.json` 为 **无 BOM 的 UTF-8**）。

构建完成后，在 Chrome `chrome://extensions/` 中加载 `dist/` 目录即可。

---

## 八、已知局限与验证状态

- **已验证**：
  - `pnpm base-build` 13/13 构建任务通过；
  - `pnpm --filter @extension/content-script type-check` 通过；
  - 产物已确认包含全部企业版选择器、`cid/` 路由匹配与 `autoInsert` 修复逻辑，且不含 PostHog 遥测密钥；
  - `manifest.json` 已移除 Firefox 专有 `browser_specific_settings`、补齐 `icon-16.png`、去除 UTF-8 BOM；
  - 已与 `mcp-superassistant-proxy@0.1.9` + `desktop-commander@0.3.7` 实测 SSE 握手与 25 个工具枚举通过。
- **待更多用户实测**：
  - 企业版 Angular 输入框在 `insertText` 写入后发送按钮就绪状态与多轮连续 `Auto-Submit` 的稳定性；
  - `enterprise.gemini.google.com` 的 `Auto-Execute` 与文件附件拖拽在不同账号/语言下的表现；
  - 如 Google 更新 `GeminiEnterpriseGeminiUi` 前端 DOM，可能需要同步更新选择器。

---

## 九、致谢与协议

- 上游项目：[srbhptl39/MCP-SuperAssistant](https://github.com/srbhptl39/MCP-SuperAssistant)（MIT License，Copyright (c) 2025 Saurabh Patel）
- 本仓库延续使用 **MIT License**。
