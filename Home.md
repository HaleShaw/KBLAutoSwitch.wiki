# KBLAutoSwitch 使用指南

KBLAutoSwitch 可以按窗口切换中英文输入，也可以通过热键手动操作。本指南介绍安装、窗口规则、状态显示、任务自动化和常见问题。

## 2.5.2 更新

修复 Windows 11 新版记事本等 XAML/WinUI 应用中按 Shift 切不动中英文的问题：这类应用的输入控件在独立线程，输入法上下文跟随该线程。2.5.2 起程序直接跟随实际输入控件的输入法，并用输入法自身的切换键完成中英切换，提示与实际输入保持一致。

## 2.5.1 更新

修复企业微信工作台输入模式切换与状态同步，新增[简洁版多尺寸托盘图标](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E9%AB%98%E7%BA%A7%E8%AE%BE%E7%BD%AE%E4%B8%8ERunAny#简洁版托盘图标)。

## 从这里开始

1. 按[安装与搜狗五笔](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E6%90%9C%E7%8B%97%E4%BA%94%E7%AC%94)运行程序，并决定由输入法还是 KBLAutoSwitch 处理单按 Shift。
2. 从任务栏通知区域打开 **设置 → 中英窗口**，为常用应用选择输入模式。规则写法和优先级见[窗口规则与屏蔽](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E7%AA%97%E5%8F%A3%E8%A7%84%E5%88%99%E4%B8%8E%E5%B1%8F%E8%94%BD)。
3. 切到目标窗口，在普通文本框中实际输入，确认当前模式与 KBLAutoSwitch 的提示一致。

## 三种输入模式

| 提示 | 输入模式 | 如何区分 |
| --- | --- | --- |
| 中 | 简体中文输入法的中文模式 | 输入拼音、五笔等编码时会出现中文候选 |
| 英 | 同一个中文输入法的英文模式 | 保留中文输入法，键入时直接输入英文 |
| ENG | 独立的美式英语键盘布局 | 切换 Windows 键盘布局，而不是切换输入法内部模式 |

未添加独立的美式英语键盘布局时，要求 ENG 的规则会回退到 **英**。本工具不用于在其他语言的键盘布局之间选择。

## 设置页速查

从托盘打开 **设置** 后，按要完成的操作选择标签页：

| 标签页 | 在这里可以做什么 |
| --- | --- |
| 基础设置1 | 开启自动切换、设定默认输入模式，调整[状态提示与主题](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E9%AB%98%E7%BA%A7%E8%AE%BE%E7%BD%AE%E4%B8%8ERunAny#状态提示与主题) |
| 基础设置2 | 管理[屏蔽列表和焦点控件](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E7%AA%97%E5%8F%A3%E8%A7%84%E5%88%99%E4%B8%8E%E5%B1%8F%E8%94%BD#屏蔽与特殊窗口) |
| 热键配置 | 设置[左右 Shift](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E6%90%9C%E7%8B%97%E4%BA%94%E7%AC%94#设置搜狗五笔的-shift-切换)，或配置窗口规则的添加、移除热键 |
| 中英窗口 | 为单个应用[添加或移除规则](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E7%AA%97%E5%8F%A3%E8%A7%84%E5%88%99%E4%B8%8E%E5%B1%8F%E8%94%BD#添加和移除规则) |
| 高级窗口 | 设置[窗口组、热键和热字串](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E9%AB%98%E7%BA%A7%E8%AE%BE%E7%BD%AE%E4%B8%8ERunAny#自定义窗口组和操作) |
| 高级配置 | 调整候选文字处理、定时重置、RunAny 关联和[自动检查更新](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E6%9B%B4%E6%96%B0%E4%B8%8E%E5%9B%9E%E9%80%80#检查更新) |

<details>
<summary>查看设置界面总览</summary>

[![原版的六个设置标签页](https://raw.githubusercontent.com/HaleShaw/KBLAutoSwitch/master/docs/wiki/assets/settings-overview.png)](https://raw.githubusercontent.com/HaleShaw/KBLAutoSwitch/master/docs/wiki/assets/settings-overview.png)

来自原作者 **tong** 的界面示意。点击图片查看原图，当前菜单位置以上表为准。

</details>

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [安装与搜狗五笔](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E6%90%9C%E7%8B%97%E4%BA%94%E7%AC%94) | 运行发布版或源码、设置 Shift、迁移配置 |
| [窗口规则与屏蔽](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E7%AA%97%E5%8F%A3%E8%A7%84%E5%88%99%E4%B8%8E%E5%B1%8F%E8%94%BD) | 规则优先级、窗口匹配、屏蔽与焦点控件 |
| [高级设置与 RunAny](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E9%AB%98%E7%BA%A7%E8%AE%BE%E7%BD%AE%E4%B8%8ERunAny) | 窗口组、热字串、候选文字、指针和托盘主题 |
| [命令行与唤醒](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E4%B8%8E%E5%94%A4%E9%86%92) | 参数、退出码与 zTasker 任务 |
| [更新与回退](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E6%9B%B4%E6%96%B0%E4%B8%8E%E5%9B%9E%E9%80%80) | 检查更新、安装、备份与恢复 |
| [故障排查](https://github.com/HaleShaw/KBLAutoSwitch/wiki/%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5) | Shift、CIWORK DESK、状态显示、配置和重启问题 |

[项目仓库](https://github.com/HaleShaw/KBLAutoSwitch) · [下载与更新](https://github.com/HaleShaw/KBLAutoSwitch/releases) · [原作者帮助文档](https://docs.qq.com/doc/DWHFxVXBNbWNxcWpa)
