---
name: tool-whitebox-standard
description: A seven-checkpoint transparency standard for tools built for non-technical users, so the person on the other end can trust and QA a tool themselves instead of trusting the engineer who built it. Use when building or reviewing any tool a non-engineer will operate, when the user wants a tool they can verify/QA themselves, or when judging whether a tool is "done" beyond "it works on my machine."
---

# The Tool Whitebox Standard

## Overview

This skill is a seven-checkpoint transparency standard for tools handed to non-technical colleagues: input, rule, process, result, exception, self-QA, and boundary transparency, plus a tech-stack decision tree and a five-item pre-delivery self-check. Load it whenever you're building or reviewing a tool that a non-engineer will operate, when someone wants a tool they can verify or QA themselves, or when deciding whether a tool is truly "done" rather than just "works on my machine."

**Keywords**: internal tool, tool for colleagues, non-technical user, whitebox, black-box crash, works on my machine, QA myself, verify a tool, CSV/Excel converter, data cleaning tool, report generator, encoding garbled text, tool crashes on delivery, is this tool done

---

*Shipping internal tools that non-technical colleagues can actually trust — and QA themselves — without leaning on the engineer who built them.*

## 0. When This Applies

Load this standard and run the seven whitebox checkpoints whenever any of these is true:

- The tool is **for teammates to use** (not just for yourself).
- The tool will be **copied or distributed** onto other people's machines.
- It touches CSV / Excel / PDF / data cleaning / report generation / batch jobs / scrapers / automation scripts.
- You're seeing the "it works on my machine but breaks the moment I send it to a colleague" symptom (the classic black-box crash pattern).
- You're reviewing an existing tool to decide whether it's actually "done."
- A colleague complains that some tool "crashes / hangs / shows garbled text / gives numbers that don't add up."

Don't ship on "eh, close enough." **The whitebox standard is the floor, not a bonus.**

---

## 1. The First Principle

> A tool is trustworthy only to the degree that its user can verify it.

A tool you can't verify forces the user to trust the engineer. The moment that engineer leaves, the tool is dead. That's **not a delivery.**

The bar for every internal tool from here on:

> **"If I quit tomorrow, any non-technical teammate can look at this tool, understand what it's doing, spot when something's wrong, and tell me exactly where it broke."**

If it can't clear that bar, it isn't delivered. No amount of clever functionality overrides this.

---

## 2. The Seven Whitebox Checkpoints

Each one is a **checkbox you actually tick**, not a slogan. Go down the list before you hand anything over.

| # | Dimension | ❌ Black-box (avoid) | ✅ Whitebox (required) |
|---|---|---|---|
| 1 | **Input transparency** | Drop a file in and it just runs — the user never learns what it read | After upload, first show: detected encoding (auto-detect GBK / UTF-8), row count, column count, file size, and a preview of the first 5 rows. Let the user **confirm the data before hitting Start.** |
| 2 | **Rule transparency** | The rules live only in a doc somewhere | Before processing, list "I'm about to do operation Y on column X, affecting N cells" — each rule individually toggleable / cancellable |
| 3 | **Process transparency** | A fake progress bar (`setProgress(50)`) that jumps by code section | Real progress ("processed 32,481 / 103,098 rows"), refreshing live; a scrollable **persistent** log (not one that flashes and vanishes) |
| 4 | **Result transparency** | It finishes and immediately downloads a file | On finish, first show a preview of the first 20 modified rows in the page/console. Let the user **spot-check, then download.** |
| 5 | **Exception transparency** | It crashes, and that's all you know | Write key milestones (read done, parsed, written) to localStorage / a local `*.log` file, so after a crash you can inspect the scene |
| 6 | **Self-QA** | The user reconciles the results by hand | Build a QA report into the tool: row-count delta before vs. after, blank/duplicate row counts, field-type checks, and rule verification on key columns (e.g. "is column E 100% stored as text?") |
| 7 | **Boundary transparency** | Buried in UI copy: "recommended under 50MB" | State the operating range at startup (max N rows / N MB / encoding / browser version), and **hard-block anything over the limit** instead of pretending it can handle it |

---

## 3. Why This *Is* the First Principle

1. **Whiteboxing prevents bugs by nature.** When input, rules, process, and output are all visible, bugs surface early — inside the user's field of view — instead of turning into silent errors that flow downstream. Example: reading a GBK file as UTF-8 produces silently garbled text. But if your "input transparency" step already showed the detected encoding, the user immediately sees a red line like "Encoding: UTF-8 (looks garbled)."
2. **Whiteboxing forces stability.** To make the process visible, you're forced to break the flow into steps, add logging, and add validation. Those side effects happen to be exactly the infrastructure of a stable tool.
3. **Whiteboxing pushes ownership down.** When a colleague can read the internals, they'll dare to edit them. A black-box tool is one nobody else will ever touch, so every iteration bottlenecks back on the engineer.
4. **Whiteboxing protects your own time.** When users can locate problems themselves, they come knocking ~80% less often.

