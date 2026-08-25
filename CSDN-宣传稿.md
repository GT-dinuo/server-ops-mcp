# 我让 AI 直接 SSH 上服务器帮我运维：开源了一个通用服务器运维 MCP

> **标题备选**（发布时选一个）：
> 1. 我让 AI 直接 SSH 上服务器帮我运维：开源了一个通用服务器运维 MCP
> 2. 开源｜server-ops-mcp：让 AI 帮你管服务器，日志排查 / Nginx / 证书 / 资源监控全包
> 3. 把查日志、改 Nginx、续证书交给 AI：我开源了一个 MCP Server，一条 npx 命令就能用
>
> **建议标签**：MCP、Claude、AI Agent、运维、服务器、Node.js、开源
>
> **配图建议**（CSDN 需要手动上传图片，文中 [图X] 处插入）：
> - [图1] Claude Code 里实际调用工具的截图（对话过程）
> - [图2] GitHub 仓库首页截图
> - [图3] 二次确认的交互截图（安全卖点）

---

## 一、先说痛点

如果你也维护着自己的服务器，下面这些场景一定不陌生：

- 网站挂了，先 SSH 上服务器，`tail -f` 翻半天日志找报错；
- 想看看服务器负载，`top`、`df -h`、`free -m` 挨个敲一遍；
- 改个 Nginx 配置，改完 `nginx -t` 再 reload，生怕手抖写错把站点搞挂；
- SSL 证书快到期了，又得登上去跑 certbot；
- 想在代码里找个调用，`grep -rn` 半天，输出刷了好几屏。

这些事不难，但**琐碎、重复、打断思路**。

现在大家都在用 Claude Code、Cursor 这类 AI 编程工具，我就琢磨：**能不能让 AI 直接连上服务器，把这些运维活儿干了？** 我只管用自然语言下命令：

> "帮我看看服务器内存为什么满了"
> "把 xxx 项目的 Nginx 配置加上 HTTP2，改完测试没问题再重载"

于是有了这个项目：**server-ops-mcp**，一个通用的服务器运维 MCP Server。已开源，MIT 协议。

- GitHub：https://github.com/GT-dinuo/server-ops-mcp
- npm：https://www.npmjs.com/package/server-ops-mcp
- 已上架**官方 MCP Registry**：`io.github.GT-dinuo/server-ops-mcp`

[图1]

## 二、30 秒了解 MCP

MCP（Model Context Protocol）是 Anthropic 推出的开放协议，作用一句话概括：**让 AI 工具能够安全地调用外部工具和数据源**。

你可以把它理解成"AI 的 USB 接口"——Claude Code、Cursor 等客户端通过 MCP 协议接入各种 Server，就能获得操作外部系统的能力。我的 server-ops-mcp 就是这样一个 Server，把"服务器运维能力"插到 AI 上。

## 三、它能干什么

一共 **23 个工具**，覆盖日常运维的主要场景：

| 分类 | 能力 |
|------|------|
| 🔍 日志排查 | 列出 / 读取 / 搜索项目日志，支持多日志通道，支持系统日志 |
| 📊 资源监控 | CPU / 内存 / 磁盘 / 负载 / 进程 / 服务状态，内存和磁盘占用分析 |
| 📁 代码操作 | 文件读写、局部修改、删除、全局搜索，**限制在项目根目录内** |
| 🌐 Nginx / 证书 | 配置测试与读取、安全重载、certbot 证书安装与续期 |
| 🔒 安全控制 | 写操作二次确认、命令白名单、路径穿越防护、敏感信息自动脱敏 |

支持两种工作模式：

- **本地模式**：AI 操作本机项目；
- **远程模式**：通过 SSH 操作远程服务器（密钥 / 密码都支持）。

也就是说，你在自己电脑上对 AI 说一句"帮我看看线上 error 日志"，它就通过 SSH 到线上服务器把日志捞回来分析。

## 四、重点说说安全（让 AI 操作服务器，最怕的就是这个）

把服务器权限交给 AI，我自己第一反应也是：**它要是给我执行个 `rm -rf` 怎么办？** 所以安全机制是这个项目的核心设计，一共四层：

