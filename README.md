# Threadline · @grok 公开问答原型

[打开在线演示 · Live demo](https://kai-021.github.io/grok-mvp/)

The browser demo uses fictional posts and scripted replies. Live DeepSeek Q&A requires running the local Python server with your own API key. This independent prototype does not post to X.

## 直接展示

解压整个文件夹，双击 index.html。默认进入离线模式，无需安装 Python 或配置密钥。点击推荐问题即可发送，点击“查看依据”展开对应材料。切换案例或重新体验会清空当前对话。

1. 音乐节接驳车先问末班车时间，再点“地点有更新吗？”，观察候车点从北门改为南门，时间保持不变。点击英文推荐问题归纳评论。
2. 游戏测试招募先了解删档，再追问宝物是否保留。
3. 城市骑行观察先核对 60%，再点击“查看报名表并复算”，比较补充材料前后的判断。

离线模式仅使用虚构材料、关键词匹配和预设回复，不调用模型或执行真实搜索。自定义原帖和开放式问答需要联网模式。两种模式都不会向 X 发帖。

## 联网问答



需要 Python 3（只用标准库）和自己的 DeepSeek API Key（调用可能产生费用）。在本目录执行：

PowerShell 7：

```powershell
$env:DEEPSEEK_API_KEY = Read-Host 'DeepSeek API Key' -MaskInput
python server.py
```

macOS / Linux：

```bash
read -rsp 'DeepSeek API Key: ' DEEPSEEK_API_KEY; export DEEPSEEK_API_KEY
python3 server.py
```

浏览器打开 http://127.0.0.1:8765

## 使用

1. 在本地服务页面点击“联网问答”，粘贴原帖正文，可选填链接和可见评论，点“开始讨论”。
2. 首次提问以 `@grok` 开头，之后的追问可省略。

## 技术说明与 P0 范围

index.html 实现讨论界面，server.py 仅监听本机，使用 DeepSeek 提供推理服务。联网模式发送问题时会提交原帖、评论和相关上下文，可能产生费用。切回示例讨论将恢复离线模式。

网页输入 → 意图分类（解释、归纳、核查、闲聊、生成、拒绝）→ 仅核查类启用 DeepSeek 联网搜索与网页读取 → 生成回答 → 检查引用与长度 → 返回页面。

- 会话保存在内存中，带最近 10 条消息作为上下文，重启后清空。
- 现实事实核查没有引用链接时，只返回保留判断。
- 原型内部回答达到 550 字符时不展示，提示缩小问题范围。
- 拒绝类请求（私人信息、越权操作）直接返回固定回复。

## 已知限制

- 原帖和评论靠手动粘贴，不读取 X 时间线。
- 不处理图片和视频帧，不能确认画面与事件是否对应。
- 有引用链接不代表链接支持结论，需人工核对。
- 当前代码版本未做系统的模型复测，不提供准确率数字。
- 原帖和问题会发送给 DeepSeek，请勿输入私人资料。

公开发布、平台自动读取、加权长度 280 校验及举报下架属于 P1，不计入本地 MVP 验收。