---

## 4. Decision Tree: Match Your Tech Stack to Your Data Size

You can whitebox flawlessly and still lose if the **architecture is wrong**. Pick the right shape first:

| Data size | Recommended shape | Why |
|---|---|---|
| < 10k rows / < 5MB | Pure front-end HTML + SheetJS | Memory pressure stays manageable; zero-install is the smoothest |
| 10k–50k rows / 5–20MB | HTML + Web Worker + streaming parse | Main thread stays responsive — but code complexity spikes, and colleagues can't edit it |
| **> 50k rows / > 20MB** | **Python script + double-click `.cmd` (or a PyInstaller exe)** | Memory ceiling = physical RAM, so it's stable; and it's about half the code of a streaming HTML build |
| Multi-file batch / cross-table joins | Python | HTML simply can't do it |

> ⚠️ **Common mistake:** reading "the data never leaves the machine" as "it must run in a browser." A local Python + double-click `.cmd` also satisfies the "no upload" constraint — and it's more stable.

---

## 5. Pre-Delivery Self-Check (5 Mandatory Items)

Not "done" until every box is ticked:

- [ ] **Second machine**: ran the full real dataset on a *different* computer (not a 100-row sample).
- [ ] **Cold start**: tested the very first run right after boot vs. a run after several previous runs — results identical.
- [ ] **Stress test**: fed it 2× the designed limit and confirmed it fails *gracefully* rather than crashing.
- [ ] **Failure is traceable**: deliberately induced an error (network drop / corrupt file / oversized file) and confirmed you can find the scene from the log.
- [ ] **5-minute editability by a colleague**: had a *real* colleague make a small change (e.g. "add one more column, AF, that formats a date") and confirmed they could finish it themselves within 5 minutes.

If any item fails, **do not send the tool to colleagues.**

---

## 6. The Hidden Default When Handling Data from Other Systems

For CSVs exported from internal business systems (ERP / HR / CRM / order systems, etc.) on a Chinese-language Windows machine:

- **Assume GBK / GB18030 by default** (the ANSI encoding on Chinese Windows), **not UTF-8.**
- Write a helper that auto-detects encoding (`chardet`, or read the first 4 bytes to check the BOM) and falls back to GBK.
- That single line blocks about 80% of Chinese garbled-text bugs.

```python
# Recommended Python encoding-detection template
import chardet
with open(path, 'rb') as f:
    raw = f.read(64 * 1024)  # first 64KB is plenty for detection
    detected = chardet.detect(raw)['encoding'] or 'gbk'
# Surface it to the user: log(f"detected encoding: {detected}")  ← this IS "input transparency"
```

```javascript
// Recommended HTML encoding-detection template
// Try UTF-8 strictly first, then fall back. (A BOM-less UTF-8 file whose first
// character is Chinese also starts with a high byte, so a naive "high byte ⇒ GBK"
// check misfires and garbles valid UTF-8.)
const buf = await file.arrayBuffer();
let encoding = 'utf-8';
let text;
try {
  text = new TextDecoder('utf-8', { fatal: true }).decode(buf);
} catch {
  encoding = 'gb18030';                       // check target-browser support for gb18030
  text = new TextDecoder(encoding).decode(buf);
}
log(`detected encoding: ${encoding}`);  // ← input transparency
```

---

## 7. Reference: A Cautionary Tale

For a **complete failure case** — a real tool that botched every whitebox checkpoint — see the CSV-to-Excel converter that crashed on delivery. Scored against the seven checkpoints, it failed nearly all of them: not from one buggy line, but because **the whole tool was a black box.** The full origin story is in Section 9.

---

## 8. How to Use This Standard

| Use case | Trigger |
|---|---|
| **Build a new tool** | "I want to build a [X] tool for [Y] colleagues" → load this standard, pick the shape via the decision tree, design against the seven checkpoints |
| **Review an existing tool** | "Take a look at whether the tool at [path] is up to standard" → load this standard, score it item by item against the seven checkpoints |
| **Diagnose an unstable tool** | "A colleague says the tool crashes / is flaky" → load this standard, first check whether Input / Exception / Boundary (the 3 key ones) are transparent, and whether the user can self-diagnose |
| **Pre-delivery self-check** | "I finished a tool, let me run it through before sending" → load this standard and run the "Pre-Delivery Self-Check (5 Mandatory Items)" in Section 5 |

---

## 9. Where This Principle Came From

