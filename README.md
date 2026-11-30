# AI 传记记者 · 人生故事记录舱

**v1.0.0** · 单文件 AI 采访与传记写作工具。

1. 下载并解压 Release 附件 `ai-biography-reporter-v1.0.0.zip`，双击 `index.html`。
2. 点击「配置 AI」，填写支持 OpenAI Chat Completions 的 API Base URL、模型和 API Key。无需鉴权的本地 API 可以留空密钥。
3. 按欢迎卡选择采访风格和传记文风，输入想聊的经历。随时查看大纲，或生成、复制及导出传记正文。

页面首次打开时直接显示欢迎卡，不调用 AI。配置保存在当前浏览器的 `localStorage`，采访和成稿保留在当前页面。刷新或关闭前，可用「导出 .md」保存正文。

接口需支持浏览器跨域请求和 `POST {API_BASE}/chat/completions`。发送后，页面把采访对话直接交给用户配置的接口处理。
