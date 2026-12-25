---
time_warning: false
medium_zoom: false
outline:
  - 1
  - 3
title: 文件内容批量化替换
description: 用 PowerShell 递归查找 .c 和 .h 文件，先预览要改的路径，再批量替换头文件引用。示例保留 UTF-8 文件原有的换行和 BOM。
tags:
  - 分享
  - 脚本
  - PowerShell
  - ps1
categories:
  - PowerShell
abbrlink: fca88aae
date: '2025-01-22T21:58:18+08:00'
---

我做嵌入式项目时，界面由可视化工具生成。每次重新导出，工具都会把已经改好的头文件路径写回去。比如项目需要 `#include "../custom/custom.h"`，生成的代码却是 `#include "custom.h"`。手动改一个文件很快，漏掉一个就得再编译、再找。

这篇用 PowerShell 把四条规则写进一个脚本。**第一次运行只列出会改动的文件**，确认目录和规则正确后，再加一个开关写回磁盘。

<!-- more -->

## 一、用两个文件做一次练习

PowerShell 是一个能执行命令的终端环境。把几条命令按顺序存成扩展名为 `.ps1` 的纯文本文件，就是可以反复运行的脚本。下面用 Windows 演示，脚本可在 Windows PowerShell 5.1 或 PowerShell 7 中运行。

1. 在桌面新建文件夹 `替换练习`，在里面建一个 `ui` 文件夹，再在 `ui` 里建一个 `screens` 子文件夹。
2. 在资源管理器的「查看」菜单里打开「文件扩展名」。扩展名是文件名最后一个点后面的部分。确保下面的文件叫 `main.c`，而非 `main.c.txt`。
3. 用记事本创建 `ui\main.c`，复制下面两行，按 `Ctrl + S` 保存为 UTF-8。再把这个文件复制到 `ui\screens` 下，给副本改名为 `panel.h`。

```c
#include "custom.h"
#include "lvgl/lvgl.h"
```

最终的目录如下。`Replace-Includes.ps1` 是下一步要创建的脚本，和 `ui` 平级。

```text
替换练习
├─ Replace-Includes.ps1
└─ ui
   ├─ main.c
   └─ screens
      └─ panel.h
```

::: warning 不要直接对整个项目试跑
先在这个练习目录验证。处理真实项目时，请把原文件夹备份到扫描范围之外，或用 Git 保存一份能恢复的版本。写入按文件逐个进行，中途遇到错误时，前面已经写入的文件不会自动回滚。
:::

## 二、保存完整脚本

在「替换练习」文件夹里右键新建文本文档，改名为 `Replace-Includes.ps1`。Windows 提醒更改扩展名时，核对文件名后确认。右键选择用记事本打开。

::: details 对照截图查看新建、改名和编辑的位置
![在文件夹空白处新建文本文档](/images/wjnrplhcl/0.webp)

![把文件扩展名改为 ps1](/images/wjnrplhcl/1.webp)

![通过右键菜单用编辑器打开脚本](/images/wjnrplhcl/2.webp)

![在记事本里保存脚本，截图为早期版本，代码以下方为准](/images/wjnrplhcl/3.webp)
:::

复制下面的完整代码。使用 Windows PowerShell 5.1 时，请把含中文的 **脚本文件** 另存为「UTF-8 带 BOM」，避免中文提示变成乱码。BOM 是放在文件开头的编码标记。要处理的 **源文件** 可以是带或不带 BOM 的 UTF-8。

```powershell [Replace-Includes.ps1]
param(
    [Parameter(Mandatory)]
    [string]$Folder,
    [switch]$Apply
)

$ErrorActionPreference = 'Stop'
if (-not (Test-Path -LiteralPath $Folder -PathType Container)) {
    throw "找不到文件夹：$Folder"
}

$rules = [ordered]@{
    '#include "custom.h"'     = '#include "../custom/custom.h"'
    '#include "lvgl/lvgl.h"'  = '#include "lvgl.h"'
    '#include "lv_font.h"'    = '#include "lvgl.h"'
    '#include "gui_guider.h"' = '#include "../generated/gui_guider.h"'
}
$extensions = @('.h', '.c')
$utf8 = [System.Text.UTF8Encoding]::new($false, $true)
$matched = 0

$files = Get-ChildItem -LiteralPath $Folder -Recurse -File |
    Where-Object { $_.Extension -in $extensions }

foreach ($file in $files) {
    $path = $file.FullName
    $bytes = [System.IO.File]::ReadAllBytes($path)
    if ($bytes -contains 0) {
        throw "文件含空字节，请先检查编码：$path"
    }
    try {
        $before = $utf8.GetString($bytes)
    } catch {
        throw "无法按 UTF-8 读取：$path"
    }

    $after = $before
    foreach ($old in $rules.Keys) {
        $after = $after.Replace($old, $rules[$old])
    }
    if ($after.Equals($before)) { continue }

    $matched++
    if ($Apply) {
        [System.IO.File]::WriteAllBytes($path, $utf8.GetBytes($after))
        Write-Output "已修改 $path"
    } else {
        Write-Output "待修改 $path"
    }
}
Write-Output "有改动的文件数：$matched"
```

