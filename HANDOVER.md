# 英文单词卡 交接说明（F1 Spelling Grand Prix）

更新：2026-12-09

## 一、在哪里

| | 地址 |
|---|---|
| 正式网站 | https://kaguravicky-web.github.io/english-spelling-practice/ |
| 手机地铁版（英文 + 科学） | https://kaguravicky-web.github.io/zhidan-science-practice/mrt/ |
| 本地代码 | `~/Documents/Codex/english-spelling-practice`（Vite + React + TypeScript） |
| 本地预览 | 先 `npm run build`，再用 launch.json 里的 `english-spelling`（端口 8771，服务 `dist/`） |
| GitHub | 账号 kaguravicky-web，仓库 english-spelling-practice，公开 |

## 二、现在有什么（15 个英文词表，149 个词 + 1 个中文词表）

| 词表 | 来源 | 词数 |
|---|---|---|
| Week 2 - Spelling 9 · Week 3 - Spelling 10 · Week 4 - Spelling 11 | 学校听写单 | 各 10 |
| Week 5 - Dictation 3 · Week 8 - Dictation 4 · Week 9 - Dictation 5 | 学校听写单 | 各 10 |
| Term 4 Week 2 - Spelling 12 | 学校听写单 | 16 |
| Term 4 Week 4 - Spelling 13 | 学校听写单 | 15 |
| Little Red Dot 1–5 | 家里读的 *The Little Red Dot* 里挑的词（2026-11-24） | 9 / 9 / 8 / 8 / 8 |
| Little Red Dot 6–7 | National Pledge 文章照片里划线的词（2026-11-25） | 8 / 8 |
| Week 2 - Spelling 9（中文） | 早期的一份中文表 | 9 |

例句和中文解释都是我们自己写的，没有从书上或网上照抄。

## 三、孩子怎么用

进网站 → 选一个词表 → 三种练法：

1. **Spelling 拼写**：听读音（浏览器朗读），自己打字。
   - 难度有初级、中级、高级三档：初级先给出大部分字母，中级给 1–2 个，高级一个都不给。
   - 拼的时候随时可以点 1–3 个字母提示，或者直接点 Show Answer 看答案；用了提示会记进练习记录。
   - 只有在**高级**拼错的词，才会自动进「错词本」。
2. **Vocabulary 词义题**：四选一，题型有三种，按词轮换。
   - 句子填空
   - 选近义词
   - 选反义词
3. **Flashcard 闪卡**：大字显示单词，带词义、近义词、反义词和例句。

另有家长页，可以调孩子名字、朗读速度和声音、字号，还能看练习记录。

**和手机地铁版的区别：** 这个网站要孩子自己打字，手机版全部是点选，适合坐车时练。

手机版的英文有三种练法，每轮最多 10 个词，超过 10 个的表会自动分成几段：

- 🗣️ 家长念、孩子口头拼，家长点 ✓ 或 ✗
- 🧩 字母块拼词
- 📖 填空或选词义

## 四、数据存在哪

- 练习记录、错词本、设置都只存在**这台设备的浏览器**里（localStorage，键名 `spelling_buddy_*`）。换手机、清浏览器数据就没了。
- 代码里预置的词表（`isPreloaded: true`），每次打开都会自动更新成最新版本。
- 在家长页手动加的词表，只存在那台设备上。手动加表时，会自动混进同语言最近两个词表的词做复习。
- 家长页的「拍照识别听写单」和「AI 生成词表」功能，要本地跑 `npm run dev`（Express 服务器 + Gemini key）才能用。正式网站是纯静态的，这两个按钮在线上不能用。

## 五、加一个新词表（步骤）

1. 在 `src/data.ts` 的 `defaultSpellingLists` 里，照现有格式加一个对象：

   ```ts
   {
     id: "term1-week2-spelling1",          // 唯一、不能和别的重复
     week: "Term 1 Week 2 - Spelling 1",   // 学校的表用这个格式；家里练的不写 Week
     date: "12 January",
     language: "en",
     isPreloaded: true,
     items: [
       { id: 1, word: "absorb",
         text: "The sponge can absorb the spilt water.",  // 例句里必须原样出现这个词
         definition: "To soak up a liquid. (吸收)",
         synonyms: ["soak up", "take in"],                 // 第一个是正确答案
         antonyms: ["release", "give out"] },
     ]
   }
   ```

