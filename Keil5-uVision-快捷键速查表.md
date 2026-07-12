# Keil uVision5 常用快捷键速查表

> 基于 Keil uVision5 默认快捷键（从 UV4.exe 逆向提取）。
>
> 🛠 自定义快捷键：菜单 **Edit → Configuration → Shortcut Keys** 或点击工具栏的 **☰ → Configuration → Shortcut Keys**。

---

## ▶️ 调试控制

| 快捷键 | 功能 |
|:------|:-----|
| **`Ctrl + F5`** | 启动/停止调试会话（Start/Stop Debug Session） |
| **`F5`** | 运行（Run） |
| **`F10`** | 单步跳过（Step Over） |
| **`F11`** | 单步进入（Step Into） |
| **`Ctrl + F10`** | 运行到光标行（Run to Cursor Line） |
| **`Ctrl + F11`** | 跳出函数（Step Out） |
| **`Esc`** | 停止运行（Stop） |

## 🛠 构建与项目

| 快捷键 | 功能 |
|:------|:-----|
| **`F7`** | 构建目标（Build Target） |
| **`Ctrl + F7`** | 翻译当前文件（Translate File） |
| **`Alt + F7`** | 目标选项（Options for Target） |

## 🔍 文件与编辑

| 快捷键 | 功能 |
|:------|:-----|
| **`Ctrl + N`** | 新建文件（New） |
| **`Ctrl + O`** | 打开文件（Open） |
| **`Ctrl + S`** | 保存（Save） |
| **`Ctrl + P`** | 打印（Print） |
| **`Ctrl + Z`** | 撤销（Undo） |
| **`Ctrl + Shift + Z`** | 重做（Redo） |
| **`Ctrl + X`** | 剪切（Cut） |
| **`Ctrl + C`** | 复制（Copy） |
| **`Ctrl + V`** | 粘贴（Paste） |
| **`Ctrl + A`** | 全选（Select All） |
| **`Delete`** | 删除（Delete） |

## 🔎 搜索与导航

| 快捷键 | 功能 |
|:------|:-----|
| **`Ctrl + F`** | 查找（Find） |
| **`Ctrl + H`** | 替换（Replace） |
| **`Ctrl + I`** | 增量查找（Incremental Find） |
| **`Ctrl + G`** | 跳转到行（Go To Line） |
| **`Ctrl + Shift + E`** | 选中匹配括号间文本 / 跳到匹配括号 |

## ✨ 智能提示（代码补全）

| 快捷键 | 功能 |
|:------|:-----|
| **`Ctrl + Space`** | 触发代码补全列表（Text Completion） |
| 自动弹出 | 输入时自动显示结构体/类成员列表 |
| 自动弹出 | 输入时自动显示函数参数提示 |

Keil 的智能提示基于 **Browse Information**（浏览信息），需要先编译生成符号数据库：

```
开启方法：
Project → Options for Target → Output → Browse Information ✅（打勾）
```

首次使用前需要 **Build（F7）** 一次，生成符号信息后补全才会生效。

### 配置智能提示行为

```
Edit → Configuration → Text Completion
```

可配置项：

| 选项 | 说明 |
|:----|:------|
| **Dynamic Syntax Checking** | 动态语法检查（输入时实时标红错误） |
| **Text Completion** | 启用代码补全 |
| **Struct / Class Members** | 补全结构体/类成员 |
| **Symbols after** | 输入多少个字符后触发补全（默认 3 个） |
| **Insert spaces for tabs** | 补全时用空格代替 Tab |

> [!TIP] 💡 智能提示不工作？
>
> 1. **`Project → Options → Output`** 确认勾选了 **Browse Information**
> 2. **Build（F7）** 整个项目，让 Keil 扫描符号
> 3. 还是不行？**`Project → Rebuild All Target Files`** 重建所有
> 4. 极少数情况下，删掉项目目录下的 `*.bak` 和 `*.dep` 文件重试

### 📄 Text Templates（代码模板）

Keil 还支持文本模板，快速插入常用代码段：

```
Edit → Insert Template
Edit → Configure Templates...（管理模板列表）
```

模板文件是 `.ini` 格式，存放在 Keil 安装目录下，也可以自己写。

