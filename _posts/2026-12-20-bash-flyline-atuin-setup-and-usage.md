---
layout: post
title: "Bash 命令行效率增强：Flyline + Atuin 配置、用法与相关工具"
date: 2026-12-20 08:30:00 +0800
description: "整理 Bash 交互式效率增强组合：Flyline + flycomp 实时 IntelliSense 补全、Atuin 历史过滤与守护进程配置、两者联动避坑，以及拼写纠错工具 yuluo-yx/typo 的安装与用法。"
categories: [Bash]
tags: [Bash, Linux, Atuin, Flyline, Shell]

# 以下默认false
math: true
mermaid: true
toc:
  sidebar: right
---

记录目前在 Ubuntu 26.04（GNU Bash 5.3.9）上使用的命令行效率组合：用 **Starship** 定制提示符，**Atuin** 管理与同步命令历史，**Flyline + flycomp** 替代默认 `readline` 提供实时 IntelliSense 补全与语法高亮，另收录一个 Go 编写的命令纠错工具 **Typo**。

关联笔记：

- [使用 Starship 定制Bash提示符](/blog/2024/终端美化/)
- [备份：Ubuntu Bash Alias, 以及 bash 显示 git status](/blog/2024/ubuntu-bash-alias/)

## 1. 资源索引

