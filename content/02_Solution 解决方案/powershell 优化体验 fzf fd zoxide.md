




### 2026-12-16 更新配置 @gemini4
```
# 0. PSReadLine 跨窗口历史保存与灰字预测

Set-PSReadLineOption -HistorySaveStyle SaveIncrementally
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle InlineView

# 1. fzf 历史命令模糊搜索（Ctrl + r，读取跨窗口历史文件）
if (Get-Command fzf -ErrorAction SilentlyContinue) {
    Set-PSReadLineKeyHandler -Chord 'Ctrl+r' -ScriptBlock {
        $historyPath = (Get-PSReadLineOption).HistorySavePath
        if (Test-Path $historyPath) {
            $lines = @(Get-Content $historyPath -Encoding UTF8 -ErrorAction SilentlyContinue |
                Where-Object { $_ -and $_.Trim() -ne '' })
            [Array]::Reverse($lines)
            $cmd = $lines | Select-Object -Unique | fzf --reverse --height 40%
            if ($cmd) {
                [Microsoft.PowerShell.PSConsoleReadLine]::Insert($cmd)
            }
        }
    }
}

# 2. Tab 菜单补全与 Shift+Tab 反向补全
Set-PSReadLineKeyHandler -Key Tab -Function MenuComplete
Set-PSReadLineKeyHandler -Key Shift+Tab -Function TabCompletePrevious

# 3. zoxide 快速路径跳转
if (Get-Command zoxide -ErrorAction SilentlyContinue) {
    $zoxideInit = (zoxide init powershell 2>$null) -join "`n"
    if (-not [string]::IsNullOrWhiteSpace($zoxideInit)) {
        Invoke-Expression $zoxideInit
    }
}
```

### 2026-05-18
---
### 一、 核心工具箱配置总结

要实现高效的命令行操作，将 PowerShell 打造为个人操作系统，你需要以下配置。请将这些代码统一加入到 `$PROFILE`（执行 `notepad $PROFILE`）中：

PowerShell

```
# 1. 快捷键：Ctrl+r 进行历史命令模糊搜索 (fzf)
Set-PSReadLineKeyHandler -Chord 'Ctrl+r' -ScriptBlock {
    $cmd = Get-History | Select-Object -ExpandProperty CommandLine | Sort-Object -Unique | fzf --reverse
    [Microsoft.PowerShell.PSConsoleReadLine]::Insert($cmd)
}

# 2. 补全：Tab 键循环显示菜单列表
Set-PSReadLineKeyHandler -Key Tab -Function MenuComplete
Set-PSReadLineKeyHandler -Key Shift+Tab -Function MenuCompleteBackwards

# 3. 预测：自动显示历史路径补全
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle ListView

# 4. 跳转：激活 zoxide 快速路径导航
Invoke-Expression (& { (zoxide init pwsh) -join "`n" })

# 5. 图标：显示文件类型图标
Import-Module Terminal-Icons
```

---

### 二、 核心用例与实战演练

| **任务**   | **工具**           | **操作用例**                                        |
| -------- | ---------------- | ----------------------------------------------- |
| **快速跳转** | `zoxide`         | 输入 `z 关键词` (如 `z proj`)，自动匹配并进入你最常去的文件夹。        |
| **历史查询** | `fzf`            | 按 `Ctrl + r` 调出搜索框，输入指令片段，上下键选中并回车直接重用。         |
| **路径补全** | `Tab`            | 输入 `cd` 后按 `Tab`，在弹出菜单中循环查看当前目录下的子文件夹，Enter 确认。 |
| **自动预测** | `PSReadLine`     | 尝试输入之前打过的命令开头，直接按 **右箭头 `→`** 一键补全完整命令。         |
| **视觉识别** | `Terminal-Icons` | 执行 `ls` 或 `dir`，查看带彩色图标的文件列表，快速区分文件类型。          |
**Oh My Posh** 是一个终端主题/提示符美化工具（prompt theme engine）。它把命令行前面的提示符（显示当前目录、Git 分支、时间、错误码等）变成可高度定制的样式，支持 Windows PowerShell、CMD、WSL、macOS、Linux 等几乎所有终端。你可以把它理解成“终端的化妆品”。

---

> 各给出几个用例, 让我学用体验.

---

```
### 一、 快速跳转（使用 `zoxide`）

