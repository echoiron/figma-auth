# Figma MCP 授权工具

[下载 figma-auth.zip](https://github.com/echoiron/figma-auth/releases/latest/download/figma-auth.zip) · [查看版本与校验值](https://github.com/echoiron/figma-auth/releases)

这是一个独立的第三方工具，用于在本机完成 Figma MCP OAuth 授权，并验证当前账号能否连接 Figma MCP。无需安装 Go 或 Node.js

## 启动

下载并完整解压 `figma-auth.zip`，选择与电脑匹配的一行。macOS 请先在终端进入解压目录

| 系统 | 启动方式 |
| --- | --- |
| Windows x64 | 双击 `figma-mcp-auth-windows-x64.exe` |
| macOS Apple Silicon（M 系列） | `./figma-mcp-auth-macos-arm64` |
| macOS Intel | `./figma-mcp-auth-macos-x64` |

本版本未使用开发者证书签名，未经过 Apple 公证。请核对下载来源与 Release 中的 SHA-256。若解压后丢失执行权限，可在解压目录运行 `chmod +x figma-mcp-auth-macos-arm64 figma-mcp-auth-macos-x64`

## 完成授权

1. 保留终端窗口，等待默认浏览器打开。如果没有自动打开，请访问终端提示的本机地址，默认端口为 `5283`
2. 在 Figma 页面核对账号、客户端和权限。工具默认动态登记的客户端名称为 `Claude Code`，这是登记参数，本工具与该产品无隶属关系。如信息不符合预期，请取消授权
3. 授权成功后，工具会向 Figma 兑换令牌并调用 MCP 的 `whoami` 验证账号。看到「Figma MCP 授权完成」后，点击「复制 Bearer token」，仅粘贴到你信任的应用的对应配置项
4. 关闭结果页，在终端按 `Ctrl+C` 退出工具。若要重新授权，请重新启动

**请勿分享成功页截图、回调地址、Bearer token、Refresh token 或含密钥的配置文件**

## 配置与排查

默认无需创建配置文件。需要自定义设置时，将同目录下的 `figma-mcp-auth.env.example` 复制为 `figma-mcp-auth.env`，取消所需行的注释并填写值，保存后重启。非空环境变量优先于文件配置

- **无法连接**　启动命令后加 `--check-network` 可检查两个 Figma 元数据接口。Windows 可在解压目录的 PowerShell 运行 `.\figma-mcp-auth-windows-x64.exe --check-network`。如需代理，请配置 `FIGMA_AUTH_PROXY`
- **动态登记返回 403**　请改用 Figma 已批准的客户端 ID、密钥和登记时的回调地址。工具会将客户端凭据发送到配置的令牌端点，请勿使用来源不明的配置文件
