# 2026-09 新闻稿件来源与处理记录（News sources — September 2026 launch pack）

- 来源目录：`docs/support docs/V2/`（商会 2026-09-05 / 09-07 提供；**未跟踪、已在 `.gitignore` 中忽略**，其中含个人联系方式与银行资料，不得提交到公开仓库）。
- 稿件源文件：`content/news/<slug>.md`（上线种子的编辑源，扁平 front matter + `<!-- body:zh -->` / `<!-- body:en -->`）。
- 生成物（勿手改）：`supabase/migrations/20260910120000_v2_news_content.sql`。重新生成：`node scripts/content/build-news-seed.mjs`（`--check` 仅校验）。
- 图片：`scripts/content/prepare-news-media.py`（Pillow + olefile）从 DOCX/DOC 抽出，按文档顺序编号，长边 ≤ 1600 px、JPEG q82、去 EXIF；封面 `cover.jpg` 为 2:1 居中裁切。输出 `public/news-media/<slug>/`，**随仓库发布**：数据库中以前导斜杠路径引用（`/news-media/<slug>/NN.jpg`），`imageUrl()` 当作站点资源解析。**无需上传 Storage**；之后通过后台 CMS 上传的图片仍走 `media` 桶（无前导斜杠的对象路径）。
- 上线状态：8 篇全部已发布，`20260910120000` 已随其余三份迁移应用。此后文章正文在后台 CMS 维护，`content/news/*.md` 只是上线种子，不再回写。
- 英文全文均为译稿（依据商会中文原文），**待商会审定**；机构名在中文正文照录原文（大洋洲工商业委员会／OBC／大洋洲商会），英文统一为 Oceania Business Council。
- 微信公众号 5 条链接在开发环境被拦截无法读取，按文件名与内容与下列稿件对应；澳洲新报链接可读。

| # | slug | 中文标题（来源原文／拟题） | 事件日期 | 分类 | 行业标签 | 来源 | 图片 | 状态 / 待商会补充 |
|---|---|---|---|---|---|---|---|---|
| 1 | `oceania-business-council-2026-agm-melbourne`（已有行，更新） | 聚势谋远 共谱新篇 —— 大洋洲工商业委员会（OBC）2026年度会员大会盛大召开 | 2026-05-01（`published_at` 保留远程原值 2026-05-27） | 商会动态 | — | 大洋洲商会新闻(1).docx（官方全文） | 33 张，按原文顺序；封面取第 1 张 | 已发布（置顶）。替换原英文 Wix 稿译文；英文正文为官方中文稿译文。原文中「李扬／李杨」两种写法照录。 |
| 2 | `ningxia-ccpit-melbourne-business-matching` | 双向奔赴，共拓蓝海｜中澳商务对接交流会圆满落幕 | 原稿只写「近日」，未注明日期 | 活动预告回顾 | business-services | 双向奔赴…(1).docx（商会视角） | 无 | 已发布。**`published_at` 用站点发布日期 2026-09-10**（来源无日期，不虚构）；商会给出准确日期后在后台更正。待补现场照片。澳谧之泉版（公众号文章三）仅作核对。 |
| 3 | `shanghai-changning-visit-ai-manufacturing` | 大洋洲商会代表团长宁行：咖啡机器人、智慧港口与战略合作共绘合作新蓝图 | 2025-12-13（**年份为推断**：提炼稿写 2024-12-13，照片文件名 2025-12-14，紧接 12-11 北京行程） | 商会动态 | tech-innovation | 长宁行(1).docx | 3 张；封面取签约照（第 3 张） | 已发布。年份待商会确认；图注为编辑拟写。 |
| 4 | `shanghai-nanhongqiao-chamber-visit` | 大洋洲工商业委员会代表团访问上海南虹桥商会 共拓国际合作新空间 | 2025-12-05 | 商会动态 | — | 南虹桥…(1).doc（旧版 .doc，图片自 OLE Data 流抽出） | 4 张；.doc 无图片锚点，位置与图注为编辑安排 | 已发布。图片位置／图注待商会确认。 |
| 5 | `china-agricultural-university-wafi-cooperation` | 深化农食合作 共促健康未来：大洋洲工商业委员会与中国农业大学共商WaFi平台合作新篇章 | 2025-12-11 | 商会动态 | health | 农业大学(1).docx | 无 | 已发布。待商会补充现场照片。 |
| 6 | `beijing-poly-art-cultural-cooperation` | （拟题）大洋洲工商业委员会与保利艺术教育共商中澳人文艺术合作 拟共同策划2026年悉尼春节联欢晚会 | 2025-12-11 | 商会动态 | culture-arts | 新闻提炼(1).docx（约 180 字） | 无 | 已发布（短讯）。待商会补充全文与照片。 |
| 7 | `lishui-pharma-conference-ccpit-agreement` | （拟题）大洋洲工商业委员会率团参加第十九届成长型医药企业发展大会 与丽水市贸促会签署战略合作协议 | 2025-11-23 | 商会动态 | health | 新闻提炼(1).docx（约 200 字） | 无 | 已发布（短讯）。待商会补充全文与照片。 |
| 8 | `tcm-health-industry-promotion-mid-year-reception-2025` | （拟题）中医药大健康产业推荐会暨工商会年中酒会在墨尔本世贸中心举行 | 2025-08-08 | 活动预告回顾 | health | 澳洲新报 2025-08-12 报道（第三方，仅作事实依据，正文为自撰摘要，`source_url` 指向原文） | 无（报纸照片有版权，不使用） | 已发布。待商会提供自有稿件与照片。同日活动另作一条已结束活动记录（`events` 行 `tcm-health-industry-reception-2025`）。 |

