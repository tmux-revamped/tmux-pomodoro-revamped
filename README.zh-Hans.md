<h1 align="center">tmux-pomodoro-revamped</h1>

<div align="center">

<strong>tmux 状态栏中的番茄钟计时器，所有状态都保存在 tmux 选项中，不使用临时文件。</strong>

[English](README.md) &nbsp;|&nbsp; [日本語](README.ja.md) &nbsp;|&nbsp; 简体中文 &nbsp;|&nbsp; [繁體中文（香港）](README.zh-HK.md)

[![ci](https://img.shields.io/github/actions/workflow/status/tmux-revamped/tmux-pomodoro-revamped/ci.yml?branch=main&style=flat-square&label=ci)](https://github.com/tmux-revamped/tmux-pomodoro-revamped/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/tmux-revamped/tmux-pomodoro-revamped?style=flat-square&label=release)](https://github.com/tmux-revamped/tmux-pomodoro-revamped/releases/latest)
[![openssf scorecard](https://img.shields.io/ossf-scorecard/github.com/tmux-revamped/tmux-pomodoro-revamped?style=flat-square&label=openssf%20scorecard)](https://scorecard.dev/viewer/?uri=github.com/tmux-revamped/tmux-pomodoro-revamped)
[![license](https://img.shields.io/github/license/tmux-revamped/tmux-pomodoro-revamped?style=flat-square&label=license)](LICENSE)

<p align="center">
  <a href="#快速开始"><strong>快速开始</strong></a> &nbsp;|&nbsp;
  <a href="#用法">用法</a> &nbsp;|&nbsp;
  <a href="#工作原理">工作原理</a> &nbsp;|&nbsp;
  <a href="#界面">界面</a>
</p>

</div>

<p align="center">
  <img src="screens/hero.gif" alt="pomodoro-revamped 在状态栏中开始计时、暂停、从菜单跳到休息，并显示进度条" width="800">
</p>

```console
$ pomodoro-revamped toggle
$ pomodoro-revamped --show-progress 1 status
#[fg=red]-------- 25:00 [1/4]#[default]
```

计时器在状态栏中倒数工作时段和休息时间，然后重复这个循环。暂停和继续不会损失时间。每次阶段切换时，它可以发送桌面通知、响起终端铃声，并运行你指定的 shell 命令。它还会记录 7 天内完成的工作时段数。

---

## 快速开始

### 前提条件

| 工具 | 版本 | 用途 |
| :----- | :-------- | :--------- |
| tmux | 3.2 或更高 | 家族的最低版本，帮助弹窗也需要它 |
| `osascript` 或 `notify-send` | 可选 | macOS 或 Linux 上的桌面通知 |
| `less` | 可选 | 帮助键用它分页显示帮助页；没有它时，弹窗显示整页，按 Enter 关闭 |
| gum | 可选 | `pomodoro-revamped` 的菜单、表格和颜色；没有它，所有命令都输出纯文本 |

### 安装

使用 [TPM](https://github.com/tmux-plugins/tpm) 时，把插件和占位符加入 `~/.tmux.conf`，然后按 `prefix + I`：

```tmux
set -g @plugin 'tmux-revamped/tmux-pomodoro-revamped'
set -g status-right '#{pomodoro_status} | %H:%M'
```

不使用 TPM 时，克隆仓库，并在 `~/.tmux.conf` 中设置 `status-right` 的那一行之后运行入口脚本：

```sh
git clone https://github.com/tmux-revamped/tmux-pomodoro-revamped ~/.tmux/plugins/tmux-pomodoro-revamped
```

```tmux
run-shell ~/.tmux/plugins/tmux-pomodoro-revamped/pomodoro-revamped.tmux
```

在克隆的目录中运行 `make install`，还会把 `pomodoro-revamped` 放进 `~/.local/bin`，把它的 man 手册和补全放在 `~/.local/share` 下。

### 验证

```bash
~/.tmux/plugins/tmux-pomodoro-revamped/bin/pomodoro-revamped doctor
```

## 用法

按 `prefix + M-s` 启动计时器。再按一次暂停，再按一次继续。

放在 `status-left` 或 `status-right` 中的 `#{pomodoro_status}` 会显示阶段颜色、`MM:SS` 倒计时和 `[interval/total]` 计数器，例如 `23:20 [1/4]`。没有计时器运行时，它不显示任何内容。

每次渲染还会写入以下 tmux 选项，主题或其他插件无需运行脚本即可读取：

| 选项 | 值 |
| :------- | :------ |
| `@pomodoro_revamped_status` | 渲染出的片段，与 `#{pomodoro_status}` 的文本相同 |
| `@pomodoro_revamped_phase` | `work`、`break` 或 `long_break` |
| `@pomodoro_revamped_remaining` | 当前阶段剩余的秒数 |
| `@pomodoro_revamped_fraction` | 当前阶段已过去的百分比 |
| `@pomodoro_revamped_week` | 最近 7 天内按星期统计的工作时段火花线，从星期日开始，用 `_.-=+*%@` 绘制 |
| `@pomodoro_revamped_today` | 今天完成的工作时段数 |

| 命令 | 作用 |
| :-------- | :------------- |
| `pomodoro-revamped apply` | 立即绑定按键并替换占位符；插件加载时入口点会运行它 |
| `pomodoro-revamped list` | 打印 `apply` 会发送的每条命令，不做任何修改；`--json` 输出一个对象 |
| `pomodoro-revamped toggle` | 开始、暂停或继续计时 |
| `pomodoro-revamped skip` | 跳到下一个阶段 |
| `pomodoro-revamped restart` | 重新开始当前阶段 |
| `pomodoro-revamped cancel` | 停止计时并清除 |
| `pomodoro-revamped status [FORM]` | 打印状态片段，给出 `medium` 或 `compact` 时打印该形式；状态栏会运行它 |
| `pomodoro-revamped doctor` | 每个依赖一行，包括通知工具、`less` 和保持不动的按键 |
| `pomodoro-revamped version` | 版本，然后是 tmux 版本 |
| `pomodoro-revamped help` | 帮助页；`man pomodoro-revamped` 记录相同的命令和设置 |
| `pomodoro-revamped` | 在终端上显示菜单 |

## 状态栏宽度

较窄的客户端先绘制较短的形式，再隐藏占位符，所以拥挤的状态栏也能放得下，就像网页适配手机、平板和桌面一样。中等形式保留阶段图标（未设置图标时为阶段名称）和剩余时间，省去进度条、轮次计数、目标和结束时间；紧凑形式只有图标（或阶段名称的首字母）和剩余时间。颜色在任何宽度下都保持不变。tmux 在绘制时为每个客户端选择形式，所以不会启动任何进程。客户端比共享选项 `@revamped_breakpoints`（默认 `120 200`）中较大的宽度窄时，只显示 `@pomodoro_revamped_medium` 列出的占位符；比较小的宽度窄时，只显示 `@pomodoro_revamped_compact` 列出的占位符。`all` 保留全部，`off` 一个也不保留，把 `@revamped_breakpoints` 设为 `off` 则在任何宽度下都显示全部占位符。唯一的占位符是代表整个计时器的 `status`，两个列表默认都保留它，所以在你更改之前不会有任何东西消失。

```tmux
set -g @revamped_breakpoints '100 180'
set -g @pomodoro_revamped_compact 'off'
```

## 配置

在插件加载之前于 `~/.tmux.conf` 中设置选项。

| 选项 | 默认值 | 含义 |
| :------- | :-------- | :-------- |
| `@pomodoro_revamped_work` | `25` | 工作分钟数 |
| `@pomodoro_revamped_break` | `5` | 短休息分钟数 |
| `@pomodoro_revamped_long_break` | `15` | 长休息分钟数 |
| `@pomodoro_revamped_intervals` | `4` | 长休息之前的工作时段数 |
| `@pomodoro_revamped_show_interval` | `1` | `0` 隐藏 `[n/N]` 计数器 |
| `@pomodoro_revamped_show_progress` | `0` | `1` 在倒计时前显示进度条 |
| `@pomodoro_revamped_progress_width` | `8` | 进度条宽度，单位为单元格 |
| `@pomodoro_revamped_bar_filled` | `#` | 进度条已填充部分的字符 |
| `@pomodoro_revamped_bar_empty` | `-` | 进度条空白部分的字符 |
| `@pomodoro_revamped_show_finish` | `0` | `1` 在末尾追加 `ends HH:MM` |
| `@pomodoro_revamped_show_goal` | `0` | `1` 在末尾追加今天的 `done/goal` 计数 |
| `@pomodoro_revamped_goal` | `6` | 每天的工作时段目标 |
| `@pomodoro_revamped_pause_text` | `paused` | 暂停时追加的文本 |
| `@pomodoro_revamped_work_color` | `#[fg=red]` | 工作阶段的样式 |
| `@pomodoro_revamped_break_color` | `#[fg=green]` | 短休息的样式 |
| `@pomodoro_revamped_long_break_color` | `#[fg=blue]` | 长休息的样式 |
| `@pomodoro_revamped_work_icon` | 空 | 工作倒计时之前的文本，例如 Nerd Font 的番茄图标 |
| `@pomodoro_revamped_break_icon` | 空 | 短休息倒计时之前的文本 |
| `@pomodoro_revamped_long_break_icon` | 空 | 长休息倒计时之前的文本 |
| `@pomodoro_revamped_notify` | `0` | `1` 在每次阶段切换和剩余一分钟提醒时发送桌面通知 |
| `@pomodoro_revamped_bell` | `0` | `1` 在阶段切换时让每个已连接的客户端响铃 |
| `@pomodoro_revamped_quiet_hours` | 空 | 例如 `22:00-07:00` 的时间段，在此期间静默通知和铃声 |
| `@pomodoro_revamped_warn_seconds` | `0` | 阶段结束前多少秒提醒一次。`0` 关闭提醒 |
| `@pomodoro_revamped_on_work` | 空 | 工作时段开始时运行的 shell 命令 |
| `@pomodoro_revamped_on_break` | 空 | 短休息开始时运行的 shell 命令 |
| `@pomodoro_revamped_on_long_break` | 空 | 长休息开始时运行的 shell 命令 |
| `@pomodoro_revamped_on_cycle` | 空 | 长休息开始时、在 `on_long_break` 之后运行的 shell 命令 |
| `@pomodoro_revamped_on_warn` | 空 | 阶段结束提醒时运行的 shell 命令 |
| `@pomodoro_revamped_medium` | `status` | 宽度在两个断点之间的客户端显示的占位符，或 `all`、`off` |
| `@pomodoro_revamped_compact` | `status` | 比较小的断点更窄的客户端显示的占位符，或 `all`、`off` |
| `@revamped_breakpoints` | `120 200` | 选择完整、中等和紧凑形式的两个宽度（列数），整个家族共用；`off` 保持完整形式 |
| `@pomodoro_revamped_toggle_key` | `M-s` | 启动、暂停和继续的前缀键。`off` 取消绑定 |
| `@pomodoro_revamped_cancel_key` | 空 | 取消计时器的前缀键 |
| `@pomodoro_revamped_skip_key` | 空 | 跳到下一阶段的前缀键 |
| `@pomodoro_revamped_restart_key` | 空 | 重新开始当前阶段的前缀键 |
| `@pomodoro_revamped_menu_key` | 空 | 打开控制菜单的前缀键 |
| `@pomodoro_revamped_help_key` | 空 | 打开帮助弹窗的前缀键 |

每个选项也可以用带连字符的命令选项（例如 `--work 50`）和环境变量（例如 `POMODORO_REVAMPED_WORK`）设置；命令行优先于环境变量，环境变量优先于 tmux 选项。空的 tmux 选项表示使用默认值。`doctor` 会指出值无法识别的设置。传给 `apply` 的选项会随每个绑定和状态调用一起生效。

### 内部状态

以下选项由插件自行管理，请勿设置。

| 选项 | 内容 |
| :------- | :------ |
| `@pomodoro_revamped_state` | 空闲时为空，运行时为 `running`，暂停时为 `paused` |
| `@pomodoro_revamped_start` | 计时器启动时的纪元秒，跳过和重新开始会移动它 |
| `@pomodoro_revamped_paused_at` | 当前暂停开始时的纪元秒，运行时为 `0` |
| `@pomodoro_revamped_paused_total` | 计时器启动以来暂停的秒数 |
| `@pomodoro_revamped_last_phase` | 最近看到的阶段，使阶段切换只触发一次钩子和提醒 |
| `@pomodoro_revamped_transition_claim` | 一个令牌，决定由哪一次并发的状态刷新处理阶段切换 |
| `@pomodoro_revamped_warned` | 当前阶段已发出提醒后为 `1` |
| `@pomodoro_revamped_week_counts` | 每个星期几的工作时段数，从星期日开始的 7 个逗号分隔值 |
| `@pomodoro_revamped_week_day` | 最近一次记录工作时段的日序号，用于重置过期的星期数据 |

## 按键绑定

| 按键 | 作用 | 选项 |
| :---- | :------- | :------- |
| `prefix + M-s` | 启动、暂停或继续 | `@pomodoro_revamped_toggle_key` |
| 未绑定 | 取消 | `@pomodoro_revamped_cancel_key` |
| 未绑定 | 跳到下一阶段 | `@pomodoro_revamped_skip_key` |
| 未绑定 | 重新开始当前阶段 | `@pomodoro_revamped_restart_key` |
| 未绑定 | 打开控制菜单 | `@pomodoro_revamped_menu_key` |
| 未绑定 | 打开帮助弹窗 | `@pomodoro_revamped_help_key` |

`M-s` 是 tmux-revamped 家族分配给本插件的唯一按键。其他按键在你设置对应选项之前不会绑定；默认按键已被别人占用时会保持不动，并由 `doctor` 报告：

```tmux
set -g @pomodoro_revamped_menu_key 'o'
```

<a id="工作原理"></a>

## 工作原理

**一个开始时间。** 计时器保存启动时的纪元秒和暂停的秒数。每次渲染都从当前时间中减去这两者，沿着工作时段、短休息和长休息的循环计算出当前阶段和剩余秒数。跳过会把开始时间向前移动剩余的秒数。重新开始会把它向后移动当前阶段已用去的秒数。

**没有文件。** 所有值都保存在 tmux 服务器选项中，因此不会在 `/tmp` 下写入任何内容，也没有需要清理的东西。每周统计是保存在一个选项中的 7 格环形缓冲。

**渲染。** 入口脚本把 `#{pomodoro_status}` 替换为调用 [`bin/pomodoro-revamped`](bin/pomodoro-revamped) 的 `#()`，因此倒计时每个 `status-interval` 前进一次。没有后台进程运行。

**阶段切换。** 每个已连接的客户端都会刷新状态栏，所以多次渲染可能会发现同一次阶段切换。一条条件式 tmux 命令认领这次切换，只有认领成功的渲染会计入工作时段、运行钩子并发送提醒。钩子通过 `run-shell -b` 运行，因此慢命令不会卡住状态栏。

<a id="界面"></a>

## 界面

<details>
<summary>所有界面，在真实的 tmux 中用 <code>make screens</code> 录制，每个按键显示在状态栏上</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><img src="screens/running.png" alt="pomodoro-revamped：prefix M-s 开始计时"><br><sub><code>prefix M-s</code> 开始计时，来自 <code>hero.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/paused.png" alt="pomodoro-revamped：prefix M-s 暂停"><br><sub><code>prefix M-s</code> 暂停，来自 <code>hero.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/timer-menu.png" alt="pomodoro-revamped：菜单键 prefix M-p 打开计时菜单"><br><sub>菜单键 <code>prefix M-p</code> 打开计时菜单，来自 <code>hero.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/break.png" alt="pomodoro-revamped：从菜单选择 Skip phase 开始休息"><br><sub>从菜单选择 Skip phase 开始休息，来自 <code>hero.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/progress.png" alt="pomodoro-revamped：进度条、今日次数与目标、结束时间"><br><sub>进度条、今日次数与目标、结束时间，来自 <code>hero.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/restarted.png" alt="pomodoro-revamped：重新开始键 prefix M-r 让当前阶段从头开始"><br><sub>重新开始键 <code>prefix M-r</code> 让当前阶段从头开始，来自 <code>hero.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/help-popup.png" alt="pomodoro-revamped：帮助键 prefix M-o 打开帮助页"><br><sub>帮助键 <code>prefix M-o</code> 打开帮助页，来自 <code>hero.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/skipped.png" alt="pomodoro-revamped：跳过键 prefix M-k 跳到下一个阶段"><br><sub>跳过键 <code>prefix M-k</code> 跳到下一个阶段，来自 <code>hero.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/cancelled.png" alt="pomodoro-revamped：取消键 prefix M-c 清除计时"><br><sub>取消键 <code>prefix M-c</code> 清除计时，来自 <code>hero.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/list.png" alt="pomodoro-revamped：list 打印每个绑定"><br><sub><code>list</code> 打印每个绑定，来自 <code>stills.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/status.png" alt="pomodoro-revamped：status 打印状态片段"><br><sub><code>status</code> 打印状态片段，来自 <code>stills.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/doctor.png" alt="pomodoro-revamped：doctor"><br><sub><code>doctor</code>，来自 <code>stills.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/plain-menu.png" alt="pomodoro-revamped：没有 gum 的菜单"><br><sub>没有 gum 的菜单，来自 <code>stills.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/plain-doctor.png" alt="pomodoro-revamped：从菜单运行 doctor"><br><sub>从菜单运行 <code>doctor</code>，来自 <code>stills.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/version.png" alt="pomodoro-revamped：版本"><br><sub>版本，来自 <code>stills.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/error.png" alt="pomodoro-revamped：未知命令"><br><sub>未知命令，来自 <code>stills.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/themes.png" alt="pomodoro-revamped：六种主题下的标题"><br><sub>六种主题下的标题，来自 <code>themes.tape</code></sub></td>
<td width="50%" valign="top"><img src="screens/help.png" alt="pomodoro-revamped：帮助页"><br><sub>帮助页，来自 <code>help.tape</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="screens/accent.png" alt="pomodoro-revamped：来自 POMODORO_REVAMPED_ACCENT 的强调色"><br><sub>来自 <code>POMODORO_REVAMPED_ACCENT</code> 的强调色，来自 <code>stills.tape</code></sub></td>
<td width="50%" valign="top"></td>
</tr>
</table>

</details>

## 可移植性

插件是 POSIX `sh`。CI 在下面每一行上运行全部测试。

| Shell | 状态 |
| :------ | :------- |
| `dash`、macOS 上的 `/bin/sh` | 支持 |
| `bash` 3.2 和 5.x、系统自带的 `zsh` 和 Homebrew 的 `zsh` | 支持 |

| 系统 | 状态 |
| :------- | :------- |
| macOS | Apple Silicon 上的 Tahoe，使用系统自带的工具、Homebrew 的 GNU 工具和 Homebrew 的 uutils |
| Linux | x86_64 和 arm64 上的 Ubuntu 26.04，使用 GNU coreutils、uutils 和 BusyBox |

## 开发

| 命令 | 运行内容 |
| :-------- | :------------- |
| `make fmt` | 对每个脚本运行 shfmt `-i 2` |
| `make lint` | shfmt、ShellCheck、mandoc、yamllint 和 actionlint，零告警 |
| `make test` | 在系统 `sh` 下运行 bats 测试 |
| `make test-all` | 在每个已安装的 shell 下运行测试，macOS 上包括 bash 和 zsh 的两种构建 |
| `make test-linux` | 在 Ubuntu 容器中运行测试 |
| `make coverage` | 在这台 Mac 和 Ubuntu 容器中运行 bashcov，合并后以 100% 为门槛 |
| `make screens` | 用 VHS 在 tmux 中从真实插件录制上面的界面，在 macOS 上运行 |
| `make install` | 把命令、man 手册和补全安装到 `PREFIX` 下 |

在 macOS 上，运行 `brew bundle` 会根据 [`Brewfile`](Brewfile) 安装这些目标用到的所有工具。

提交遵循 Conventional Commits 格式，直接进入 `main`。`main` 上的 `ci` 通过后，`release.yml` 运行 semantic-release：自上一个标签以来的每个 `feat` 或 `fix` 都会发布新版本，更新版本常量，并把说明写进 [`CHANGELOG.md`](CHANGELOG.md)。

## 许可证

[MIT](LICENSE)，copyright Gustavo Franco。

<!-- family:begin -->

## tmux-revamped 插件家族

这个插件是 tmux-revamped 插件家族的一员。每个成员都带有 [`FAMILY.md`](FAMILY.md) 中相同的约定和相同的共享库，并且设计为一起安装：没有成员占用另一个成员占用的按键或 tmux 选项。

在一个成员中发现的缺陷，要在全部成员中排查之后才算修复完成。

| 成员 | 功能 |
| --- | --- |
| [`tmux-autoreload-revamped`](https://github.com/tmux-revamped/tmux-autoreload-revamped) | 编辑并保存 tmux 配置后，它会自动重新加载，无需按键，也无需命令 |
| [`tmux-battery-revamped`](https://github.com/tmux-revamped/tmux-battery-revamped) | 在 tmux 状态栏显示电池状态，从不阻塞状态栏渲染 |
| [`tmux-bluetooth-revamped`](https://github.com/tmux-revamped/tmux-bluetooth-revamped) | 在 tmux 状态栏显示每个已连接的蓝牙设备及其电量，不阻塞渲染 |
| [`tmux-cpu-revamped`](https://github.com/tmux-revamped/tmux-cpu-revamped) | 在 tmux 状态栏显示 CPU 负载、温度和频率，从不阻塞渲染 |
| [`tmux-disk-revamped`](https://github.com/tmux-revamped/tmux-disk-revamped) | 在 tmux 状态栏显示磁盘用量，从不阻塞状态栏渲染 |
| [`tmux-extract-revamped`](https://github.com/tmux-revamped/tmux-extract-revamped) | 用 fzf 从屏幕上挑选 URL、路径、哈希或任意其他词元，并输入到光标处，全部用纯 shell 实现 |
| [`tmux-fzf-revamped`](https://github.com/tmux-revamped/tmux-fzf-revamped) | 在弹出窗口中的 fzf 选择器里切换、关闭、重命名或创建 tmux 会话、窗口和窗格 |
| [`tmux-git-revamped`](https://github.com/tmux-revamped/tmux-git-revamped) | 在 tmux 状态栏中显示活动窗格的 git 分支、改动和托管平台计数，且不阻塞渲染 |
| [`tmux-gpu-revamped`](https://github.com/tmux-revamped/tmux-gpu-revamped) | 在 tmux 状态栏中显示 NVIDIA、AMD、Intel 和 Apple GPU 的负载、温度、频率、功耗和显存 |
| [`tmux-kube-revamped`](https://github.com/tmux-revamped/tmux-kube-revamped) | 在 tmux 状态栏中显示当前的 Kubernetes 上下文和命名空间，不依赖 kubectl，直接解析 kubeconfig |
| [`tmux-launcher-revamped`](https://github.com/tmux-revamped/tmux-launcher-revamped) | 在弹出窗口或新窗口中启动任意 TUI 应用，从当前窗格的目录开始，每个应用可配置一个按键 |
| [`tmux-logging-revamped`](https://github.com/tmux-revamped/tmux-logging-revamped) | 将任意窗格保存到文件：实时日志、完整回滚缓冲区或一次性截图 |
| [`tmux-music-revamped`](https://github.com/tmux-revamped/tmux-music-revamped) | 在 tmux 状态栏显示正在播放的曲目，从不阻塞状态栏渲染 |
| [`tmux-network-revamped`](https://github.com/tmux-revamped/tmux-network-revamped) | 在 tmux 状态栏显示网络吞吐量，从不阻塞渲染 |
| [`tmux-pain-control-revamped`](https://github.com/tmux-revamped/tmux-pain-control-revamped) | tmux 的窗格和窗口管理按键，适配 tmux 版本，兼容 vim，每个 prefix 按键都可禁用 |
| [`tmux-persist-revamped`](https://github.com/tmux-revamped/tmux-persist-revamped) | 保存 tmux 的所有会话、窗口和窗格，按定时器自动保存，并在重启后全部恢复 |
| [`tmux-plugin-template`](https://github.com/tmux-revamped/tmux-plugin-template) | tmux-revamped 插件的起点：共享库、bats 测试框架和 CI |
| [`tmux-pomodoro-revamped`](https://github.com/tmux-revamped/tmux-pomodoro-revamped) | **本插件**，tmux 状态栏中的番茄钟计时器，所有状态都保存在 tmux 选项中，不使用临时文件 |
| [`tmux-ram-revamped`](https://github.com/tmux-revamped/tmux-ram-revamped) | 在 tmux 状态栏显示内存、交换空间和内存压力，在后台采样，渲染从不等待 |
| [`tmux-reorder-revamped`](https://github.com/tmux-revamped/tmux-reorder-revamped) | 用鼠标在 tmux 状态栏上拖动窗口标签来移动该窗口 |
| [`tmux-scroll-revamped`](https://github.com/tmux-revamped/tmux-scroll-revamped) | 将鼠标滚轮交给能自行滚动的应用，其他情况下进入 tmux 复制模式 |
| [`tmux-sensible-revamped`](https://github.com/tmux-revamped/tmux-sensible-revamped) | 按 tmux 版本和终端区分的合理默认设置，不改动你自己设置的选项 |
| [`tmux-tiling-revamped`](https://github.com/tmux-revamped/tmux-tiling-revamped) | tmux 的平铺窗口管理：八种布局，包括 BSP dwindle 和 spiral，并支持撤销布局 |
| [`tmux-time-revamped`](https://github.com/tmux-revamped/tmux-time-revamped) | 状态栏中的本地时钟和世界时钟，按一天中的时段着色，并提供倒计时和夏令时提醒 |
| [`tmux-weather-revamped`](https://github.com/tmux-revamped/tmux-weather-revamped) | 在后台从 wttr.in 获取天气并显示在状态栏，状态栏无需等待 |

<!-- family:end -->