传统的 `cd` 需要输入完整路径，现在用 `z` 配合模糊匹配。

- **场景**：你最近在桌面（Desktop）里处理过一个叫 `projects` 的文件夹，下次进去：    
    - 直接输入：`z proj`        
    - `zoxide` 会智能识别这是你最常去的那个 `projects` 文件夹，自动跳转。        
- **对比**：无需再输入 `cd C:\Users\Name\Desktop\projects`，直接用关键词“跳转”。
    
---

### 二、 历史回溯与参数修正（使用 `fzf` + `PSReadLine`）

不需要背诵复杂的命令行参数，只记核心词。

- **场景**：你需要运行一个之前用过的复杂命令（比如 Git 的远程推送），只记得包含 `push`：    
    - 按下 `Ctrl + r`，输入 `push`。        
    - `fzf` 列出所有包含 `push` 的历史记录，用方向键选择，回车，直接回到输入框。        
- **场景**：输入命令时，`PSReadLine` 灰字提示了你上一次打的 `ipconfig /flushdns`：    
    - 输入 `ip`，看到后面灰色的 `/flushdns`。        
    - 直接按 **右箭头 `→`**，整行命令瞬间自动补全，按回车即可。        

---

### 三、 目录概览与视觉识别（使用 `terminal-icons` + `ls`）

用图形直观地判断文件类型，避免对着一堆文字瞎找。
- **场景**：进入一个包含代码、文档和图片的文件夹：    
    - 直接输入：`ls` (或 `dir`)        
    - 你看到的不再是乏味的文字列表，而是带有 **彩色图标** 的列表（比如 `.py` 显示 Python 图标，`.pdf` 显示 PDF 图标）。        
- **体验**：一眼就能扫出哪个是代码文件，哪个是配置文件，无需阅读后缀名。
    
---

### 四、 混合场景：一次高效操作流程

假设你要处理一个名为 `work` 的文件夹里的 Python 项目，并清理缓存：
1. **跳转**：输入 `z work` -> 回车（进入文件夹）。    
2. **查看**：输入 `ls` -> 查看目录结构（带图标的清晰列表）。    
3. **搜索历史**：发现需要清理缓存的命令（比如 `rm -rf __pycache__`），但记不清全称了 -> 按 `Ctrl + r` -> 输入 `cache` -> 选中并执行。
```    

---

>z 怎么用 再多说

```
`z` (通过 `zoxide` 实现) 的核心逻辑是：**它不在乎你的路径深度，它只在乎你“去过哪里”以及“去得有多频繁”。**

---
#### 1. 模糊跳转（最常用）
如果你有一个文件夹 `C:\Users\YourName\Documents\Development\PythonProjects\web-crawler`，你不需要输入路径。
- **操作**：输入 `z crawl` 或者 `z web`    
- **效果**：`zoxide` 会在它记录过的路径里找包含 `crawl` 的文件夹，直接跳转。    
#### 2. 多重模糊跳转（进阶）
如果你有两个文件夹都包含 `proj`，一个是 `Documents\proj`，一个是 `Desktop\old-proj`。
- **操作**：输入 `z proj`    
- **效果**：它会默认跳转到你权重最高（去得最频繁）的那个路径。如果跳错了，继续输入 `z proj old` 即可精准定位。    
#### 3. 查看它记住了什么
你想知道 `z` 到底记住了哪些路径？
- **操作**：输入 `z -l`    
- **效果**：它会列出所有记录，左边是“权重分”（去得越多分越高），右边是路径。
- **不要用 `z` 路径补全**：`z` 只能跳转，不能像 `cd` 那样按 `Tab` 键列出子文件夹。如果你想进入当前文件夹下的某个具体文件，依然用 `ls` 看一眼，然后 `cd` 或者继续 `z`。
```
    

>重置 $profile 而不重启terminal
```
. $PROFILE
```

