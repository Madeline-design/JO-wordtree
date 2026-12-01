# 单词树（JO · Word Tree）

一个单页离线英语单词学习工具：输入任意英文单词，生成「单词树」与全中文解析卡片，支持发音、练习、生词本与间隔复习。

## 线上地址

<https://madeline-design.github.io/JO-wordtree/>

## 功能

- **单词树**：同根词族（名词/形容词/副词/动词分层）+ 近义词 + 反义词 + 复合词，漏斗形可视化；
- **单词 PK**：两词并排对比（词性、音节、词频、共有近义词、共有词根、结论式点评）；
- **发音**：点单词/音标朗读，整句朗读逐词高亮，支持英音/美音切换、跟读录音；
- **学习留存**：收藏、陌生/已掌握标记、Leitner 间隔复习（次日 / 三日 / 七日）、本周学习视图；
- **练习模式**：英→中、中→英、拼写、四选一；
- **今日一词**、**一段文字提取生词**、**生词本导出 CSV（Anki/Excel）**、学习数据 JSON 备份；
- **PWA**：可安装到桌面，离线可用。

## 数据来源与版权

| 数据 | 来源 | 许可 |
| --- | --- | --- |
| 中文释义、音标、词性、词频、词形变化、考级标签、一词多义 | [ECDICT](https://github.com/skywind3000/ECDICT) | MIT |
| 英英释义、近义词、上位词、用法例句 | [WordNet 3.0](https://wordnet.princeton.edu/)（Princeton University） | WordNet License |
| 真实例句（每词最多 3 条） | [Tatoeba](https://tatoeba.org/) | CC BY 2.0 FR |
| 精选例句、近反义兜底、固定搭配、词源小考 | 人工整理 | 随项目共享 |

> 完整版权声明见 [NOTICE.md](./NOTICE.md)。WordNet 的版权归普林斯顿大学所有，本项目保留其原始声明（见 `wordnet-data.js` 头部与 NOTICE.md）。

## 本地使用

- 直接双击打开 `index.html`（`file://` 下除「安装/离线」外功能均可正常使用）；
- 或本地起服务体验完整 PWA：`python3 -m http.server 8000`，访问 `http://localhost:8000/`。

## 安装到桌面

- **iPhone/iPad（Safari）**：分享 → 「添加到主屏幕」；
- **Android（Chrome）**：右上角 ⋮ → 「安装应用 / 添加到主屏幕」；
- **电脑（Chrome/Edge）**：地址栏右侧安装图标。

> 需通过 HTTPS（或 localhost）打开；`file://` 下不可安装。

---

由 Jo 制作，非商用学习分享用途。
