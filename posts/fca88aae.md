---
time_warning: false
medium_zoom: false
outline:
  - 1
  - 3
title: 文件内容批量化替换
description: 用两个练习文件试跑 PowerShell 批量替换。先看命中清单，确认无误再写入，最后换成自己项目里的头文件和目录。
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

每次重新生成界面代码，都要把几十个文件里的 `#include "custom.h"` 改成 `#include "../custom/custom.h"`？先拿两个练习文件跑一次。你会看到每个文件里要改的两行，再把脚本用到自己的项目里。

**先记住一个开关。** 命令里不写 `-Apply` 时，脚本只列出文件名。加上 `-Apply` 才会覆盖文件。已经有脚本的话，可以直接跳到[预览和写入](#三、先预览，再写入)。

<!-- more -->

## 一、准备两个内容相同、位置不同的文件

我们要试两件事。脚本能不能找到子文件夹里的文件？连续跑两次，会不会把 `../custom/` 加两遍？在 Windows 上用 PowerShell 5.1 或 PowerShell 7 就能试。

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

## 二、把脚本放在 ui 文件夹旁边

打开「替换练习」，在空白处右键选「新建 → 文本文档」，把完整文件名改为 `Replace-Includes.ps1`。确认更改扩展名，再右键用记事本打开。现在窗口里应该是空白的。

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

回到「替换练习」文件夹，点资源管理器地址栏，输入 `powershell` 并回车。先在窗口里运行 `Get-ChildItem`。看到 `ui` 和 `Replace-Includes.ps1` 就说明位置对了。

### 第一次只看清单

先原样运行这一行，暂时不要加 `-Apply`。`.\` 指的是当前目录，`-Folder` 后面指定要扫描的文件夹。

```powershell
.\Replace-Includes.ps1 -Folder ".\ui"
```

看输出末尾。文件出现的先后顺序可以不同，路径的前半段也会随电脑变化。

```text
待修改 …\ui\main.c
待修改 …\ui\screens\panel.h
有改动的文件数：2
```

用记事本重新打开 `main.c`，第一行应该还是 `#include "custom.h"`。如果清单里出现了其他目录，回去检查 `-Folder`，先别写入。

### 第二次才写入

关掉编辑器里可能还没保存的副本。确认只会改这两个练习文件，再运行带 `-Apply` 的命令。

```powershell
.\Replace-Includes.ps1 -Folder ".\ui" -Apply
```

看到两行「已修改」后，重新打开这两个文件，确认内容都变成了下面这样。

```c
#include "../custom/custom.h"
#include "lvgl.h"
```

### 第三次检查有没有重复替换

再执行一次 `.\Replace-Includes.ps1 -Folder ".\ui"`。这次应该显示 **有改动的文件数：0**。如果还是 2，先检查新文本里是否还含有完整的旧文本。

## 四、换成自己项目里的目录和规则

例如你把 `config.h` 移进了 `include` 文件夹，只想处理 `src` 下面的 C 源文件。先另存一份脚本叫 `Replace-Config.ps1`，放在项目根目录，和 `src` 平级。把新脚本中从 `$rules =` 开始、到 `$extensions =` 那一行结束的整段替换成下面四行。

```powershell
$rules = [ordered]@{
    '#include "config.h"' = '#include "../include/config.h"'
}
$extensions = @('.c')
```

在项目根目录执行 `.\Replace-Config.ps1 -Folder ".\src"`。挑清单里一个文件，先确认从它所在的目录出发，`../include/config.h` 确实能找到头文件。子目录深浅不同，所需的相对路径可能也不同。遇到这种情况，分目录预览并分别设置规则。

确认清单正确、项目有备份后再加 `-Apply`。写完在编辑器里比较差异，最后重新编译项目，看看有没有「找不到头文件」的错误。

### 想把 .h 文件也算进去

`Get-ChildItem` 列出文件夹里的内容。`-LiteralPath` 把目录名当作原文，路径中的方括号也能正确处理。`-Recurse` 会继续进入子目录，`-File` 只取文件。竖线 `|` 把结果交给 `Where-Object`，后者只保留扩展名在 `$extensions` 里的文件。

要同时处理两种文件，把它改成 `$extensions = @('.c', '.h')`。只处理头文件就留下 `'.h'`。扩展名前要有点，不用加星号。

### 把每条规则写完整

`$rules` 里每行等号左边是原文，右边是替换结果。`[ordered]` 让规则按书写顺序执行，后面的规则会接着处理前面的结果。先把 A 换成 B，再把 B 换成 C，原来的 A 最终也会变成 C。

`.Replace()` 按字面查找并区分大小写。文件名里的点只代表点，和 PowerShell 默认把查找式当作正则表达式的 `-replace` 不同。把 `#include` 和引号也写进规则，可以避免第二次运行时给 `custom.h` 再加一层路径。

它仍然会替换注释里完全相同的文字。多一个空格、换成尖括号或改了大小写也可能匹配不到。预览只列文件名，改规则前要先看样本里的实际写法。

### 为什么用字节读写

脚本一次读入一个完整文件，按 UTF-8 解码，替换后再编码写回。原来的换行符、文件末尾是否换行、开头是否有 UTF-8 BOM 都会随原文保留。没有变化的文件直接跳过。它适合普通源码，不适合二进制文件、混合编码目录或特别大的日志。

## 五、运行结果和预期不一样

::: details 右键运行后一闪就关，怎么查看结果？
先关掉右键启动的窗口。回到脚本所在文件夹，在地址栏输入 `powershell`，按第三步输入完整命令。这样能填写目录，也能在运行完以后保留提示。

![旧版右键菜单中的使用 PowerShell 运行](/images/wjnrplhcl/4.webp)

![旧版脚本的完成提示](/images/wjnrplhcl/5.webp)
:::

- **文件数为 0**。确认目录里有 `.c` 或 `.h` 文件，再从文件中复制一条完整的旧文本，对比大小写、空格和引号。
- **提示脚本无法运行**。检查文件扩展名和当前目录。如果系统策略禁止运行脚本，先核实来源并遵守设备的管理要求。
- **源文件编码报错**。停止写入，确认出错文件的原始编码。保留备份，再用编辑器按正确编码打开副本，确认中文正常后转存为 UTF-8。
- **只有终端提示乱码**。检查脚本本身的保存编码。Windows PowerShell 5.1 和 PowerShell 7 的默认处理不同，详见微软的 [PowerShell 字符编码说明](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.core/about/about_character_encoding)。

::: details 记事本里在哪里选保存编码？
![脚本提示文字乱码的旧截图](/images/wjnrplhcl/6.webp)

![在另存为窗口底部找到编码选项](/images/wjnrplhcl/7.webp)

打开「文件 → 另存为」，在窗口底部找「编码」。给 Windows PowerShell 5.1 使用的含中文脚本选「UTF-8 带 BOM」。另存为一个新文件，确认显示正常后再使用。
:::
