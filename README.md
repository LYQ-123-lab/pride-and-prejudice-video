# 傲慢与偏见 · 名著讲解视频项目

《傲慢与偏见：偏见是心灵的迷雾，傲慢是灵魂的高墙》名著讲解视频的完整项目记录。网站由 GitHub Pages 托管，打开公开链接即可浏览全部文案、分镜图、配音与成片视频。

## 网页内容

- **完整成片**：约 2 分 47 秒的竖版讲解视频，可在线播放、全屏观看或下载
- **主题阐释**：标题立意、偏见 / 傲慢 / 觉醒三层主题、视频定位
- **生成步骤**：从标题主题到发布上线的 8 步完整链路，每步附展开说明
- **八段成片**：每段包含分镜图、可播放视频、解说字幕、生图提示词、视频提示词
- **剪辑配置**：40 秒分镜草稿时间轴、字幕轨、标题字幕与画面规格
- **源文件**：5 份原始剧本 / 配置文档、8 段原始配音、字幕文件可直接打开

## 目录结构

```
index.html                     展示页
assets/videos/full.mp4         完整讲解视频（02:47，H.264 + AAC）
assets/images/01.jpg ... 08.jpg   八张分镜图（9:16）
assets/videos/01.mp4 ... 08.mp4   八段动态成片（H.264，9:16）
assets/audio/01.wav ... 08.wav    八段原始配音
assets/字幕.srt                  完整成片字幕
scripts/01-title-theme.md        标题与主题
scripts/02-eight-plots.md        八段主要情节 / 完整字幕
scripts/03-image-prompts.md      画面描述与生图提示词
scripts/04-video-prompts.md      视频生成提示词
scripts/05-jianying-draft.md     剪映草稿配置方案
```

## 播放兼容性

所有 MP4 均为 H.264（yuv420p）视频 + AAC 音频，并已做 fast-start 处理（moov atom 前置），可在 Windows / macOS / Android / iOS 的主流浏览器中直接播放，支持进度拖动与全屏。

## 本地预览

在本目录执行任意静态文件服务器即可，例如：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 发布

推送到本仓库后，在 GitHub 仓库 Settings → Pages 中将 Source 设为 `main` 分支根目录，即可通过 `https://<用户名>.github.io/<仓库名>/` 公开访问。