**1. 只读和写操作严格分离**

查日志、看监控这类只读工具直接执行；而文件写入 / 删除、命令执行、Nginx 重载、证书安装等操作，**必须二次确认**——工具会先返回将要执行的内容，AI 展示给你，你回复"确认"后才真正执行：

```
你：帮我把 nginx 重载一下
AI：即将执行：nginx -s reload，是否确认？
你：确认
AI：（执行完成）
```

[图3]

**2. 命令白名单**

`command_exec` 不是什么命令都能跑，只有白名单内的命令可以执行，`rm -rf`、`sudo`、管道接 shell 这类危险操作直接拒绝。

**3. 路径穿越防护**

所有文件操作被限制在你配置的项目根目录内，`../../etc/passwd` 这种路径直接拦截。

**4. 敏感信息自动脱敏**

读取 `.env`、日志等内容时，密码、Token 等敏感信息自动打码，不会原样送进 AI 的上下文。

**额外建议**：给 AI 配一个权限收敛的专用账号（比如只读），SSH 私钥权限设 600。纵深防御，永远不嫌多。

## 五、上手有多快

前提：Node.js 18+。**不用克隆代码、不用编译**，npm 包已发布，`npx` 直接用。

在你要用 AI 的项目里，创建 `.mcp.json`：

```json
{
  "mcpServers": {
    "myproject-server": {
      "command": "npx",
      "args": ["-y", "server-ops-mcp"],
      "env": {
        "OPS_PROJECT_ROOT": "/www/wwwroot/your-project",
        "OPS_SSH_HOST": "<服务器IP或域名>",
        "OPS_SSH_PORT": "22",
        "OPS_SSH_USER": "ubuntu",
        "OPS_SSH_KEY": "~/.ssh/id_rsa"
      }
    }
  }
}
```

- 只填 `OPS_PROJECT_ROOT` = 本地模式；
- 补上 `OPS_SSH_*` = 远程 SSH 模式；
- 密码登录就把 `OPS_SSH_KEY` 换成 `OPS_SSH_PASSWORD`。

保存后重启 AI 客户端，完事。可以为不同项目 / 不同服务器各配一个 Server，互不干扰。

然后直接用大白话下命令就行：

```
帮我看看服务器的 CPU、内存和磁盘占用情况
最近一小时 error 级别的日志有哪些？
搜索代码里所有调用 sendSms 的地方
读一下 Nginx 配置，检查有没有问题
审计一下项目配置，有没有泄露的密钥
```

[图2]

## 六、进阶：自定义配置

默认配置开箱即用，也支持自定义：下载仓库里的 `config.example.json` 另存为 `config.json`，改完后用环境变量 `OPS_CONFIG_PATH` 指向它，可以调整：

- `logChannels`：日志通道名 → 日志目录映射（适配任意框架的日志结构）
- `commandWhitelist`：自定义命令白名单（哪些直接执行、哪些需要确认）
- `maxReadLines` / `maxReadBytes`：单次读取上限

项目本身不绑定任何框架，日志通道完全可配，ThinkPHP、Laravel、Spring、Django、Node 项目都能用。

## 七、目前的收录情况

发布一周内的进展，也算给想用的朋友一点信心：

- ✅ npm 官方仓库：`npm install -g server-ops-mcp` 或 `npx -y server-ops-mcp`
- ✅ **官方 MCP Registry** 已收录（`io.github.GT-dinuo/server-ops-mcp`）
- ✅ Glama（MCP 导航站）已自动收录
- ⏳ awesome-mcp-servers 精选清单 PR 审核中

## 八、写在最后

这个项目解决的是我自己的真实痛点，代码全部开源（MIT），文档中英双语。

如果你觉得有用，**欢迎 Star** 支持一下，这是对我最大的鼓励：

👉 https://github.com/GT-dinuo/server-ops-mcp

也欢迎：

- **提 Issue**：bug 反馈、功能建议
- **提 PR**：新的运维工具、更多日志通道适配、文档改进
- **转发**：给同样被服务器运维折磨的朋友

让 AI 干运维，把人解放出来干点有意思的事。🍻
