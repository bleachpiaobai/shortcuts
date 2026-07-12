# CLion 常用快捷键速查表

> 只收录高频、提速明显的快捷键。基于 CLion 默认 keymap（Windows/Linux）。

---

## 🔍 全局搜索

| 快捷键 | 功能 |
|---|---|
| **双击 Shift** | Search Everywhere（搜万物） |
| `Ctrl + Shift + A` | Find Action（搜所有 IDE 命令） |
| `Ctrl + Shift + F` | Find in Files（全局搜索文本） |
| `Ctrl + Shift + R` | Replace in Files（全局替换文本） |

## 📁 文件与导航

| 快捷键 | 功能 |
|---|---|
| `Ctrl + Shift + N` | Go to File（找文件） |
| `Ctrl + N` | Go to Class（找类） |
| `Ctrl + Shift + Alt + N` | Go to Symbol（找函数/变量） |
| `Ctrl + E` | Recent Files（最近文件） |
| `Ctrl + Tab` | 切换文件（按住 Ctrl 持续选） |
| `Ctrl + G` | Go to Line:Column（跳行） |
| `Alt + Home` | 聚焦导航栏（纯键盘找文件） |

## 🧭 代码导航

| 快捷键 | 功能 |
|---|---|
| `Ctrl + B` / `Ctrl + Click` | Go to Declaration / Definition |
| `Ctrl + Alt + B` | Go to Implementation(s) |
| `Ctrl + U` | Go to Super Method |
| `Alt + F7` | Find Usages（查找引用） |
| `Ctrl + F12` | File Structure 弹窗（目录大纲） |
| `Ctrl + Alt + ←/→` | 前后导航位置 |
| `Ctrl + Shift + Backspace` | 跳转到上一个编辑位置 |
| `F2` / `Shift + F2` | 下一个 / 上一个错误 |

## 📐 文件头尾 & 展开折叠

| 快捷键 | 功能 |
|---|---|
| `Ctrl + Home` | 跳到文件开头 |
| `Ctrl + End` | 跳到文件末尾 |
| `Ctrl + NumPad+` / `Ctrl + =` | 展开当前代码块 |
| `Ctrl + NumPad-` / `Ctrl + -` | 折叠当前代码块 |
| `Ctrl + Shift + NumPad+` / `Ctrl + Shift + =` | 全部展开 |
| `Ctrl + Shift + NumPad-` / `Ctrl + Shift + -` | 全部折叠 |

## ✏️ 编辑

| 快捷键 | 功能 |
|---|---|
| `Ctrl + W` / `Ctrl + Shift + W` | 扩选 / 缩选 |
| `Ctrl + D` | 复制一行 |
| `Ctrl + Y` | 删除一行 |
| `Ctrl + Shift + ↑/↓` | 移动语句/行 |
| `Ctrl + Shift + J` | 合并行 |
| `Ctrl + /` | 行注释 |
| `Ctrl + Shift + /` | 块注释 |
| `Alt + Shift + ↑/↓` | 多光标（添加上/下光标） |

## 🧠 代码补全 & 生成

| 快捷键 | 功能 |
|---|---|
| `Ctrl + Space` | 基础补全 |
| `Ctrl + Shift + Space` | 智能补全（按类型过滤） |
| `Ctrl + Shift + Enter` | 补全当前语句（自动加分号/括号） |
| `Alt + Enter` | Show Context Actions（万能修复/意图） |
| `Alt + Insert` | Generate（生成构造函数等） |
| `Ctrl + O` | Override Methods |
| `Ctrl + I` | Implement Methods |
| `Ctrl + J` | Live Templates 列表 |

## 🔧 重构

| 快捷键 | 功能 |
|---|---|
| `Shift + F6` | Rename（重命名） |
| `Ctrl + Alt + M` | Extract Method |
| `Ctrl + Alt + V` | Extract Variable |
| `Ctrl + Alt + C` | Extract Constant |
| `Ctrl + Alt + P` | Extract Parameter |
| `Ctrl + F6` | Change Signature |

## 🎨 格式化

| 快捷键 | 功能 |
|---|---|
| `Ctrl + Alt + L` | Reformat Code（格式化代码） |
| `Ctrl + Alt + I` | Auto-Indent Lines（自动缩进） |

## ▶️ 运行 & 调试

| 快捷键 | 功能 |
|---|---|
| `Shift + F10` | Run |
| `Shift + F9` | Debug |
| `Ctrl + F8` | Toggle Breakpoint |
| `F8` | Step Over |
| `F7` | Step Into |
| `Shift + F8` | Step Out |
| `Shift + F7` | Smart Step Into |
| `F9` | Resume |
| `Ctrl + F2` | Stop |

## 🔄 VCS（版本控制）

| 快捷键 | 功能 |
|---|---|
| `Ctrl + K` | Commit |
| `Ctrl + Shift + K` | Push |
| `Ctrl + T` | Update Project（pull） |
| `Alt + `` ` `` | VCS Operations 弹窗 |

## 🪟 窗口

| 快捷键 | 功能 |
|---|---|
| `Ctrl + Shift + F12` | 最大化/还原编辑器 |
| `Alt + 1` | 切换 Project 面板 |
| `Alt + 6` | 切换 TODO 面板 |
| `Alt + 9` | 切换 Version Control 面板 |
| `Ctrl + `` ` `` | 切换主题/配色方案 |
| `Esc` | 焦点回到编辑器 |

---

> 💡 **核心心法**：记住 **Double Shift**（搜万物）和 **Alt+Enter**（万能修复），就解决了 80% 的场景。剩下按需用 `Ctrl+Shift+A` 查。
