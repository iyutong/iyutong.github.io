---
time_warning: false
medium_zoom: false
outline:
  - 1
  - 3
title: 文件内容批量化替换
description: 用 PowerShell 写一个批量替换文件内容的脚本，顺便讲讲常用命令的用法。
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

## 一、介绍

最近在做嵌入式系统，UI 是用可视化工具画的。每次改完界面，我都得把生成的 C 文件放回项目里，再挨个改头文件路径。比如工具导出的是 `#include "custom.h"`，到了我的项目里就得写成 `#include "../custom/custom.h"`。

改一次倒还好，下次一导出，又全给我改回去了。索性学了点 PowerShell，写个脚本一次把它们换掉。下面把用到的几个命令拆开讲，想直接用的可以跳到[完整代码](#三、完整代码)。

<!-- more -->

## 二、代码开发

### 1. 递归查找指定扩展名的文件

先用 `Get-ChildItem` 找文件。我只想改 UI 目录下的 `.h` 和 `.c` 文件，子文件夹里的也算。

```powershell
$folder = "D:\Project\CLion\esp32s3\src\ui"
Get-ChildItem -Path $folder -File -Recurse -Include '*.h', '*.c' | ForEach-Object {
    Write-Host $_.FullName
}
```

- `-Path` 指定目录，支持通配符。后面读写具体文件时我会用 `-LiteralPath`，路径里的方括号也按普通字符处理。
- `-File` 只取文件，`-Recurse` 继续查找子文件夹。
- `-Include` 可以传多个匹配模式。要排除某些文件可以用 `-Exclude`，只按一个模式筛选也可以用 `-Filter`。
- `-Name` 只返回名称。这里还要用到完整路径，所以保留文件对象。
- `-Force` 可以列出隐藏项，这里用不到。

管道符 `|` 把找到的文件交给 `ForEach-Object`。大括号里的代码每个文件执行一次，`$_` 就是当前文件，`$_.FullName` 是它的完整路径。需要在循环前准备、循环后收尾时，还可以分别写 `-Begin`、`-Process` 和 `-End`。

### 2. 按指定编码读取整个文件

```powershell
$content = Get-Content -LiteralPath $_.FullName -Raw -Encoding UTF8
```

`Get-Content` 默认逐行读取。加上 `-Raw`，就能把包含换行符的整段文本赋给 `$content`。`-Encoding` 要和源文件的编码一致。

平时只想看文件开头或结尾，可以用 `-TotalCount` 或 `-Tail` 指定行数。看日志时我还会用 `-Wait` 等待新内容。这里要处理整个文件，直接用 `-Raw` 就够了。

### 3. 遍历替换规则

要替换的内容有好几组。我把原文放在左边，新文字放在右边，用 `foreach` 逐组处理。

```powershell
$replacements = [ordered]@{
    '原来的文字1' = '替换后的文字1'
    '原来的文字2' = '替换后的文字2'
}

foreach ($key in $replacements.Keys) {
    $content = $content.Replace($key, $replacements[$key])
}
```

PowerShell 也可以写成 `$content -replace $key, $replacements[$key]`，不过 `-replace` 会把左边当作正则表达式。比如 `custom.h` 中的点就能匹配任意单个字符。我这里要原样匹配头文件名，用区分大小写的 `.Replace()` 更省事。

### 4. 按指定编码写回文件

```powershell
Set-Content -LiteralPath $_.FullName -Value $content -Encoding UTF8 -NoNewline
```

`-Value` 是要写回的内容。刚才用 `-Raw` 读进来时，文件原有的换行符已经在字符串里了，所以加上 `-NoNewline`，免得每运行一次就多出一行。

## 三、完整代码

这是我在 ESP32-S3 项目里用的四条规则。完整脚本把扩展名单独放在 `$fileExtensions` 里，直接用 `$_.Extension` 和它比较，所以这里只写 `.h`、`.c`，不用加星号。

先备份要修改的文件，换成自己的目录、替换规则、文件类型和编码，再运行脚本。我的工程文件用 UTF-8。

```powershell
# iyutong.cn
$ErrorActionPreference = 'Stop'
$folder = "D:\Project\CLion\esp32s3\src\ui"
$replacements = [ordered]@{
    '#include "custom.h"' = '#include "../custom/custom.h"'
    '#include "lvgl/lvgl.h"' = '#include "lvgl.h"'
    '#include "lv_font.h"' = '#include "lvgl.h"'
    '#include "gui_guider.h"' = '#include "../generated/gui_guider.h"'
}
$fileExtensions = @('.h', '.c')
$encoding = 'UTF8'

Get-ChildItem -LiteralPath $folder -File -Recurse | Where-Object {
    $_.Extension -in $fileExtensions
} | ForEach-Object {
    $original = Get-Content -LiteralPath $_.FullName -Raw -Encoding $encoding
    if ([string]::IsNullOrEmpty($original)) { return }

    $content = $original
    foreach ($key in $replacements.Keys) {
        $content = $content.Replace($key, $replacements[$key])
    }
    if ($content -cne $original) {
        Set-Content -LiteralPath $_.FullName -Value $content -Encoding $encoding -NoNewline
        Write-Host "已修改 $($_.FullName)"
    }
}
Write-Host "批量替换完成！"
Read-Host -Prompt "按回车键退出"
```

::: warning 替换规则要写完整
如果只把 `custom.h` 换成 `../custom/custom.h`，第二次运行还会匹配到末尾的 `custom.h`。把前面的 `#include` 和两边的引号一起写进规则，改过的那一行就不会再被命中了。
:::

## 四、运行脚本

新建一个 `.txt` 文本文件。

![在文件夹里新建文本文档](/images/wjnrplhcl/0.webp)

重命名，把扩展名从 `.txt` 改成 `.ps1`。看不到后缀的话，先在资源管理器里勾选「文件扩展名」。

![将脚本的扩展名改成 .ps1](/images/wjnrplhcl/1.webp)

用记事本打开这个文件。

![用记事本编辑脚本](/images/wjnrplhcl/2.webp)

把[上面的完整代码](#三、完整代码)复制进去，改好路径和规则，按 `Ctrl + S` 保存。

![将脚本粘贴到记事本并保存](/images/wjnrplhcl/3.webp)

右键单击脚本，选择「使用 PowerShell 运行」。

![在右键菜单中选择使用 PowerShell 运行](/images/wjnrplhcl/4.webp)

窗口里会列出改过的文件。现在再编译项目，就不用挨个打开 C 文件改路径了。

![在 PowerShell 窗口里查看运行结果](/images/wjnrplhcl/5.webp)

## 五、补充

我第一次运行时，窗口里的中文全乱了。

![脚本里的中文显示成乱码](/images/wjnrplhcl/6.webp)

当时我在记事本的「另存为」里选了 `ANSI`，在我的中文系统上显示正常。用 Windows PowerShell 5.1 时，也可以把 **脚本本身** 保存成带 BOM 的 UTF-8。脚本的保存编码和 `$encoding` 管的是两件事，后者决定怎么读写项目里的 C 文件。

![记事本另存为窗口中的编码选项](/images/wjnrplhcl/7.webp)
