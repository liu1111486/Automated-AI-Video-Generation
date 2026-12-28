# myaitts.com 克隆声音库配音操作指南

本文件定义如何通过浏览器自动化在 myaitts.com 用"音乐盒"克隆声音把英文脚本合成语音并下载。

## 前置条件

- **浏览器工具：ego-browser（用户环境自带，用户指定优先）**。用法见下方"ego-browser 用法"。
  - 备选：若 ego 不可用，可用 `agent-browser` CLI（`npm install -g agent-browser && agent-browser install`）。
- 用户提供的登录凭据：账号 + 密码。**凭据仅在运行时使用，不写入任何文件。**
- 已备好"英文纯口播稿"（Step 5 产出，不带中文对照）。

## ego-browser 用法（关键）

ego-browser 不是 Playwright，有自己的小 API。用 `ego-browser nodejs <<'EOF' ... EOF`（Git Bash）跑脚本；脚本内用绝对路径。

常用 API：
- `createTaskSpace(name)` / `useTaskSpace(name)` / `takeOverTaskSpace(name)` — 创建/继续/接管任务空间。
- `const page = task.page("p1")` — 取页面标签。
- `await page.goto(url)` — 导航（自带 load 等待，不用额外 wait）。
- `console.log(await page.snapshot({ scope: "full_page" }))` — 抓页面结构（含 `@ref` 编号）。
- `await page.fill("@ref", "text")` / `await page.click("@ref")` — 按快照 ref 填值/点击。
- `await page.waitForSelector("loc=role:button[name='下载音频']", { state: "visible" })` — 等待条件。
- `await page.screenshot({ path: "/absolute/path.png" })` — 截图（DOM 不足时用）。
- `await task.finish({ keep: [] })` — 任务完成时必须调用（新开一轮）。

目标完成后用 `task.finish({ keep: [] })` 收尾；用户接管时为硬停止点，须等用户说继续后用 `takeOverTaskSpace` 接管。

## 操作流程

### 1. 打开并登录
```bash
ego-browser nodejs <<'EOF'
const task = await createTaskSpace("myaitts 配音");
const page = task.page("p1");
await page.goto("https://new.myaitts.com/");
console.log(await page.snapshot({ scope: "full_page" }));
EOF
```
若出现登录页（"欢迎回来"），从快照找到"用户名或邮箱""密码"输入框与"登录"按钮，用用户提供的凭据填入并登录。登录态在同一任务空间内保持。
登录后依次关掉可能出现的弹窗（如"Eleven v4 已上线""免费试用"）。

### 2. 进入 Text to Speech 页面
从侧边栏"配音 / 文本配音"进入（登录后通常已在 Text to Speech 页）。页面结构：
- 左侧大文本框（contenteditable）：粘贴要转换的文字。
- 右侧「参数设置」面板：声音选择框、模型、语速、稳定性、相似度、风格、音频格式。
- 底部："插入停顿 / 段落停顿 / 生成音频"按钮。

### 3. 选择"音乐盒"克隆声音（关键四步，对应截图）
1. 点击右侧声音选择框（默认"Adam"）——截图1红框。
2. 进入"搜索声音"页后，点击右上角 **"克隆声音库"** 标签——截图2红框（不是"添加声音"）。
3. 在克隆声音库列表中，找到并选中 **"音乐盒"**——截图3红框。列表里还有"女-英语-第一人称（唱片机）""男性英语""西班牙语-2""Tiktok"等，务必选"音乐盒"。
4. 选中后可能弹"克隆声音字符扣减倍率调整"提示，关闭它；返回后确认声音框显示"音乐盒"。

### 4. 粘贴英文稿并填参数（不点生成）
- 把"英文纯口播稿"粘贴进左侧文本框（截图4红框）——**不要混入中文**。
- 右侧「参数设置」固定填以下值（用户指定，**每次都要填满，不可用默认值直接生成**）：
  - 模型：Eleven Multilingual v2
  - **语速：1.05**
  - **稳定性：30%**
  - **相似度：70%**
  - **风格：70%**
  - 音频格式：MP3 128 kbps
- 填完参数后**不要直接点「生成音频」**。先截图核对文本框内容与四项参数值，然后**暂停并向用户确认「参数已填好，是否生成？」**，等用户明确同意后再点「生成音频」。

### 5. 下载音频
- 生成完成后出现播放器与"下载音频"按钮。
- 点击下载，默认落到 `C:/Users/Administrator/Downloads/audio_<时间戳>.mp3`。
- 移动到工作区并改名，如 `D:/workbuddy/output/<产品名>_musicbox_EN.mp3`。
- 用 `task.finish({ keep: [] })` 收尾（ego）或 `agent-browser close`（备选）。
- 验证 MP3（ID3 头、文件大小、时长），向用户报告路径并用 present_files 呈现。

## 常见问题

- **选错声音**：若生成的是 Adam 或"女-英语-第一人称"，说明第 3 步没切到"克隆声音库"或没选中"音乐盒"，重走第 3 步。
- **中文混入**：myaitts 对中英混读效果差，粘贴前确认文本框里只有英文。
- **代理导致页面丢失**：agent-browser 下 `wait --load networkidle` 可能触发代理重启使页面变 about:blank；用短 sleep + 直接 snapshot 代替。ego-browser 的 `goto()` 自带 load 等待无此问题。
- **字符超限**：检查剩余字符数，必要时分段生成后拼接。
- **用户接管**：ego 任务中若用户接管页面，停止操作，等用户说继续后用 `takeOverTaskSpace` 接管。

## 截图参考
用户提供的四张操作截图路径（本任务内）：
- clipboard-2026-12-21T11-15-46-026Z-24f063c7.png — 声音选择框（Adam）
- clipboard-2026-12-21T11-15-46-028Z-e0259b89.png — 克隆声音库标签
- clipboard-2026-12-21T11-15-46-030Z-f7dd93bc.png — 音乐盒声音项
- clipboard-2026-12-21T11-15-46-031Z-662f7d90.png — 文本粘贴框
