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

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