It was born out of a CSV-to-Excel tool that crashed on delivery — one that "worked fine in my own test last week but crashed the moment a colleague ran it." The root cause wasn't a buggy line; it was that **the entire tool was a black box**: the user couldn't see the encoding, the memory pressure, or which row failed. Patching the surface bug would never have made it stable. The tool had to be reshaped into something **the user can QA themselves.**

> "Simple because there's trust" ≠ "black-box because I was lazy." The precondition for simplicity is that the user can verify. Otherwise you've just offloaded the responsibility onto them.

---

## 中文版

# 白盒化交付标准

## 概述

本 skill 是一套面向非技术同事的工具透明化标准，共七项检查点：输入透明、规则透明、过程透明、结果透明、异常透明、质量自检、边界透明，另附技术栈决策树和交付前 5 项强制自检。适用场景：给非工程师同事做/评审工具、用户想要"自己能验证能 QA"的工具、判断一个工具是否真正"做完了"（而不只是"我这能跑"）。

**关键词**：内部工具、给同事用的工具、非技术用户、白盒化、黑盒崩溃、我这能跑、自己 QA、验证工具、CSV/Excel 转换、数据清洗工具、报表生成、乱码、工具交付即闪退、工具做完没

---

*交付内部工具的铁律：让非技术同事真正信得过、能自己 QA，而不必依赖当初写它的工程师。*

## 0. 触发场景

只要满足下面任一条，就该加载本标准、按 7 项 checklist 执行：

- 任务是**给团队同事用**的工具（不是给自己用）。
- 工具会被**复制/分发**到别人电脑上跑。
- 涉及 CSV / Excel / PDF / 数据清洗 / 报表生成 / 批处理 / 爬虫 / 自动化脚本。
- 出现"我自己测能用，发同事就坏"的症状（典型黑盒崩溃模式）。
- Review 一个已有工具是否"做完了"。
- 同事抱怨某个工具"闪退/卡死/乱码/结果对不上"。

不要"差不多能用就交"。**白盒化是底线，不是加分项。**

---

## 1. 第一性原则

> 工具的可信度 = 用户能验证它。

不能验证的工具 → 用户被迫信工程师 → 工程师离职就废 → **不算交付。**

后续所有内部工具的交付标准：

> **"我离职了，团队任意一个非技术同事能看懂这个工具在做什么、能发现问题、能告诉我哪里出错了。"**

做不到这条 = 没交付。再强的功能也不能盖过这条。

---

## 2. 七项白盒化 Checklist

每项都是**可勾选清单**，不是口号。交付前对着勾。

| # | 维度 | ❌ 黑盒做法（要避免） | ✅ 白盒做法（必须） |
|---|---|---|---|
| 1 | **输入透明** | 拖文件就开跑，不告诉用户读到了什么 | 上传后先显示：编码（GBK/UTF-8 自动探测）、行数、列数、文件大小、前 5 行预览。让用户**先确认数据再点开始** |
| 2 | **规则透明** | 规则只在文档里写 | 处理前列出"将对 X 列做 Y 操作，影响 N 个单元格"，可逐条勾掉/取消 |
| 3 | **过程透明** | 假进度条 `setProgress(50)` 按代码段跳 | 真实进度（已处理 32,481 / 103,098 行），实时刷新；可滚动持久日志（不是刷一下就没） |
| 4 | **结果透明** | 处理完直接下载文件 | 处理完先在页面/控制台展示前 20 行修改后的预览。让用户**抽查通过再下载** |
| 5 | **异常透明** | 闪退就闪退，无线索 | 关键节点（读完、解析完、写完）落地到 localStorage / 本地 `*.log` 文件，闪退后能查现场 |
| 6 | **质量自检** | 用户拿到结果自己核对 | 工具内置 QA 报告：转换前后行数差、空行/重复行数、字段类型校验、关键列规则验证（如"E 列编号是否 100% 文本格式"） |
| 7 | **边界透明** | 隐藏在 UI 文案里"建议不超过 50MB" | 启动就告诉用户适用范围（最大 N 行 / N MB / 编码 / 浏览器版本），**超限直接拦截**，不假装能跑 |

---

## 3. 为什么这条是第一性原则

1. **白盒化天然防 bug**：透明的输入/规则/过程/输出，bug 在用户视野里早暴露，不会变成静默错误流到下游。例：GBK 当 UTF-8 读会静默乱码，但只要"输入透明"步骤显示了编码探测结果，用户立刻能看到"编码：UTF-8（疑似乱码）"这样的红字。
2. **白盒化天然驱动稳定**：让"过程可见"必须把流程拆细、做日志、做校验。这些副作用恰好是稳定性的基础设施。
3. **白盒化让维护权下沉**：同事看得懂内部就敢自己改。黑盒工具同事永远不敢动，每次迭代都堵到工程师身上。
4. **白盒化保护工程师的时间**：用户能自己定位问题，找你的次数下降 80%。

