# 波的插件源

jinsb 的插件源（JS 脚本插件），在 jinsb 里点「源」→「+」→ 粘贴下面这个地址：

```
https://abs571.github.io/jinsb-source
```

## 插件

| 插件 | 作用 |
| --- | --- |
| AppData 1.1.1 | 长按图标看应用数据：清缓存、清数据、改角标、重置权限、容器与 App Groups（作者 ZYN，JS 重写自 Fouad Raheb 的 AppData） |
| Atria Lite 0.4 | 主屏布局：列数行数、图标大小、边距、Dock、隐藏名字、问候语+天气（作者 Skylo；注入前先关内置 Atria、删 GridSize、重开 SpringBoard） |
| BatteryBuddy 0.2 | 状态栏电池小脸：开心/平淡/难过，充电显示插头（原作者 Alexandra、Neil Sardesai，Skylo 移植，GPLv3） |
| ClearDock 1.0 | 去掉浮动 Dock 背后的玻璃（iPhone Duo、iPad） |
| LabelFade 1.0 | 淡化或隐藏主屏幕图标下的名字 |
| Lunajin 0.2 | 锁屏三行小字时钟：日期、时间、电量（作者 Skylo） |
| NoPageDots 1.0 | 隐藏主屏幕页面小圆点 |

源文件用 jinsb 官方 `tools/make_source.py` 从 `source_template` 打包，`repo.json` 里每个包都带 SHA-256 校验。
