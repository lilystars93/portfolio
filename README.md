# 个人作品集

基于开源模板 [vcard-personal-portfolio](https://github.com/codewithsadee/vcard-personal-portfolio)（MIT 协议）修改的中文个人作品集网站，托管在 GitHub Pages。

## 页面结构

- **关于**：个人简介 + "我在做什么"
- **简历**：教育背景、工作经历、专业技能
- **作品**：项目卡片，支持按分类筛选（工作项目 / 个人项目 / 开源作品）
- **联系**：联系方式

## 如何修改内容

所有内容都在 `index.html` 里，直接用文本编辑器打开，搜索占位文字（如"你的名字"、"占位"）替换即可。

| 想改的内容 | 在 index.html 里找 |
|---|---|
| 名字、职位 | `你的名字`、`你的职位 / 方向` |
| 头像 | `assets/images/my-avatar.png`（替换同名文件） |
| 邮箱、电话、所在地、GitHub | 搜索 `your@email.com`、`138 0000 0000`、`城市，省份` |
| 自我介绍 | `关于我` 下的两段 `<p>` |
| 教育背景 / 工作经历 | `教育背景`、`工作经历` 两个 `<section class="timeline">` |
| 技能进度条 | `专业技能` 下的 `width: 80%` 等 |
| 作品卡片 | `作品` 下的每个 `<li class="project-item">`，图片放 `assets/images/` |
| 浏览器标签标题 | `<title>` |

改完后提交并推送到 GitHub，GitHub Pages 会自动更新：

```bash
git add .
git commit -m "update content"
git push
```

## 本地预览

直接双击打开 `index.html` 即可预览。
