# Intelligent Marine Energy Lab — Website

实验室官网（初级版）。单文件静态站点，无依赖，可直接托管。

## 结构

```
Intelligent-Marine-Energy-Lab/
└─ index.html    全部内容（HTML + CSS + JS 内联）
```

## 本地预览

双击 `index.html`，或在目录下起服务器：

```powershell
python -m http.server 8000
# 打开 http://127.0.0.1:8000
```

## 页面结构

| 区块 | 内容 |
|---|---|
| Nav | 顶部导航（Research / Applications / About / People / News / Join Us） |
| Hero | 主视觉标题 + 实验室定位 + 两个按钮 |
| Research | 四个研究方向：能量捕获、转化、储存、系统调控 |
| Applications | 四类应用：水面舰艇、水下潜航器、深海探测器、救援器 |
| About | 实验室简介 + 数据卡片 |
| People | 团队成员（占位，需替换） |
| News | 动态（占位，需替换） |
| Join Us | 加入我们 + 联系方式 |

## 需要替换的占位内容

1. **People** 区块的 4 个成员卡片 —— 现在是通用占位（Principal Investigator / Postdoc / PhD / Graduate Student），需替换成真实姓名、职位、方向，可加照片
2. **News** 区块的 3 条动态 —— 现在是占位文案
3. **联系邮箱** `contact@imel-lab.org` —— 改成真实邮箱
4. **统计卡片**（4 / 4 / ∞ / 1）—— 可换成真实数字（成员数、论文数、项目数等）

## 配色

主色在 `:root`：
- `--ink: #0a1a2f` 深蓝（导航、Hero）
- `--accent: #0f7d6c` / `--accent-2: #16a085` 青绿（强调）
- `--bg: #f5f8fb` 浅灰底

换色只需改这几个变量。

## 发布到 GitHub Pages

```powershell
cd "$env:USERPROFILE\Desktop\Intelligent-Marine-Energy-Lab"
git init
git add .
git commit -m "init: Intelligent Marine Energy Lab website"
git branch -M main
git remote add origin https://github.com/yunliu930/intelligent-marine-energy-lab.git
git push -u origin main
```

然后在仓库 Settings → Pages，Source 选 `main` / `(root)`，即可访问：

`https://yunliu930.github.io/intelligent-marine-energy-lab/`

## 后续可加

- 团队成员真实照片（images/ 目录）
- 论文发表列表（Publications）
- 仪器设备展示
- 中英文双语切换
- 实验室合照 hero 背景图