2. 要守的规矩：
   - **每个表最多 10 个词**，多了拆成两个表，比如「… 1」和「… 2」。
   - **例句里必须原样出现这个词**，否则填空题挖不出空。
   - **词义题怎么出选项：**
     - 正确答案是这个词自己的 `synonyms[0]` 或 `antonyms[0]`。
     - 错误选项从同一个表里别的词随机挑（它们的 `synonyms[0]`、`antonyms[0]` 或词本身），选项顺序也随机。
     - 所以同一个表里意思相近、或能填进同一个句子的两个词，要加进 `src/data.ts` 的 `confusablePairs`，否则一道题会有两个都对的答案。
     - 加完把每个词可能出现的错误选项全部列出来过一遍，确认每道题只有一个对的答案。
   - 例句、中文解释自己写，不照抄书或试卷。
3. 检查：

   ```bash
   npm run lint && npm test && npm run build
   ```

   然后打开本地预览，把新表三种练法都点一遍。
4. 本地提交（git 作者用仓库里设好的 kaguravicky-web + noreply 邮箱）。**家长说「推 GitHub」再推。**
5. 推到 `main` 后，GitHub Action（`.github/workflows/deploy-pages.yml`）会自动构建，发布到 `gh-pages`，大约 2 分钟上线：

   ```bash
   gh run watch
   ```

6. **同步到手机地铁版**（另一个仓库 `~/Documents/Codex/zhidan-science-practice`）：

   ```bash
   node tools/sync_english.js
   ```

   这一步会重新生成 `mrt/english.js`。之后还要：
   - 把 `mrt/index.html` 里所有 `?v=` 和 `VERSION` 改成新日期，手机才会拿到新版。
   - 如果新表里有两个词能填进同一个句子，加到 `mrt/index.html` 的 `EN_AVOID` 里，它们就不会互相当错误选项。
   - 两个仓库都推。

   2026-11-29 检查过，两边一致：15 个英文表，149 个词。

## 六、已知问题（还没改）

1. ~~词义题的正确答案总在第 1 个或第 4 个选项~~：2026-12-09 已修。现在选项真正打乱，错误选项每次从整张表里随机挑。`src/data.ts` 的 `confusablePairs` 里列的词对不会互相当错误选项（意思相近、或能填进同一个句子），加新表时要补进去，并和手机版 `mrt/index.html` 的 `EN_AVOID` 保持一致。近义词或反义词凑不齐 3 个错误选项时，这道题改成填空题。另外，词义题连错 3 次以前会卡住没有下一题，现在会显示答案和 Next。
2. **Spelling 12（16 个）和 Spelling 13（15 个）超过 10 个词的规矩**，网站上没拆；手机版会自动分段。
3. 中文那一个表里，「环境」的解释是一句中英混杂的乱码（「周围 of the natural or living environment」）。中文听写已经有专门的网站（zhidan-chinese-practice），这个表可以修，也可以删。
4. 上面说过的两个 AI 功能，在正式网站上不能用。

## 七、文件地图

| 文件 | 做什么 |
|---|---|
| `src/data.ts` | 所有预置词表（加词只改这里） |
| `src/types.ts` | 词表和词条的格式 |
| `src/components/ChildDashboard.tsx` | 孩子练习页：拼写、词义题、闪卡、错词本 |
| `src/components/ParentDashboard.tsx` | 家长页：管理词表、设置、记录 |
| `src/review.ts` | 手动加表时混入复习词 |
| `src/utils.ts` / `src/utils.test.ts` | 拼写提示、句子比对、朗读，以及测试（`npm test`） |
| `server.ts` | 本地 Express + Gemini 接口（线上不用） |
| `vite.config.ts` | GitHub 上构建时把路径设成 `/english-spelling-practice/` |
| `.github/workflows/deploy-pages.yml` | 推到 main 自动发布 |

## 八、相关网站（各自独立的仓库）

- 中文听写：https://kaguravicky-web.github.io/zhidan-chinese-practice/
- 科学：https://kaguravicky-web.github.io/zhidan-science-practice/
- 手机地铁版：上面科学网站下的 `/mrt/`，英文词从本仓库复制过去
