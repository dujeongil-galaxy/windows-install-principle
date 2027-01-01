> Language: [中文](README.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

# Windows Install Internals · windows-install-principle

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

"The things you never knew about reinstalling Windows": a single page that explains, end to end, how Windows actually gets onto a disk — from motherboard firmware and the bootable USB stick, through Windows PE, partition tables and file systems, down to the extra reserved partitions left behind after installation.

## Live

- Page: https://dujeongil-galaxy.github.io/windows-install-principle/
- Repository: https://github.com/dujeongil-galaxy/windows-install-principle
- Sitemap: https://dujeongil-galaxy.github.io/windows-install-principle/sitemap.xml

## What the page covers

1. **Windows is more than a desktop and a taskbar** — what the OS manages vs. what applications manage
2. **At power-on, Windows is not the first thing that runs** — motherboard firmware, CPU instruction fetch, POST, boot order
3. **The bootable USB stick: firmware only looks where the spec says** — what an ISO is, the UEFI-mandated boot path
4. **The installer runs inside PE** — PE is loaded into memory, like letting the movers in before you move house
5. **Partitions: drawing boundaries on a contiguous block of storage** — where the boundary is drawn and how the partition table records it
6. **A partitioned disk still cannot store photos** — what the file system is responsible for, and where it sits in the chain
7. **The small extra partitions created during installation** — what WinRE and other reserved partitions are for
8. **What happens in order during a full installation** — a walkthrough plus a key-terms cheat sheet

## Technical notes

- Single-file static page: everything lives in `index.html`, styles are inlined, no external JS/CSS framework
- No analytics, no third-party tracking, no cookies
- Ships with canonical, robots, Open Graph / Twitter cards and TechArticle structured data (JSON-LD)
- `sitemap.xml` lists the single page
- Keyboard navigation (skip link), print stylesheet, horizontal-scrolling mobile nav

## Repository layout

```
windows-install-principle/
├── index.html      # the entire page (HTML + inline CSS)
├── sitemap.xml     # sitemap
├── README.md       # 中文 (default)
├── README.en.md    # English
├── README.ja.md    # 日本語
└── README.ko.md    # 한국어
```

## Local preview

Just open `index.html` directly, or serve the folder statically:

```powershell
python -m http.server 8000
# then open http://localhost:8000/
```

## Languages & maintenance

- Chinese is the default; other languages are reachable via the language links at the top
- Whenever any README is updated, all four languages must be translated in sync — never update Chinese alone and leave translations stale
- This site is listed in the root site's friend links: https://dujeongil-galaxy.github.io/

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
