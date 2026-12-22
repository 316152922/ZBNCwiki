# ZBNCwiki

基于开源静态文档框架 [**Zensical**](https://zensical.org/) 搭建的文档站点。内容以 Markdown 编写，支持本地预览，并通过 GitHub Actions 自动部署到 GitHub Pages。

> 本项目使用了 Zensical 开源软件，Zensical 由其原作者及社区维护。更多介绍、配置说明与官方文档请访问官网：<https://zensical.org/>

## 目录结构

```
ZBNCwiki/
├── docs/                  # 所有 Markdown 文档（站点页面）
├── zensical.toml          # Zensical 站点配置文件
├── requirements.txt       # Python 依赖清单
├── .gitignore
└── README.md
```

## 环境要求

- Python 3.10 及以上版本
- pip 包管理器

## 本地运行

### 1. 克隆仓库

```bash
git clone <仓库地址>
cd ZBNCwiki
```

### 2. 创建并激活虚拟环境

**Windows（CMD / PowerShell）：**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux：**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

> 如果 `requirements.txt` 尚未生成，可先执行 `pip install zensical`，再用 `pip freeze > requirements.txt` 固化版本。

### 4. 启动本地预览

```bash
zensical serve
```

启动后访问：<http://localhost:8000/>，修改 `docs/` 下的 Markdown 文件会自动刷新预览。

## 编写文档

- 页面内容统一放在 `docs/` 目录下，使用 Markdown 编写；
- 站点导航、标题、主题等配置在 `zensical.toml` 中修改；
- 新增页面后，记得在配置文件中注册对应的导航条目。

## 提交与部署

1. 本地修改完成后提交到仓库：

```bash
git add .
git commit -m "更新文档"
git push
```

2. 推送至 `master` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages，线上站点实时更新。

## 常见问题

| 问题 | 解决办法 |
| --- | --- |
| `zensical: command not found` | 未安装依赖，先激活虚拟环境并执行 `pip install -r requirements.txt` |
| `ModuleNotFoundError: No module named 'xxx'` | 缺少对应插件包，在虚拟环境中 `pip install xxx` 后重新生成 `requirements.txt` |
| 无法创建虚拟环境（`ensurepip is not available`） | Ubuntu/Debian 先执行 `sudo apt install -y python3-venv python3-pip` |
| 页面样式/资源缺失 | 检查自定义主题、静态资源文件是否已一并提交到仓库 |

## 相关链接

- Zensical 官网：<https://zensical.org/>
- Zensical 入门文档：<https://zensical.org/docs/get-started/>

## 说明

- 本地虚拟环境目录 `.venv/` 不提交到 Git，依赖统一通过 `requirements.txt` 安装；
- GitHub Pages 线上站点由 Actions 自动构建，不依赖本地环境。
