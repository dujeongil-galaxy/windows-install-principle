> 语言：**中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# Windows 安装原理 · windows-install-principle

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

「重装系统时，你不知道的那些事」：一页讲透 Windows 到底是怎么被装上去的——从主板固件、启动 U 盘、Windows PE，到分区表、文件系统，以及装完系统后多出来的那几个保留分区。

## 在线访问

- 页面：https://dujeongil-galaxy.github.io/windows-install-principle/
- 仓库：https://github.com/dujeongil-galaxy/windows-install-principle
- 站点地图：https://dujeongil-galaxy.github.io/windows-install-principle/sitemap.xml

## 页面讲了什么

1. **Windows 不只是桌面和任务栏** —— 操作系统与应用各管什么
2. **开机那一刻，先跑起来的不是 Windows** —— 主板固件、CPU 取指、开机自检（POST）、启动顺序
3. **启动 U 盘：固件只认约定好的位置** —— ISO 是什么、UEFI 约定的启动路径
4. **安装程序跑在 PE 里** —— PE 被加载到内存中运行，像搬新家先请师傅进门
5. **分区：在一块连续存储空间上画边界** —— 这条线画在哪、分区表怎么记下来
6. **分好区，还不能直接存照片** —— 文件系统负责什么、整条链路上的位置
7. **装完系统多出的几个小分区** —— WinRE 恢复分区等保留分区的用途
8. **一次完整安装依次发生了什么** —— 流程梳理 + 关键术语速查

## 技术说明

- 单文件静态页：全部内容在 `index.html`，样式内联，无外部 JS/CSS 框架依赖
- 无统计脚本、无第三方跟踪、无 Cookie
- 已内置 canonical、robots、Open Graph / Twitter 卡片、TechArticle 结构化数据（JSON-LD）
- `sitemap.xml` 收录唯一页面
- 支持键盘导航（skip-link）、打印样式、手机端导航横滚

## 目录结构

```
windows-install-principle/
├── index.html      # 全部页面内容（HTML + 内联 CSS）
├── sitemap.xml     # 站点地图
├── README.md       # 中文（默认）
├── README.en.md    # English
├── README.ja.md    # 日本語
└── README.ko.md    # 한국어
```

## 本地预览

直接双击 `index.html` 即可；或在目录内起一个静态服务：

```powershell
python -m http.server 8000
# 浏览器打开 http://localhost:8000/
```

## 语言与维护

- 默认中文，其余语言通过页首的语言链接切换
- README 任一语言更新，其余三语必须同步翻译，不允许只改中文源文、让译文停在旧版本
- 本站已收录进根站友链：https://dujeongil-galaxy.github.io/