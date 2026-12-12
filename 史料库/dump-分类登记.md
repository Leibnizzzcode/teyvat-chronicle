# Dump 分类登记（AnimeGameData 7.2.0）

> 建立日期：2026-12-12
> 用途：原神解包数据（dump）与史料库之间的**登记表**——哪份文件属于哪类（史料类／玩家交互类＋小故事类），史料类再按"哪里＋什么时候"标注。dump 原始文件**只读不动**，本表是唯一的加工层。
> 两分标准：文本是否陈述"提瓦特世界过去发生的事"（历史事件、人物、制度、地理沿革）——是＝史料类；只涉玩法、当前人际、系统说明、或与提瓦特史实无关的架空小故事＝玩家交互类／小故事类。

---

## 一、数据来源与致谢

- **数据来源**：[DimbreathBot/AnimeGameData](https://github.com/DimbreathBot/AnimeGameData)（GitHub），《原神》客户端解包数据，版本 **7.2.0**（2026-11-12 更新）。
- **致谢**：感谢 AnimeGameData 的创建与维护者，以及其前身 **GenshinData**（Dimbreath 一系，含 [yuanwenjian/GenshinData](https://github.com/yuanwenjian/GenshinData) 等镜像）的作者与维护者们长期的数据整理工作。本项目仅在其成果上做史料学加工。
- **版权**：全部游戏文本版权归米哈游所有；本项目按既有定位（非商业同人研究，引文用于史料辨析与评论）使用，转载引用请保留上述出处。
- **本地位置**：`D:\wwwdownload\AnimeGameData-main\AnimeGameData-main\`（不在项目目录内；如移动请更新本表）。

## 二、五个文件夹的身份

| 文件夹 | 体量 | 是什么 | 与本项目的关系 |
|---|---|---|---|
| `TextMap\` | 1.3GB（17 语种） | 全文本哈希表（hash→文本） | 简体 `TextMapCHS.json` 是〔原〕级引文的查证底本 |
| `ExcelBinOutput\` | 321MB，2279 张表 | 结构化数据表 | 书籍/任务/装备/怪物/角色/地理等表的清单与字段 |
| `BinOutput\` | 2.3GB，12 万文件 | 任务对白原始数据（`Quest\` 4543 个任务 JSON） | 一手对白的所在；每句台词带 TextMap hash |
| `Readable\` | 58MB，2.9 万文件 | 书籍全文（`CHS\`＝简体） | 书籍类史料的全文底本 |
| `Subtitle\` | 7MB，4839 文件 | 过场 CG 字幕（.srt，含简体） | 过场对白的一手文本 |

## 三、ExcelBinOutput 初步分类（按表名前缀，2279 张）

| 类 | 张数 | 说明 |
|---|---|---|
| 史料-书籍 | 2 | BooksCodexExcelConfigData（书单）、BookSuitExcelConfigData |
| 史料-任务 | 65 | Quest*、Chapter*、Dialog*、Subtitle* 等 |
| 史料-装备故事 | 23 | Weapon*、Reliquary*（圣遗物）等 |
| 史料-角色 | 33 | Avatar*、Constellation*、Talent*、Fetter* 等 |
| 史料-怪物 | 46 | Monster*、AnimalCodex* 等 |
| 史料-地理制度 | 12 | City*、WorldArea*、Region* 等 |
| 玩法/系统（其余） | 2098 | Ability*、Activity*、Battle*、UI* 等——归"玩家交互类"，不入史料 |

> 注：本分类系表名规则初筛，个别表可能跨界（如部分 Activity 表含活动剧情文本），细分时以内容复核为准。

## 四、地区线索（已可程序化标注）

### 1. 任务对白：`BinOutput\Quest\*.json` 的 chapterId

- 4543 个任务 JSON 共出现 **421 个 chapterId**，全部可在 `ChapterExcelConfigData.json` 查到；
- 章节表自带地区图标字段 `chapterIcon`：`Mengde`＝蒙德、`LiYue`＝璃月、`Inazuma`＝稻妻、`Sumeru`＝须弥、`Fontaine`＝枫丹、`Natlan`＝纳塔、`Snezhnaya`＝至冬；角色头像类（如 `UI_ChapterIcon_Layla`）＝传说任务章，`Common`＝通用；
- **地区标签程序化可行**；时间（纪年）须读文本，能定标年份、不能定标"年代不明"。

### 2. 字幕：`Subtitle\CHS\*.srt` 文件名地区前缀

| 前缀 | 数量 | 地区（待统一映射表） |
|---|---|---|
| Cs_Fontaine | 44 | 枫丹 |
| Cs_Natlan | 43 | 纳塔 |
| Cs_Sumeru | 42 | 须弥 |
| Cs_NodKrai | 42 | 诺德克莱（至冬相关，待考） |
| Cs_Inazuma | 25 | 稻妻 |
| Cs_LiYue | 22 | 璃月 |
| Cs_Mengde | 6 | 蒙德 |
| Cs_LY | 4 | 璃月（缩略） |
| Cs_LQ | 5 | 璃月（缩略） |
| Cs_MD | 14 | 蒙德（缩略） |
| Cs_FD | 5 | 枫丹（缩略） |
| Cs_ZD | 19 | 至冬（缩略，待考） |
| Cs_NK | 9 | 纳塔（缩略，待考） |
| Cs_Activity | 7 | 活动（待考） |
| other | 24 | 待逐条看 |

## 五、书籍清单（Readable\CHS，1945 文件）

- 命名两种：`BookN.txt`（1284 个，编号式）＋ 有名文件（661 个，如 `AmborLicense.txt`）。
- **待建映射**：BookN → 书名，经 BooksCodex（id→materialId）→ MaterialExcelConfigData（nameTextMapHash）→ TextMapCHS 可程序化生成书名单，下一步建"书名单.csv"再逐书两分。

## 六、同步流程（游戏版本更新时）

1. 原神更新后，从 [AnimeGameData 仓库](https://github.com/DimbreathBot/AnimeGameData) 拉取新版 dump（raw.githubusercontent 直连可用；github.com 主站克隆在本机网络下不可用）；
2. 与本地旧版 dump 做文件级 diff，得改动清单；
3. 按本登记表把改动条目更新进 `史料库\` 对应国别文件与编年——**这同时是"版本差异物证"的生产线**（须弥卷已有 2 处物证先例）；
4. 更新本表版本号与登记。

## 七、待核清单

1. `chapterTitleTextMapHash` 与 TextMapCHS 键集存在部分不匹配（样例 hash 67026961 未命中），hash 编码约定（有符号/无符号、进制）待查——不影响地区标注，影响章节名显示；
2. 字幕同地区多种前缀（LiYue/LY/LQ 等）需统一映射表；
3. BookN → 书名映射表待生成；
4. ExcelBinOutput 表名初筛的跨界表需抽样复核。

## 八、下一步（全量细分待办）

- [x] 生成书名单并两分（史料类／小故事类），史料类标地区＋时间——**已完成，见 §九**
- [ ] 史料类 424 本中 185 本"年代不明"者，逐本读文补时间标注
- [ ] Quest 对白按 chapterId 标地区（映射表已生成：`素材\原始素材\_chapter_region.tsv`，436 章），抽样核对时间线索
- [ ] 字幕已按前缀标地区（`素材\原始素材\_subtitle_region.tsv`，321 条；28 条待考）
- [ ] 将细分结果回填 `史料库\索引.md`

---

## 九、书籍两分结果（Readable\CHS，1945 本；2026-12-12 四路子代理分判）

| 类 | 数量 |
|---|---|
| 史料类 | 424 |
| 交互小故事类 | 1319 |
| 待复核 | 202 |

**史料类地区分布**：

| 地区 | 数量 |
|---|---|
| 须弥 | 76 |
| 纳塔 | 75 |
| 蒙德 | 56 |
| 至冬 | 54 |
| 璃月 | 50 |
| 枫丹 | 41 |
| 稻妻 | 30 |
| 不明 | 19 |
| 通用 | 14 |
| 坎瑞亚 | 5 |
| 白夜国（渊下宫） | 4 |

**史料类时间标注**：年代不明 185、古代 90、居尔城时代 27、魔神战争时期 26、上古时期 19，其余为零散年代（旧贵族时代、三月时代、漆黑灾厄、雷穆利亚以前等）——**"年代不明"为主，印证项目"不硬编"的体例：时间以读文为准，摘要定不了的先标不明**。

**待复核 202 条**：三类原因——摘要为残句/纯图片占位、童话文体但含神话元素（如《白之公主》系列 Book29~35）、仅有人名/名录的装备故事（Relic150xx、Weapon 系列、Wings140006/140010）。完整清单与全部分类在本地 `素材\原始素材\_book_class_all.tsv`（1945 行，不入库）。

**优先复核建议**（残句但落在史料密集区段，补全摘要后大概率升级史料类）：Book29~35（白之公主）、Book100 区段（至冬编年史）、Book1000~1002（"盗火以来的第三个千年"系）、Book1030~1056 区段（归终四诫/璃月魔神战争）、Relic15018~15048 系列（稻妻刀工与圣遗物）。