## 📑 书签

| 快捷键 | 功能 |
|:------|:-----|
| **`Ctrl + F2`** | 插入/移除书签（Insert/Remove Bookmark） |
| **`F2`** | 跳转到下一个书签（Go to Next Bookmark） |
| **`Shift + F2`** | 跳转到上一个书签（Go to Previous Bookmark） |

## 🪟 窗口与视图

| 快捷键 | 功能 |
|:------|:-----|
| **`Ctrl + M`** | 项目管理窗口（Active Objects / Project Manager） |
| **`Ctrl + E`** | 切换单页/双页显示（Toggle One/Two Pages） |
| **`Ctrl + B`** | 置底（Send to Back，OLE 对象） |

## 📐 光标与文件内导航

这些是标准的 Windows 编辑快捷键，在 Keil 编辑器中同样有效：

| 快捷键 | 功能 |
|:------|:------|
| **`Ctrl + Home`** | 跳到文件开头 |
| **`Ctrl + End`** | 跳到文件末尾 |
| **`Ctrl + ←/→`** | 按单词移动光标 |
| **`Ctrl + Shift + ←/→`** | 按单词选中 |
| **`Home`** | 跳到行首 |
| **`End`** | 跳到行尾 |

## 📑 切换页面（多文件）

Keil 使用 MDI（多文档界面），以下为标准操作：

| 快捷键 | 功能 |
|:------|:------|
| **`Ctrl + Tab`** | 切换到下一个文件 |
| **`Ctrl + Shift + Tab`** | 切换到上一个文件 |
| 点击文件标签 | 直接切换（鼠标） |

## 📂 展开 & 折叠代码（大纲）

| 功能 | 菜单路径 | 默认快捷键 |
|:----|:---------|:---------:|
| 折叠当前代码块 | Edit → Outlining → **Collapse Current Block** | ❌ 无 |
| 折叠所有定义 | Edit → Outlining → **Collapse All Definitions** | ❌ 无 |
| 展开所有 | Edit → Outlining → **Expand All** | ❌ 无 |
| 折叠所有 | Edit → Outlining → **Collapse All** | ❌ 无 |

> Keil 的展开/折叠**默认没有分配快捷键**，建议手动设置：
> ```
> Edit → Configuration → Shortcut Keys
> → 搜索 "Collapse" / "Expand"
> → 点 Create → 按想要的组合键 → OK
> ```
> 推荐：`Ctrl+Shift+-`（折叠）、`Ctrl+Shift+=`（展开）

## 🧭 目录大纲 & 导航

| 功能 | 菜单路径 | 说明 |
|:----|:---------|:----|
| 查看函数/符号列表 | **View → Symbols Window** | 显示当前文件的所有函数和全局符号 |
| 跳转到函数 | 编辑器顶部的 **函数下拉框** | 点击下拉直接选函数 |
| 跳转到匹配括号 | **`Ctrl + E`** → Go To Matching Brace | 在括号上按即可跳到配对的括号 |
| 向后导航 | View → **Navigate Backwards** | 回到上一个编辑位置 |
| 向前导航 | View → **Navigate Forwards** | 前进到下一个位置 |

> [!TIP] 💡 目录大纲快速用法
> 
> Keil 没有 CLion 那种 `Ctrl+F12` 弹窗大纲，但有两个替代方案：
> 1. **View → Symbols Window** 打开符号窗口，双击函数名跳转
> 2. **编辑器顶部的函数下拉框**（显示当前函数名），点开选其他函数
> 3. 如果 Symbols Window 没内容 → **`Project → Options → Output`** 勾选 **Browse Information** → 重新 Build

---

> [!NOTE] 📝 自定义快捷键方法
>
> Keil5 支持自定义快捷键，路径：
>
> ```
> Edit → Configuration → Shortcut Keys
> ```
>
> 在弹出的 **Shortcut Keys** 对话框中，选择命令 → 点击 **Create** 或 **Edit** → 按下你想要的组合键 → **OK**。

> [!TIP] 💡 调试最常用
>
> 调试时记住这 4 个就够用：**`F5`**（运行）、**`F10`**（跳过）、**`F11`**（进入）、**`Ctrl+F5`**（调试开关）。