---

## 4. 决策树：技术栈选型要匹配数据规模

白盒化做得再好，**架构选错也救不回来**。先选对形态：

| 数据规模 | 推荐形态 | 为什么 |
|---|---|---|
| < 1w 行 / < 5MB | 纯前端 HTML + SheetJS | 内存压力可控，零安装最丝滑 |
| 1w–5w 行 / 5–20MB | HTML + Web Worker + 流式解析 | 主线程不卡；但代码复杂度↑↑，同事改不动 |
| **> 5w 行 / > 20MB** | **Python 脚本 + 双击 .cmd（或 PyInstaller exe）** | 内存上限 = 物理内存，稳定；代码量比 streaming HTML 少一半 |
| 多文件批处理 / 跨表关联 | Python | HTML 处理不了 |

> ⚠️ **常见错误**：把"数据不上传服务器"理解成"必须用浏览器"。本地 Python + .cmd 双击同样满足"不上传"约束，且更稳。

---

## 5. 交付前自检（强制 5 项）

打勾后才算 done：

- [ ] **第二台机器**跑过全量真实数据（不是样例 100 行）
- [ ] **冷启动**测过：刚开机第一次跑 vs 跑过几次后再跑，结果一致
- [ ] **极端测试**：丢 2× 设计上限的数据进去，看是否优雅失败而不是闪退
- [ ] **失败可追溯**：故意造一个错误（断网/坏文件/超大文件），确认能从日志查到现场
- [ ] **同事 5 分钟可改性**：找一个真同事改一个简单需求（如"再加一列 AF 做日期格式化"），看能不能 5 分钟内自己改完

任何一项没过，**不许发工具给同事。**

---

## 6. 处理外部系统数据的隐性默认

中文 Windows 系统从各类内部业务系统（ERP / HR / CRM / 订单系统等）导出的 CSV：

- **默认假设是 GBK / GB18030**（中文 Windows 的 ANSI 编码），**不是 UTF-8**。
- 写 helper 函数自动探测编码（`chardet` 或读前 4 字节判 BOM），并 fallback 到 GBK。
- 这一行能挡掉 80% 的中文乱码 bug。

```python
# Python 推荐编码探测模板
import chardet
with open(path, 'rb') as f:
    raw = f.read(64 * 1024)  # 取前 64KB 探测足够
    detected = chardet.detect(raw)['encoding'] or 'gbk'
# 显示给用户：log(f"探测编码: {detected}")  ← 这就是"输入透明"
```

```javascript
// HTML 推荐编码探测模板
// 先严格试 UTF-8，失败再回退。（无 BOM 的 UTF-8 中文首字也是高位字节，
// 所以"高位字节=GBK"的粗判会误伤、把合法 UTF-8 解成乱码。）
const buf = await file.arrayBuffer();
let encoding = 'utf-8';
let text;
try {
  text = new TextDecoder('utf-8', { fatal: true }).decode(buf);
} catch {
  encoding = 'gb18030';                       // 注意确认目标浏览器支持 gb18030
  text = new TextDecoder(encoding).decode(buf);
}
log(`探测编码: ${encoding}`);  // ← 输入透明
```

---

## 7. 反例参考

一个**完整的反面教材**——白盒化的每一项都搞砸了的真实案例：

一个 CSV 转 Excel 工具，交付即闪退。对照 7 项 checklist，该工具几乎全输。根因不是某行代码 bug，而是**整个工具是黑盒**：用户看不到编码、看不到内存压力、看不到具体哪一行出错。

---

## 8. 怎么用这套标准

| 用法 | 触发命令 |
|---|---|
| **构建新工具** | "我要做一个 [XX] 工具，目标用户是 [YY] 同事" → 加载本标准，按决策树选形态 + 7 项 checklist 设计 |
| **Review 已有工具** | "帮我看下 [path] 这个工具是否合格" → 加载本标准，逐项对照 7 项 checklist 打分 |
| **诊断"工具不稳"** | "同事说工具闪退/不稳定" → 加载本标准，先查"输入/异常/边界"3 项是否透明，定位用户能否自助诊断 |
| **交付前自检** | "我做完了一个工具，发同事前过一遍" → 加载本标准，跑第 5 节"交付前自检（强制 5 项）" |

---

## 9. 这条原则的来源

诞生于一次 CSV 转 Excel 工具的闪退事件——一份"上周自测能用、发给同事就闪退"的工具，根因不是某行代码 bug，是**整个工具是黑盒**：用户看不到编码、看不到内存压力、看不到具体哪一行出错。修了表面 bug 也不会真稳，必须把工具变成"用户自己能 QA"的形态。

> 因为信任所以简单 ≠ 因为偷懒所以黑盒。简单的前提是用户能验证，否则只是把责任转嫁给用户。