| 工具                     | 仓库 / 文档                                                                               | 定位与核心用途                                                                                                |
| :----------------------- | :---------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **Flyline**              | [HalFrgrd/flyline](https://github.com/HalFrgrd/flyline)                                   | Rust 编写的 Bash 动态插件（替代 GNU `readline`）：实时补全弹窗、行内幽灵建议、语法高亮、模糊历史与 Agent 触发 |
| **flycomp**              | [HalFrgrd/flycomp](https://github.com/HalFrgrd/flycomp)                                   | Flyline 配套工具：当命令缺少补全脚本时，自动解析 `--help` / man 手册动态合成补全规则                          |
| **Atuin**                | [atuinsh/atuin](https://github.com/atuinsh/atuin) / [官方文档](https://docs.atuin.sh/)    | 基于 SQLite 的跨终端/跨设备加密历史同步工具，支持后台 daemon 模糊检索与正则过滤                               |
| **Typo**                 | [yuluo-yx/typo](https://github.com/yuluo-yx/typo)                                         | Go 编写的命令行拼写纠错工具（`TheFuck` 现代替代品），支持多 Shell、alias 感知与本地规则学习                   |
| **Awesome-Bash-Aliases** | [ctrlaltvikas/Awesome-Bash-Aliases](https://github.com/ctrlaltvikas/Awesome-Bash-Aliases) | 模块化 Bash alias / 函数精选集，涵盖目录切换、Git、Docker、K8s、网络与系统运维                                |

---

## 2. Atuin 配置、过滤与常用命令

### 2.1 `~/.bashrc` 初始化与 Bash 5.3+ 兼容修复

在 `~/.bashrc` 中初始化 Atuin（位于 Starship 之后、Flyline 之前）：

```bash
. "$HOME/.atuin/bin/env"
eval "$(atuin init bash)"
# 修复 Bash 5.3+ 与 GNOME Terminal / VTE 下 atuin (bash-preexec) 的 PS0 冲突，
# 避免每次输入命令时向命令行泄漏 __bp_invoke_preexec_from_ps0 字符
__bp_hook_preexec_proc=__bp_hook_preexec_into_debug
```

### 2.2 `~/.config/atuin/config.toml` 核心配置

为避免输错的命令以及高频无意义短命令（如清屏别名 `c`）污染历史，主要配置了 `history_filter`、`store_failed` 与 `[daemon]`。

> 编写 `config.toml` 时注意两点：**顶层配置项（`history_filter`、`store_failed` 等）必须写在 `[stats]` 等节标题之前**，否则会被算进对应子节导致静默失效；**启用 `[daemon]` 后修改配置需重启守护进程才会生效**。

```toml
enter_accept = true
search_mode = "daemon-fuzzy"

# 过滤简单无参命令，保留带路径或带参数的调用
# 使用 TOML 单引号字面量书写 Rust 正则
history_filter = [
  # 清屏、退出、基础信息等无参简单命令（含 alias c='clear', h='history'）
  '^(c|clear|cls|reset|exit|logout|h|history|pwd|whoami|id|date|true|false)$',
  # 简单目录切换（保留带具体路径的 cd，仅过滤无参或简单返回上级）
  '^(\.\.|\.\.\.|cd(\s+(-|~|\.\./?|\.\./\.\./?))?)$',
  # 简单列目录（含 alias l/ll/la，仅过滤无路径参数的调用，保留带具体路径的 ls）
  '^(ls|l|ll|la)(\s+-[a-zA-Z]+)*$',
  # 简单无参 Git 别名与无参 git status（保留带参数的 ga/gc/gp/gl/gd 等）
  '^(g|gs|gd|gl|gp|git\s+status)$',
]

# 不记录非零退出码的失败命令（默认 true）
store_failed = false

[daemon]
enabled = true
autostart = true
```

`store_failed = false` 的一个副作用：只要退出码非 `0`（例如 `Ctrl+C` 中断返回 `130`、或 `grep` 未匹配返回 `1`）都不会入库。如果不希望丢失被中断的长命令，需改回 `true` 并改用人工清理。

### 2.3 常用查看与维护命令

```bash
# 查看同步状态与本地/远端信息
atuin status

# 检查或重启后台守护进程（修改 config.toml 后必须执行）
atuin daemon status
atuin daemon restart

# 统计高频历史命令（默认前 10，-c 可指定条数）
atuin stats -c 30

# 预览并清理匹配 history_filter 的既有历史（注意：启用云同步时会同步删除远端记录）
atuin history prune --dry-run
atuin history prune

# 仅查看历史中“命令不存在”（退出码 127）的误输入
atuin search -e 127 --cmd-only

# 清理完全重复的记录（同命令、同目录、同主机名）
atuin dedup

# 手动触发一次云端同步
atuin sync
```

> **历史清理提醒**：早期从 `~/.bash_history` 导入的历史记录退出码为 `-1`，不要按 `exit != 0` 批量删库，以免误删导入的有效命令。

---

## 3. Flyline + flycomp 安装、配置与 Atuin 联动

### 3.1 安装方式

官方一键安装脚本（会将 `libflyline.so` 安装到 `~/.local/lib/` 并写入 `~/.bashrc`）：

```bash
source <(curl -sSfL https://flyline.sh/install)
```

如果不想让脚本直接改动 `~/.bashrc`，也可以从 [Flyline Releases](https://github.com/HalFrgrd/flyline/releases) 与 [flycomp Releases](https://github.com/HalFrgrd/flycomp/releases) 下载对应架构包（Linux x86_64 选 `x86_64-unknown-linux-gnu`），校验 SHA256 后分别放到 `~/.local/lib/libflyline.so` 和 `~/.local/bin/flycomp`（确保 `~/.local/bin` 在 `PATH` 中）。

> **前置依赖**：非登录交互式 Bash 默认不一定会加载系统的 `bash-completion`，如果不加载，Flyline 只能补全文件名而无法提供 `git`、`apt`、`systemctl` 等子命令/参数联想。

### 3.2 `~/.config/flyline/init.bash` 配置

将 Flyline 配置独立放在 `~/.config/flyline/init.bash`，并在 `~/.bashrc` 最末尾（Starship 与 Atuin 之后）通过 `source` 引入：

```bash
# ~/.bashrc 末尾追加：
[ -f "$HOME/.config/flyline/init.bash" ] && source "$HOME/.config/flyline/init.bash"
```

完整 `~/.config/flyline/init.bash`：

```bash
# Flyline configuration for interactive Bash
# Loaded from ~/.bashrc (after starship & atuin)

# 仅在交互式非 dumb 终端中启用
[[ $- != *i* ]] && return
[[ "${TERM:-dumb}" == "dumb" ]] && return

# 1. 确保加载系统 bash-completion（非登录 shell 默认未加载，Flyline IntelliSense 依赖它）
if ! shopt -oq posix && ! declare -F _init_completion >/dev/null 2>&1; then
    if [[ -r /usr/share/bash-completion/bash_completion ]]; then
        source /usr/share/bash-completion/bash_completion
    elif [[ -r /etc/bash_completion ]]; then
        source /etc/bash_completion
    fi
fi

# 开启 extglob 以支持 Flyline 的扩展通配符实时预览与展开
shopt -s extglob

# 2. 加载 Flyline Bash 内建模块
if [[ ! -f "$HOME/.local/lib/libflyline.so" ]]; then
    return
fi
enable flyline 2>/dev/null || enable -f "$HOME/.local/lib/libflyline.so" flyline || return

# 3. IntelliSense 风格自动补全与编辑器体验
flyline suggestions --auto-suggest true --auto-suggest-inline true --git-ref-mtime true
flyline suggestions set-fuzzy-mode all
flyline editor --auto-close-chars true --show-inline-history true

# 4. 终端兼容配置（适配 SSH / Windows Terminal / tmux / GNOME Terminal）
# 使用终端原生光标，避免 SSH/tmux 下自绘光标延迟或光标消失
flyline set-cursor --backend terminal
# 默认关闭全局鼠标捕获，保证 Windows Terminal/SSH 下的原生选中复制与右键粘贴
# 如需启用鼠标点击移动光标与悬停提示，可改为: flyline mouse --mode smart
flyline mouse --mode disabled
# 简洁的补全换行标记（替代默认较长的红色提示文字）
flyline --set-newline-marker $'\e[1;33m%\e[0m'
# 关闭彩蛋动画，保持命令行干练
flyline --enable-easter-eggs false

# 5. 与 Atuin 联动
# 通过封装 __atuin_search_cmd 将选中的历史命令安全写回 Flyline 缓冲区
# （避免直接调用无参 __atuin_widget_run 失效，或 __atuin_accept_line 与 Flyline 终端状态冲突）
if declare -F __atuin_search_cmd >/dev/null 2>&1; then
    _flyline_atuin_search() {
        local __atuin_output
        if ! __atuin_output=$(__atuin_search_cmd "$@"); then
            return 0
        fi
        [[ -z $__atuin_output ]] && return 0
        __atuin_output=${__atuin_output#__atuin_accept__:}
        READLINE_LINE=$__atuin_output
        READLINE_POINT=${#READLINE_LINE}
    }

    # Ctrl+R：唤起 Atuin 历史搜索（选中后填入缓冲区，按 Enter 执行或继续编辑）
    flyline key bind Ctrl+r 'always=runBashCommand("_flyline_atuin_search --keymap-mode=emacs")'
    # Up（仅在编辑态且光标在首行、未展开补全列表时）：唤起 Atuin 历史搜索
    # 若偏好 Up 键用 Flyline 原生轻量前缀翻历史、仅 Ctrl+R 用 Atuin，可注释下一行
    flyline key bind Up 'editingBufferMode+cursorOnFirstLine=runBashCommand("_flyline_atuin_search --shell-up-key-binding --keymap-mode=emacs")'
fi
```

### 3.3 联动与版本避坑

1. **为什么封装 `_flyline_atuin_search`**：在 Atuin 18.28 中，直接给 `runBashCommand` 传无参 `__atuin_widget_run` 会缺少数组下标，而直接调用 `__atuin_history` 在开启 `enter_accept = true` 时可能走 `__atuin_accept_line` 的原生 readline 宏分支。改由 `_flyline_atuin_search` 调用 `__atuin_search_cmd` 剥离 `__atuin_accept__:` 前缀后再写回 `READLINE_LINE` 和 `READLINE_POINT`，由 Flyline 统一接管渲染与执行。
2. **关于 `flyline suggestions` 参数差异**：`v1.11.0` 发布版中没有 `--inline-preview` 选项（部分新版文档/README 中有提及），因此不要在旧版中传该参数。
3. **加载顺序**：不要与 `ble.sh` 同时启用，两者都接管 `readline` 会产生冲突。

### 3.4 常用管理命令与快捷键

```bash
# 运行内置交互式入门教程
flyline run-tutorial

# 查看当前会话与默认值的差异配置
flyline settings

# 查看某个按键的默认绑定与自定义绑定
flyline key list Ctrl+r
flyline key list Up

# 临时切换鼠标捕获模式（smart 开启点击定位与悬停，disabled 恢复原生鼠标选择）
flyline mouse --mode smart
flyline mouse --mode disabled

# 在当前 Bash 会话中临时停用 Flyline（退回原生 readline）
enable -d flyline
```

日常操作快捷键：

- `Tab` / 方向键：在 IntelliSense 补全列表中选择；`Enter` 确认补全，`Esc` 取消。
- `Right` / `End`（光标在行尾时）：整条接受灰色行内历史建议。
- `Ctrl+Right` / `Alt+Right`：按空格词 / 按路径或标点分段逐步接受行内建议。
- `Ctrl+r` / `Up`：唤起 Atuin 历史检索；`Alt+r` 查看当前会话被 `Ctrl+C` 放弃的草稿命令。
- `Alt+Enter`：触发 AI 命令建议（空行时发送上一条失败命令请求修复）。

---

## 4. Flyline AI 模式：接 Agent 还是直接接 LLM？

查看 Flyline 源码（`src/agent_mode.rs`、`src/cli.rs`）可以确认：**Flyline 内部没有内置任何 LLM HTTP 客户端或 SDK**，它的 `set-agent-mode` 是通过**拉起外部命令行子进程**来实现的：

- 触发方式：在命令行输入自定义前缀（如 `: 查找三天前修改过的文件`）后回车，或直接输入需求按 `Alt+Enter`。
- 数据流：Flyline 将 `"<system-prompt>\n<你的输入>"` 作为最后一个参数传给 `--command` 指定的外部程序，读取其标准输出里的 JSON 数组 `[{"command": "...", "description": "..."}]`（及 Markdown 说明）并渲染成可选命令列表。

因此两种接入方式都可以：

1. **直接接入 CLI Agent（零代码、官方默认用法）**：支持 `agy`、`claude`、`codex`、`copilot` 等命令行 Agent，例如在 `init.bash` 中配置：

   ```bash
   # 示例：接入 agy / claude / codex（按需任选其一）
   flyline set-agent-mode \
       --system-prompt "Be concise. Answer with a JSON array of at most 3 items with objects containing: command and description. Command will be a Bash command." \
       --trigger-prefix ': ' \
       --command 'claude --effort low --print'
   ```

2. **间接直接接入 LLM API（响应最快）**：正因为 `--command` 接受任意可执行命令，也可以写一个几十行的 Python/Shell 包装脚本直接请求 DeepSeek / Nvidia NIM / OpenAI 兼容接口并输出同样格式的 JSON 数组，避免启动完整 Agent 带来的冷启动耗时与多余 token 消耗。

---

## 5. 命令行拼写纠错：Typo (`yuluo-yx/typo`)

- **项目地址**：[https://github.com/yuluo-yx/typo](https://github.com/yuluo-yx/typo)
- **定位**：用 Go 从零编写的命令行自动纠错工具，用来替代长期停止维护且强依赖 Python 版本的 `TheFuck`。单二进制分发，支持 `bash`、`zsh`、`fish`、`PowerShell 7+`。
- **特点**：
  - 支持主命令、子命令、复合命令、管道，以及结合标准错误输出的运行时错误修复。
  - 能读取当前会话中的 `alias`（如 `k=kubectl`）和环境变量名纠错（如 `$HOEM` → `$HOME`）。
  - 支持通过 `typo learn` 教它记住个人习惯纠错规则（规则与历史存放在 `~/.typo`）。

### 安装与常用命令

```bash
# Linux / macOS 安装脚本（也支持 Homebrew tap 或 mise）
curl -fsSL https://raw.githubusercontent.com/yuluo-yx/typo/main/tools/scripts/install.sh | bash

# Bash 启用（写入 ~/.bashrc）
eval "$(typo init bash)"

# 诊断环境配置是否正常
typo doctor

# 交互使用：输错命令后连按两次 Esc（Esc Esc），就地替换为修正命令
# 例如：gti stauts  ──[Esc Esc]──>  git status

# 录入个人自定义纠错规则
typo learn
```

> **与 Flyline 联用提示**：Flyline 完全接管了 GNU `readline`，如果同时使用 `typo`，`typo init bash` 默认注册的 readline 按键绑定不会直接生效，需要改由 Flyline 的 `flyline key bind ... 'always=runBashCommand(...)'` 来触发，或只将 `typo` 作为命令行诊断/手动纠错辅助。

---

## 6. Bash Alias 精选参考：Awesome-Bash-Aliases

- **项目地址**：[https://github.com/ctrlaltvikas/Awesome-Bash-Aliases](https://github.com/ctrlaltvikas/Awesome-Bash-Aliases)
- **结构特点**：按功能拆分为 `aliases/00-core.aliases.bash`、`10-git.aliases.bash`、`20-docker.aliases.bash`、`30-k8s.aliases.bash`、`40-net.aliases.bash`、`50-sys.aliases.bash` 等模块，兼顾 Bash 4+/5+ 与 Zsh。建议按需挑选并合并进 `~/.bashrc`，避免整套直接 `source` 覆盖掉现有个人习惯（例如本机已有 `alias g='git status'`，而上游默认 `alias g='git'`）。

### 目录切换（来自 `00-core.aliases.bash`）

```bash
# 连续返回上级目录
alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'
alias .....='cd ../../../..'
alias ......='cd ../../../../..'

# 返回上一次所在目录
alias -- -='cd -'

# 创建目录并直接进入
mkcd() {
    if [ "$#" -ne 1 ]; then
        printf 'Usage: mkcd <directory>\n' >&2
        return 2
    fi
    mkdir -p -- "$1" && cd -- "$1"
}

# 一键跳转到当前 Git 仓库根目录
croot() {
    local root_dir
    root_dir="$(git rev-parse --show-toplevel 2>/dev/null)" || {
        printf 'Not inside a Git repository.\n' >&2
        return 1
    }
    cd -- "$root_dir"
}

# 按指定层数向上跳转（默认 1 层，如 up 3）
up() {
    local levels="${1:-1}"
    local destination=""
    case "$levels" in
        ''|*[!0-9]*)
            printf 'Usage: up [positive-integer]\n' >&2
            return 2
            ;;
    esac
    while [ "$levels" -gt 0 ]; do
        destination="../${destination}"
        levels=$((levels - 1))
    done
    cd -- "$destination"
}
```

### Git 快捷命令（来自 `10-git.aliases.bash`）

```bash
alias gs='git status --short --branch'
alias gaa='git add --all'
alias gap='git add --patch'
alias gd='git diff'
alias gds='git diff --staged'
alias gcm='git commit -m'
alias gcan='git commit --amend --no-edit'
alias gsw='git switch'
alias gswc='git switch --create'
alias grs='git restore'
alias grss='git restore --staged'
alias gfa='git fetch --all --prune'
alias glr='git pull --rebase'
alias gpu='git push --set-upstream origin HEAD'
alias gpf='git push --force-with-lease'
alias glog='git log --oneline --decorate --graph'

# 清理已经合并到默认主分支的本地分支
gbclean() {
    local default_branch
    default_branch="$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@')"
    default_branch="${default_branch:-main}"

    printf 'Scanning for local branches merged into %s...\n' "$default_branch"
    git branch --merged "$default_branch" | grep -v '^\*' | grep -v -E "^[[:space:]]*(master|main|develop|dev|trunk)$" | while read -r branch; do
        branch="${branch## }"
        [ -n "$branch" ] && git branch -d "$branch"
    done
}
```
