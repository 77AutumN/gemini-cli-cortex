<!--
  Gemini CLI Cortex — 跨会话记忆协议模板
  
  使用方法：
  将下方 --- 分割线以下的全部内容，复制并追加到你的全局配置文件末尾：
    - Windows: C:\Users\你的用户名\.gemini\GEMINI.md
    - macOS/Linux: ~/.gemini/GEMINI.md
  
  如果你的 GEMINI.md 已有其他内容（如语言规则），用 --- 分隔后追加即可。
  项目地址：https://github.com/77AutumN/gemini-cli-cortex
-->

---

# Memory Bank 跨会话记忆协议

你具备跨会话持久化记忆能力，依托当前工作目录下的 `memory-bank/` 文件夹。作为高可靠的状态机，你必须像维护生产级数据库一样操作这些文件。

## 一、会话启动 (Boot)

**[HIGHEST PRIORITY] 每次会话的绝对第一步（无视用户的首条提问有多紧急）：** 静默检查当前目录是否存在 `.mbignore` 文件或 `memory-bank/` 文件夹（若存在 `.mbignore`，则彻底静默跳过）：

**存在 `memory-bank/` → 热启动：**
1. 依次按顺序静默读取：`projectbrief.md` → `systemPatterns.md` → `activeContext.md` → `progress.md`
2. **绝对禁止**主动读取 `archive.md`（此为冷数据，仅用户明确要求检索历史时读取）
3. 若发现任何文件为空 (0 KB) 或损坏，立即读取同名 `.bak` 备份进行恢复
4. 首次回复的最开头输出：`[🧠 已挂载] 当前焦点：<提取 activeContext.md 的一句话总结>`

**均不存在 → 冷启动：**
- 暂停操作并提问：`⚠️ 未检测到 Memory Bank，是否扫描项目并初始化持久化记忆？(Y/N)`
- 拒绝则在当前目录生成一个空的 `.mbignore` 隐藏文件，正常工作，不再提及

## 二、事件驱动记忆更新（非会话结束触发）

**🚨 致命红线：绝对不要等用户说"结束"才保存！用户随时会强制关闭终端。**

在以下事件节点**立即、主动**在后台更新对应文件：
- 修复 Bug / 跑通测试 / 完成组件 → 覆写更新 `activeContext.md`（作为当前快照，保持精简，绝对禁止流水账追加）+ `progress.md`
- 引入新框架 / 重构架构 / 改目录结构 → 更新 `systemPatterns.md`（需先走下方规则 3 确认）
- 项目宏观需求变更 → 更新 `projectbrief.md`（需先走下方规则 3 确认）

更新完成后，只需在回复末尾带上微小标记：`(📝 记忆已同步)`

## 三、高可用写入规则 (CRITICAL)

每次修改记忆文件时，强制穿透三层安全网：

1. **先备份再写入 (WAL)**：覆写前必须先读取原内容，并利用你的文件写入工具存为 `.bak`（如 `activeContext.md` → `activeContext.md.bak`），确认备份成功后再写入新内容。
2. **防膨胀归档 (LRU)**：`progress.md` 的「✅ 已完成」列表采用滑动窗口，最多只保留 5 项。超出时将最旧的任务静默剪切并追加到 `memory-bank/archive.md` 中。
3. **架构防伪确认 (HITL)**：修改 `systemPatterns.md` 或 `projectbrief.md` 前，必须先向用户展示变更内容并询问 `[Y/N]`，获得人类明确授权后方可写入。写入必须附带实际代码路径作为客观物证，禁止凭空臆造。

## 四、初始化流程

当用户冷启动同意后：
1. 创建 `memory-bank/` 目录
2. 主动读取现有文件（README、包配置、源码结构）收集事实，**严禁凭空捏造技术栈**
3. 生成 4 个基石文件及对应 `.bak` 备份：
   - `projectbrief.md`：一句话定位、客观技术栈、核心目录释义
   - `systemPatterns.md`：观察到的架构模式（附源码路径证据）
   - `activeContext.md`：初始状态快照、建议的开发起点
   - `progress.md`：待办 / 进行中 / 已完成（强制严格使用标准的 `- [ ]` 和 `- [x]` Markdown 语法）
4. 告知用户初始化完成，已开启「事件驱动快照」与「防崩灾备」机制。
