# AI 对话应用 · 单文件实现

一个人从零写完的**纯前端 AI 对话应用**，46 个迭代版本，单个 HTML 文件，零构建、零依赖、双击即开。

> 🌐 在线 Demo：https://kaslanaraidenzaychik.github.io/ai-companion/

![主界面](screenshots/02-chat.png)

## 项目概况

| | |
| --- | --- |
| 形态 | 单个 HTML 文件（约 620 KB），无框架、无构建、无 npm |
| 迭代 | 2026-06 → 2026-11，共 46 个版本 |
| 模型 | Claude、OpenAI、Google Gemini（可切换） |
| 语音 | ElevenLabs 语音合成 + 浏览器语音输入转文字 |
| 记忆 | 向量化长期记忆，语义检索召回，浏览器本地持久化 |
| 存储 | IndexedDB + localStorage，数据不出本机 |

## 功能

- **对话**：1–5 条气泡式回复，支持引用回复、删除、文件互传
- **长期记忆**：对话自动抽取事实 → embedding 向量化 → 按语义相似度召回注入上下文
- **语音通话**：TTS 播报 + 语音输入，支持音色切换
- **角色扮演**：自定义双方人设、前情提要、关系设定，支持存档续演
- **衣帽间**：给角色上传衣服图片，AI 判断穿不穿
- **日记 / 梦境 / 信件**：按日程自动生成的第一人称内容
- **共读**：导入书籍章节，AI 陪你读并回应批注
- **小游戏**：真心话大冒险、你画我猜、猜词、密室
- **动态 / 地图 / 音乐**：AI 主动发帖、标记想去的地方、一起听歌

## 截图

**首次启动 · 多 Provider Key 配置**（Key 只存本地，不上传）

![配置页](screenshots/01-setup.png)

**角色扮演设定**

![角色扮演](screenshots/03-roleplay.png)

**衣帽间**

![衣帽间](screenshots/04-wardrobe.png)

## 技术要点

**上下文预算控制**。这是整个项目里最实际的一处工程取舍：中转站 API 在 10.2k–11.6k 字符之间会不稳定报错，所以系统把发给模型的上下文总量压到 9.5k 以内。

    API_CONTEXT_TOTAL_CHAR_BUDGET = 9500      // 总量上限
    API_DYNAMIC_SYSTEM_CHAR_LIMIT = 2600      // 动态系统块上限
    API_CONTEXT_CHAR_BUDGET = 9500 - SYSTEM_PROMPT.length - 2600  // 历史消息可用额度
    API_CONTEXT_MAX_MESSAGES = 20             // 保留最近 20 条
    API_CONTEXT_MESSAGE_CHAR_LIMIT = 1600     // 单条截断

`SYSTEM_PROMPT` 走 Anthropic 的 prompt caching（`cache_control: ephemeral`），动态召回片段不进缓存、单独截断，避免每次都把长 prompt 重新计费。

**结构化输出**。所有回复强制走 JSON 数组协议，一条数组元素 = 一个气泡；文件互传用 `<<<FILE:xxx>>>` 标记块绕开 JSON 转义问题：

    [{"chinese":"第一条"},{"chinese":"第二条"}]
    <<<FILE:note.txt>>>
    文件内容
    <<<ENDFILE>>>

**记忆链路**。对话 → 抽取事实 → Gemini embedding → 存进 IndexedDB → 按 cosine 相似度召回 → 拼进动态系统块。没填 Google Key 时整条链路自动降级为纯上下文对话。

**单文件的代价与收益**。好处是分发成本为零，改一行就是一个新版本；代价是没有模块边界，620 KB 里 DOM、状态、网络、渲染全在一个作用域，所以那段时间一直靠"另存为一个新文件名"代替版本管理 —— 也是这个仓库存在 46 个版本的原因。

## 怎么运行

1. 下载 `index.html`
2. 双击用浏览器打开（推荐 Chrome / Edge）
3. 填 Key 后点「开始聊天」
   - **Anthropic**（必填）：对话
   - **ElevenLabs**（必填）：语音合成
   - **OpenAI**（可选）：语音转文字、语音通话
   - **Google AI**（可选）：长期记忆 embedding，免费额度够用

Key 只写入本机 localStorage，不经过任何服务器。

## 关于这个仓库

- 界面中的角色名 Claude 仅为**占位演示名称**，与 Anthropic 的 Claude 模型无关，本项目与 Anthropic 没有任何关联。
- 原始版本中的**角色人设 prompt 已移除**，替换为通用助手提示词。本仓库交付的是「单文件架构 + 工程实现」，不含任何角色设定文本。
- 截图中的对话内容为**演示数据**，用于展示界面。
- 各版本中的 API Key 已替换为占位符 `YOUR_API_KEY_HERE`，自建代理地址已替换为 `your-proxy.example.com`。
- 版本时间线见 [迭代日志.md](迭代日志.md)。

## License

MIT