## 未采用的稿件

| 文件 | 原因 |
|---|---|
| 公众号文章一(1).docx（台州代表团，澳谧之泉视角） | 远程已有 `taizhou-delegation-visits-melbourne-cooperation`；本稿含大量该公司宣传语，仅作细节参考，不发布（裁决 D3）。 |
| 公众号文章二(1).docx（年会，澳谧之泉视角） | 同一事件已用商会官方全文；照片重复，不发布。 |
| 公众号文章三(1).docx（宁夏对接会，澳谧之泉视角） | 同一事件已用商会视角稿；不发布。 |

## 已有文章的调整（随 `20260902121000` §9 一并应用）

- `7th-world-traditional-medicine-forum-melbourne`、`world-traditional-medicine-forum-preparatory-meeting`、`melbourne-australia-china-health-expo-tcm-forum-2025` → 行业标签 `health`。
- `taizhou-delegation-visits-melbourne-cooperation`、`obc-delegation-visits-liaoning-ccpit`：分类由「中澳经贸合作」（`122000` 起为历史分类）改为「商会动态」，以免上线后落在不作为页签的历史分类里；商会如有异议可在后台改回。
- `events.world-traditional-medicine-forum-2025` → 标签 `health`；新增已结束活动 `tcm-health-industry-reception-2025`（2025-08-08，墨尔本世贸中心）。

## 编辑规则摘要

- 中文正文照录来源（仅修正导出产生的空格／转义），历史机构名不改写、不加注；标题为来源原文；来源没有标题时由编辑拟题，在上表「中文标题」列以（拟题）标出。
- 摘要为编辑撰写（≤160 字／≤60 词），机构名用「大洋洲工商业委员会／Oceania Business Council」。
- 渲染器限制：段落、`##`／`###`、`- ` 列表、加粗、独占一行的 `![图注](路径)` 图片；无链接、有序列表、HTML。
- 静态检查器（`scripts/check-static-output.mjs`）禁止：`待补充`、`TODO`、`Lorem ipsum`、`X,XXX`、`$X,XXX`、`{字母…}`、`{{`、`${`；正文首个标题须为 `##`。
- 第三方报道只写事实摘要，不引用原句、不用其照片。

## 上线后新增稿件

上线后的稿件直接写入生产库（后台 CMS 或 SQL），不进 `content/news/` 种子、不生成迁移；仅在此登记来源与处理方式。

