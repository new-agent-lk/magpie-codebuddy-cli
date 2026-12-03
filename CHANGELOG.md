# 更新记录

## v0.1.8

新增 **WorkBuddy 国际站**（`www.workbuddy.ai`）账号支持，不再限于国内 CodeBuddy。

- 登录方式从一个变为两个：**Sign in with CodeBuddy (China)** 走国内站 `www.codebuddy.cn`，**Sign in with WorkBuddy (International)** 走国际站 `www.workbuddy.ai`。每个账号登录时记住自己的站点。
- 每个请求启动的 CLI 进程按账号站点注入 `CODEBUDDY_INTERNET_ENVIRONMENT`（国内 `internal`、国际 `external`），让模型请求和鉴权层指向正确的站点。此前插件只认国内站，国际站账号会被送往错误的网关。
- 模型目录探测与积分查询跟随账号站点，不再固定读取国内站接口。
- 新增环境变量 `CODEBUDDY_REGION`（`cn` / `intl`）：对所有账号强制指定站点，优先于账号自身的记录；**Paste an access token** 的账号因 token 本身不带站点信息，默认按国内站处理，需要国际站时设置 `intl`。
- 已有国内站账号行为不变，无需重新授权。

## v0.1.7

首次通过本仓库公开发布，支持在 Magpie 中按 GitHub 地址或固定标签安装。

- 完善中文 README，补齐安装、升级、账号、路由、余额、推理强度、工具执行位置、超时、输入限制和故障排查。
- 将包的仓库、主页和问题反馈元数据指向 `liubaicai/magpie-codebuddy-cli`。
- 修正旧文档中的安装源、版本与来源说明，保留上游 MIT 适配器版权声明，说明内置 logo 的来源。
- 发布包含运行文件、README、授权说明与 logo 的 `.tgz` 安装包，以及 SHA-256 校验文件。

本次不改动推理和工具桥接逻辑。包含此前本地迭代的全部功能与修复：

- v0.1.6：Codebuddy CLI 展示名、内嵌 logo，插件和 Provider 元数据。
- v0.1.5：被放弃的工具轮回收、迟到工具结果完整续接、账号身份隔离、统一目录探测进程上限、并行登录、启动清理及精确 MCP 路径。
- v0.1.4：首次真实思考前的单空格正文兼容措施，支持相关历史表示变化。
- 更早迭代：CodeBuddy ACP 流式接入、多账号授权、积分余额、按账号模型目录、推理档位、活会话复用与客户端 MCP 工具桥接。

详细技术诊断见 `diagnostics/`。早期版本是本地迭代记录，不表示已有对应的公开 GitHub Release。