## 三、先预览，再写入

打开「替换练习」文件夹，单击资源管理器地址栏，输入 `powershell`，按回车。在弹出的窗口输入下面的命令。`.\` 表示当前目录，`-Folder` 后面跟着要处理的文件夹。有空格的路径也可以用引号包起来。

```powershell
.\Replace-Includes.ps1 -Folder ".\ui"
```

应该看到两行「待修改」，分别指向 `main.c` 和 `screens\panel.h`，最后显示「有改动的文件数：2」。这时打开文件，内容应该还和最初一样。若看到其他目录，先停下来核对路径。

核对清单后，在上一条命令的末尾加上 `-Apply`。这个开关表示允许脚本覆盖匹配到的文件。

```powershell
.\Replace-Includes.ps1 -Folder ".\ui" -Apply
```

看到两行「已修改」后，重新打开这两个文件，确认内容都变成了下面这样。

```c
#include "../custom/custom.h"
#include "lvgl.h"
```

再运行一次不带 `-Apply` 的命令。这次应该显示 **0**。换成真实项目后，还要用编辑器比较修改前后的差异，重新编译，确认新路径确实能找到对应的头文件。

::: details 为什么旧截图里可以右键直接运行
旧脚本把目录写在了代码里，右键就能执行。现在从终端传入目录，便于复核路径，也能在窗口中保留报错信息。下面是旧版的运行入口和输出。

![旧版右键菜单中的使用 PowerShell 运行](/images/wjnrplhcl/4.webp)

![旧版脚本的完成提示](/images/wjnrplhcl/5.webp)
:::

## 四、看懂脚本，换成自己的规则

### 先选文件，再找内容

`Get-ChildItem` 列出文件夹里的内容。`-LiteralPath` 把目录名当作原文，路径中的方括号也能正确处理。`-Recurse` 会继续进入子目录，`-File` 只取文件。竖线 `|` 把结果交给 `Where-Object`，后者只保留扩展名在 `$extensions` 里的文件。

例如只处理头文件，把那一行改成 `$extensions = @('.h')`。想多处理一种文件，就在列表里追加一项。不要在扩展名前加星号，这里比较的是文件名中实际的 `.h` 和 `.c`。

### 把每条规则写完整

`$rules` 里每行等号左边是原文，右边是替换结果。`[ordered]` 让规则按书写顺序执行，后面的规则会接着处理前面的结果。先把 A 换成 B，再把 B 换成 C，原来的 A 最终也会变成 C。

`.Replace()` 按字面查找并区分大小写。文件名里的点只代表点，和 PowerShell 默认把查找式当作正则表达式的 `-replace` 不同。把 `#include` 和引号也写进规则，可以避免第二次运行时给 `custom.h` 再加一层路径。

它仍然会替换注释里完全相同的文字。多一个空格、换成尖括号或改了大小写也可能匹配不到。预览只列文件名，改规则前要先看样本里的实际写法。

### 为什么用字节读写

脚本一次读入一个完整文件，按 UTF-8 解码，替换后再编码写回。原来的换行符、文件末尾是否换行、开头是否有 UTF-8 BOM 都会随原文保留。没有变化的文件直接跳过。它适合普通源码，不适合二进制文件、混合编码目录或特别大的日志。

## 五、遇到问题时看这里

- **文件数为 0**。确认目录里有 `.c` 或 `.h` 文件，再从文件中复制一条完整的旧文本，对比大小写、空格和引号。
- **提示脚本无法运行**。检查文件扩展名和当前目录。如果系统策略禁止运行脚本，先核实来源并遵守设备的管理要求。
- **源文件编码报错**。停止写入，确认出错文件的原始编码。保留备份，再用编辑器按正确编码打开副本，确认中文正常后转存为 UTF-8。
- **只有终端提示乱码**。检查脚本本身的保存编码。Windows PowerShell 5.1 和 PowerShell 7 的默认处理不同，详见微软的 [PowerShell 字符编码说明](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.core/about/about_character_encoding)。

::: details 旧版记事本的编码选项
![脚本提示文字乱码的旧截图](/images/wjnrplhcl/6.webp)

![在另存为窗口底部找到编码选项](/images/wjnrplhcl/7.webp)

旧截图只用来定位下拉框。随意另存为 ANSI 可能丢失字符，请按上面的脚本和源文件两种情况分别处理。
:::