| slug | 中文标题 | 事件日期（`published_at`） | 分类 | 来源 | 图片 | 备注 |
|---|---|---|---|---|---|---|
| `yiwu-delegation-trade-cooperation-forum` | 深化双向贸易合作，共拓国际市场机遇（副标题：大洋洲工商业委员会与义乌市政府代表团举行经贸合作座谈会暨合作协议签署仪式） | 2026-11-04（页面显示日期按秘书处要求用活动当天；实际上线为 2026-11-06） | 商会动态 | 秘书处提供的《义乌代表团经贸合作新闻稿_修改版.docx》；文末「参加人员名单」由秘书处另行提供（24 人，义乌方在前） | 6 张，秘书处提供的 HEIC 原图，顺序与图注同 DOCX；封面取合影（第 1 张） | 中文按 DOCX **逐字发布**：主标题 → `title_zh`，副标题 → `summary_zh`（文章页导语位置），正文、小标题与图注 → `body_zh`，未另写摘要。英文为译稿，机构与人名英文依据会议中英双语议程，**待商会审定**；陆超、柯卫两位的英文姓名与单位为直译。 |
| `bruce-atkinson-delegation-visits-zhejiang-ccpit` | 大洋洲工商业委员会主席布鲁斯·阿特金森率团拜访浙江省贸促会 | 2026-09-21 | 商会动态 | 秘书处提供的《新闻通稿_浙江贸促会 (配图版).docx》（2026-11-09 交付） | 2 张，随 DOCX 内嵌（1262×583、1080×750，无更高清原图）；封面取座谈会现场照的 2:1 裁切 | 正文照录 DOCX；「新闻通稿」抬头、发稿机构与日期行、「（完）」为通稿格式，不入正文；摘要为编辑撰写。英文为译稿，**待商会审定**。 |
| `obci-delegation-china-tour-2025` | 大洋洲工商业委员会代表团中国行 | 2025-07-11（公众号发布日；文中各站 2025-06-04 至 06-20） | 商会动态 | 公众号「澳大利亚大华时代」2025-07-11 文章（`source_url` 指向原文，正文由浏览器逐行抓取并校验） | 54 张（2026-11-09 经秘书处同意后从公众号下载原图：58 张里去掉封面横幅、两个视频占位和页尾图），按原文位置插入；6 条「⏹︎」图说保留为图注，多图共用时标在最后一张；长边 ≤ 1600 px、q82；封面取「浙江行（澳大利亚专场）」合影 | 七站合集，正文照录；去掉栏目编号、视频占位和页脚（「⏹︎」图说随配图保留），分段标题合并为一行，「·／✓／•／o」项改为列表。**原文日期异常照录**：封面写「2005年6月-7月」（未入正文）、亳州段写「2023年6月15-17日」、嘉兴段写「2024年6月19日」，待商会核对。英文为译稿，**待商会审定**。 |
| `dalian-delegation-ccpit-mou` | 以商会为媒，促双向赋能｜大洋洲工商业委员会赴大连考察并与市贸促会签署友好合作备忘录 | 2026-11-12（考察 11-11 至 11-12） | 商会动态 | 秘书处 2026-11-15 提供的中文稿与英文二稿（撰稿：王艳，OBC 辽宁联络人） | 8 张，秘书处提供（JPEG／WebP，约 2000 px）；按叙事顺序排列：签约、与市贸促会合影、赠礼两张、侨商联合会合影及赠礼四张；无图注；封面取签约照 | 中文**逐字发布**：标题 → `title_zh`，首段 → `summary_zh`（文章页导语），其余连同文末署名 → `body_zh`。英文为秘书处自供稿件（非译稿），同样首段作导语；仅改 7 处机械性笔误：多余空格 4 处、`Group.,` → `Group,`、署名行 `•` 两侧空格与 `Liasion` → `Liaison`。 |
| `inner-mongolia-joint-delegation-business-visit` | 澳大利亚内蒙古总商会、大洋洲工商业委员会联合代表团圆满完成内蒙古商务考察（副标题：五天走访鄂尔多斯、呼和浩特，签署两份合作备忘录，共推内蒙古优质产品与项目对接澳大利亚） | 2026-09-18（考察 09-14 至 09-18；公众号发布于 2026-10-08） | 商会动态 | 公众号「澳大利亚大华时代」2026-10-08 文章（`source_url` 指向原文，正文由浏览器抓取并与页面全文比对） | 48 张（2026-11-15 经秘书处同意后从公众号下载原图，919–1368 px 宽）：题图（鄂尔多斯座谈会合影）只作封面（2:1 裁切，1600×800），其余 47 张按原文位置入正文并顺序编号 01–47；20 条「图为……」图说保留为图注，末尾 27 张归在「代表团考察剪影」小标题下、无图注；长边 ≤ 1600 px、q82、PNG 转 JPEG；剪影部分多数照片带「美篇 @旅行者」水印，照原图保留 | 正文照录：标题 → `title_zh`，副标题 → `summary_zh`，正文 → `body_zh`。去掉栏目编号（原文为 01／02／02）、文内重复的标题、文末 3 条相关文章链接和 END；分段标题合并为一行，标题下的日期行保留为加粗段落；考察团名单 17 人改为列表（去掉序号，姓名加粗，其余字符不动）。**原文疑误照录，待商会核对**：呼和浩特一节的日期行与鄂尔多斯一节相同，均为「9月14日—16日」（正文为 9月17日、18日）；「华容商厦」与「华荣商厦」两种写法并存；名单中的「廔洪武」经秘书处 2026-11-28 确认应为「廛洪武」（与义乌稿名单一致），本文中文已同日更正，此处有意与公众号原文不同；「李小鹏」经秘书处 2026-11-28 确认为正确写法，义乌稿名单里的「李晓鹏」已同日更正。先于 2026-11-15 纯文字发布，同日补图。英文（含图注）为译稿，**待商会审定**（`Lou Hongwu` 已随中文更正改为 `Chan Hongwu`，与义乌稿一致；总商会英文名已于 2026-11-28 改为 `Australian Inner Mongolia Business Commerce Association`，标题同步）。 |
| `inner-mongolia-foreign-trade-tour-melbourne` | 内蒙古外贸行（墨尔本）经贸洽谈会举行，内蒙古自治区贸促会与大洋洲工商业委员会签署全面战略合作协议 | 2026-11-25 | 商会动态 | 秘书处 2026-11-28 提供的《新闻稿.docx》与「图片」文件夹（英文未提供，由本站翻译） | 49 张 + 封面，秘书处提供：`图01`–`图32` 与稿中图号一一对应，按原位置入正文并带图注（发布时不印「图NN」编号）；「文末附图」18 张里有两张是同一照片的不同导出（`545da15e….jpg` 与 `bff8b2ce….png`），取前者，其余 17 张无图注，接在图32 之后（33–49），顺序按活动流程排：会场全景与听会 5 张、产品展示 1 张、互赠礼品与大合影 4 张、背景板前合影 4 张、茶歇交流 3 张。原图为 Canon 4000×2668（部分带 Display P3／Adobe RGB 配置文件，PNG 带透明通道），统一用 `sips` 转 sRGB、长边 ≤ 1600 px、q82、去元数据；封面原取图21（签约后展示协议文本）的 2:1 裁切，2026-11-28 按秘书处要求改用其提供的活动主视觉（1080×603 幻灯片截图）：去掉「Organiser」下的拼写检查红色波浪线，左右各延展 63 px 背景成 2:1 后放大到 1600×800，文字未裁切 | 中文**逐字发布**：日期行不入正文（作 `published_at`），标题 → `title_zh`，首段 → `summary_zh`（导语），正文从图01 起；Word「标题 1」→ `##`。英文为译稿，**待商会审定**；机构与活动英文名取自现场屏幕上的双语字样（照片可见）：`Inner Mongolia Foreign Trade Tour (Melbourne) Business Exchange Event`、`China Council for the Promotion of International Trade Inner Mongolia Autonomous Region Committee`、`China Chamber of International Commerce Inner Mongolia Chamber`、`Australian Inner Mongolia Business Commerce Association`（秘书处 2026-11-28 确认以此为准；义乌稿、内蒙古考察稿以及种子稿 `china-agricultural-university-wafi-cooperation`、`shanghai-nanhongqiao-chamber-visit` 的英文已同日统一，后两篇的 `content/news/` 种子文件同步修改，已执行的迁移文件不动）；`Arbulodi`、`Dongfeiyan` 取自现场画册与幻灯片；Bruce Atkinson「主席」按官网领导页译作 President。其余企业名（齐晖药业、蒙藏魂、朝乐蒙、仲华国药、金地育种）用拼音，秘书处已确认；王利职衔 `Vice Chairman`、「主席」不改且英文沿用 President 亦已确认。 |
| `inner-mongolia-trade-delegation-melbourne-visit` | 内蒙古外贸行（墨尔本站）（副标题：内蒙古经贸代表团走访墨尔本，深化两地经贸与产业交流） | 2026-11-26（走访 11-24 至 11-26，取最后一天） | 商会动态 | 秘书处 2026-12-01 提供的《内蒙古外贸行墨尔本站新闻稿（文末配图）.docx》与同文件夹内的附图（英文未提供，由本站翻译） | 52 张 + 封面：稿内嵌图 34 张（1536–1800 px，Word 内已压缩、无配置文件）按原位置入正文，01–22 在三段正文中、23–34 在「墨尔本站活动掠影」；稿中居中的图说共 19 条，图说跟在一组图片之后时标在该组最后一张。文件夹内 19 张附图里有两张是同一照片（`b58014ab…` 与 `e2be2627…`），取前者，其余 18 张无图注，接在掠影之后（35–52），按行程排：11-24 座谈 12 张、维州政府 2 张、墨尔本市政厅 4 张。附图为 Display P3，统一用 `sips` 转 sRGB；全部长边 ≤ 1600 px、q82、去元数据。封面取附图里市政厅外合影（`8d9f4355…`）的 2:1 裁切 | 中文**逐字发布**：Title → `title_zh`，Subtitle → `summary_zh`（导语）；三段各自的日期行（Word 的 caption 样式、不居中）作加粗段落放在该段标题之上，「标题 1」→ `##`，「标题 2」→ `###`，加粗居中的「墨尔本站活动掠影」→ `##`。正文里 Tom Parker、Nick Yan 两处姓名前后的 4 个不换行空格换成了普通空格，其余字符未动。稿中的「龚海滨」经秘书处 2026-12-01 确认应为「龚海宾」（与上一篇一致），已同日更正，此处有意与原稿不同。**其余原文疑点照录，待商会核对**：正文两处「Wilton Yao」与图说一处「Wilson Yao」；图说里的「澳中农协产业协会」；图说「常务副会长Angela Liu与会代表分享看法」疑漏字；「副秘书长冰心」只写了名。英文为译稿，**待商会审定**：机构名沿用上一篇确认的写法；Diana Lin 按官网译作 Vice Chair of the Board、冰心译作 Jessica Xu；Wilton Yao 英文三处统一按正文写法；Tom Parker、Nick Yan 的职衔与部门名为直译（Director for Greater China and North Asia at Global Victoria；Department of Jobs, Precincts and Regions），ANMA 译作 Australian Natural Milk Association，均未经官方核实。 |

- 图片处理：`sips` 转 sRGB JPEG → 长边 ≤ 2000 px、JPEG q85、去 EXIF（含 GPS）；`cover.jpg` 为 1600×800 的 2:1 裁切。输出 `public/news-media/<slug>/`，数据库以 `/news-media/<slug>/NN.jpg` 引用。图片随仓库发布，因此**先推送并等部署完成，再写入数据库行**，否则文章会短暂缺图。
- 缓存与 sitemap：文章页按需渲染，写库后立即可见；资讯列表与首页按 300 秒周期重新生成，新稿约 5–15 分钟后出现；`sitemap.xml` 在 Vercel 上按请求生成、CDN 缓存 300 秒，**无需再部署**。实现见 `src/app/api/site-map/route.ts`（`next.config.ts` 把 `/sitemap.xml` 转发到它）：Next 会把任何位于 `/sitemap.xml` 的路由强制预渲染，而预渲染出的文件在 Vercel 上只在部署时生成，`revalidate` 不起作用。GitHub Pages 备用导出仍在构建时写出 `sitemap.xml`（`src/app/sitemap.xml/route.ts`）。
