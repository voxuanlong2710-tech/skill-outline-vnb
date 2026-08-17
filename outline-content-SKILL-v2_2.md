---
name: outline-content
description: >
  Build a comprehensive SEO content outline from a target keyword. Automatically analyzes SERP Top 10, extracts competitor heading structures, identifies search intent, maps keywords, and outputs a detailed outline with H1/H2/H3 hierarchy, Meta Title, Meta Description, keyword mapping, Schema JSON-LD skeleton, and a ready-to-use Writer Briefing. Trigger when user mentions: "create outline", "generate outline", "SEO outline", "content brief", "article outline", "build outline", "outline for keyword", or Vietnamese equivalents: "lên outline", "outline content", "tạo outline", "dàn ý bài viết", "outline SEO", "brief content", "content brief", "lên dàn ý", "outline bài", "xây dựng outline". Also triggers when user provides a single keyword with a request to write an SEO article. Tools: SerpAPI MCP (priority) + Ahrefs MCP + Google Keyword Planner MCP + Knowledge Graph MCP. Output: H1/H2/H3 outline + Meta + Keyword Map + Schema JSON-LD skeleton + Writer Briefing.
---

# SEO Content Outline — 7-Step Workflow

**Version:** 2.2 — bổ sung STEP 4.3.5 (Macro/Micro Context Gate cho keyword phụ) + đổi tên 5.2 để tránh trùng thuật ngữ
**Tools:** SerpAPI MCP (priority) · Ahrefs MCP · Google Keyword Planner MCP · Knowledge Graph MCP
**Output:** H1/H2/H3 outline + Meta + Keyword Map + Schema skeleton + Writer Briefing
**Estimated time:** 8–15 minutes

> **Có gì mới ở v2.2 / v2.1 / v2.0** — xem CHANGELOG ở cuối file.

---

## INPUT DETECTION

```
Single keyword                      →  SINGLE MODE  (full 7 steps)
Keyword + URL                       →  SITE MODE    (+ Step 0: analyze existing page)
Keyword + niche/industry            →  NICHE MODE   (Step 2 expands with English SERP)
```

**Confirm with user before Step 1:**
- What is the focus keyword?
- Domain/website (for internal link suggestions)? *(optional)*
- Article language: English / Vietnamese / other?
- Page type: Blog informational / Category / Product / Landing page?
- Specific tone of voice? *(professional / friendly / authoritative / casual)*

---

## STEP 1 — SERP ANALYSIS (SerpAPI priority)

### 1.1. Fetch SERP Top 10

```
Tool: serpapi:google_search
Params:
  query: {focus_keyword}
  location: target country (e.g., "United States", "Vietnam")
  hl: language code (e.g., "en", "vi")
  num: 10
```

Extract:
- Top 10 organic results (URL, title, snippet)
- People Also Ask (PAA) — all questions
- Related Searches
- Featured Snippet (if present)
- Knowledge Panel (if present)
- **AI Overview (if present) → chuyển sang STEP 1.5**
- SERP Features: Video, Image Pack, Local Pack, Shopping, News

### 1.2. Classify SERP Format

Count page types appearing in Top 10:
- Blog/Article: how many URLs?
- Product/Category: how many URLs?
- Landing page: how many URLs?
- Video/Forum/Other: how many URLs?

→ **SERP Dominant Format** = the type accounting for ≥6/10 results.

### 1.3. Determine Search Intent

Based on SERP Format + keyword semantics:
- **Informational**: SERP dominated by blogs, how-tos, guides → explanatory article
- **Commercial Investigation**: SERP contains reviews, comparisons, "best X" → comparison article
- **Transactional**: SERP contains product pages, "buy", "price" → landing/product page
- **Navigational**: SERP is brand-specific → not suitable for new content

### 1.4. Step 1 Output

```
SERP Analysis Summary:
- Dominant Format: [Blog Article / Product / Landing / Mixed]
- Search Intent: [Informational / Commercial / Transactional]
- SERP Features: [list]
- AI Overview: [Có/Không] — snapshot ngày [dd/mm/yyyy]
- AIO cited sources: [list domain + đánh dấu domain KHÔNG có trong organic Top 10]
- Top 3 Competitors: [URL 1, URL 2, URL 3]
- PAA Questions: [all, max 10]
- Related Searches: [list]
```

> **QUAN TRỌNG:** `PAA Questions` và `Related Searches` ở đây KHÔNG chỉ để
> hiển thị — chúng là nguồn keyword bắt buộc đưa vào pool ở Bước 4.0.
> Đừng để hai bước tồn tại độc lập.

---

## STEP 1.5 — AI OVERVIEW DECONSTRUCTION

**Kích hoạt khi:** response SerpApi có key `ai_overview`.

AIO cho biết Google hiểu intent thế nào. Nhưng nó là bản NÉN của corpus
hiện có — dùng đúng chỗ thì tăng khả năng được trích dẫn, dùng sai chỗ
thì phá cấu trúc và kéo bài về mức trung bình của SERP.

### 1.5.1. Ba tầng sử dụng — phân biệt trước khi làm gì khác

| Tầng | AIO quyết định? | Xử lý |
|------|-----------------|-------|
| Độ phủ nội dung | **CÓ — tự động** | Ý nào AIO nhắc, bài phải có. Không cần cân nhắc. |
| Cấp heading (H2/H3/dòng bảng) | KHÔNG | Tự đánh giá theo khối lượng nội dung thực tế |
| Thứ tự H2 | KHÔNG | Theo Top 3 organic + phụ thuộc nội dung |
| Số liệu | KHÔNG | Verify qua nguồn chính chủ trước khi dùng |

"Có mặt trong AIO" ≠ "được làm H2". Lấy mỗi bullet AIO làm 1 heading sẽ
làm outline vỡ vụn thành nhiều mục 80 từ. Fact chỉ được AIO nhắc 1 dòng
→ đưa vào bảng quick-facts, không cần heading riêng.

### 1.5.2. Bóc tách cấu trúc AIO

Ghi lại theo đúng thứ tự xuất hiện:

```
Paragraph mở đầu        → định danh entity → tín hiệu MẠNH cho H2-1
Mỗi `type: heading`     → 1 topic MUST HAVE (cấp heading tự quyết)
Mỗi item trong `list`   → 1 H3 candidate (cân nhắc, không tự động)
Paragraph đóng          → next-action của user → H3 phụ hoặc CTA
`snippet_highlighted_words` → câu trả lời cốt lõi Google chọn
  → nên xuất hiện gần nguyên văn trong 60 từ đầu của H2 tương ứng
```

**Kỹ thuật nén đáng học:** AIO đưa fact nền lên đoạn định danh dạng 1
dòng, đẩy chi tiết vận hành xuống phần lưu ý riêng. Áp dụng: fact nền
vào bảng quick-facts H2-1, cảnh báo/thao tác tách thành H3 riêng.

### 1.5.3. Áp vào Bước 2 — Frequency Matrix

Thêm cột `AIO` vào ma trận:

- Có trong AIO                 → MUST HAVE, bất kể frequency organic
- Freq organic cao, AIO bỏ qua → **KHÔNG hạ hạng.** AIO bị nén nên không
                                 cover hết; giữ nguyên class theo frequency
- KHÔNG dùng thứ tự AIO để xếp thứ tự H2 (xem 1.5.4)

### 1.5.4. Thứ tự H2 — AIO là tín hiệu YẾU

Google nén nội dung theo logic tóm tắt của nó, không theo cấu trúc trang
nguồn. Các trang vừa rank top vừa được AIO trích dẫn thường có thứ tự H2
KHÁC AIO — chứng tỏ thứ tự không phải yếu tố để được cite.

Thứ tự ưu tiên khi quyết định sắp xếp H2:

```
1. Thứ tự H2 của Top 3 organic   (bằng chứng mạnh nhất)
2. Ràng buộc phụ thuộc nội dung   (mục B cần khái niệm từ mục A)
3. Thứ tự AIO                     (tham khảo)
```

### 1.5.5. Khi AIO block 1 LỆCH với H2-1 dự kiến

**Chẩn đoán trước, đừng chỉnh vội.** Ba nguyên nhân, xử lý ngược nhau:

| Nguyên nhân | Dấu hiệu | Ai thắng |
|---|---|---|
| (a) Mình đọc sai intent | AIO block 1 là hành động/các bước; H2-1 của mình là "Giới thiệu/Tổng quan" | **AIO** |
| (b) AIO mở bài theo quán tính | AIO block 1 là định nghĩa entity, nhưng query hỏi một tác vụ hẹp | **Mình** |
| (c) Lệch entity | Block 1 định danh một đối tượng KHÁC | **Dừng, kiểm tra keyword** |

**Ba phép thử:**

1. Top 3 organic mở bằng gì? — trọng tài chính
2. `snippet_highlighted_words` nằm ở block nào? — nếu ở block 1 thì
   block 1 là core, không phải dạo đầu
3. Phép thử xóa: bỏ block 1, câu trả lời còn trọn vẹn?
   Còn → preamble (b) · Không còn → core (a)

**Mặc định khi chưa rõ:**
GIỮ cấu trúc H2 của mình + đưa câu trả lời của AIO block 1 vào 40–60 từ
đầu tiên của H2-1. Tiêu đề H2 và nội dung mở đầu H2 là hai thứ độc lập —
cách này thỏa mãn cả ranking (cấu trúc) lẫn citation (nội dung mở).

**Nếu là (c) lệch entity:** không phải lỗi thứ tự mà là keyword trỏ
entity khác. Quay lại Bước 1.3, cân nhắc tách thành trang riêng.

**Chỉ đổi cấu trúc khi xác định là (a).** Lúc đó phải xem lại cả phân
loại intent ở Bước 1.3, không chỉ thứ tự heading.

### 1.5.6. Đối chiếu nguồn trích dẫn

`ai_overview.references` = tập cạnh tranh thật để được cite, thường KHÁC
organic Top 10. Liệt kê riêng trong output Bước 1.4, đánh dấu domain
không nằm trong Top 10. Ưu tiên bóc heading các domain này ở Bước 2 kể
cả khi chúng không rank.

### 1.5.7. Checklist AIO-citable (áp cho Bước 5 & 7)

- [ ] Mỗi H2 mở đầu bằng đoạn trả lời trực tiếp 40–60 từ
- [ ] Dữ liệu định lượng đặt trong bảng, có đơn vị rõ ràng
- [ ] Mọi số liệu ghi mốc thời gian cập nhật + nguồn chính chủ

### 1.5.8. GIỚI HẠN — đọc trước khi dùng

- **AIO là SÀN, không phải TRẦN.** AIO chỉ tổng hợp corpus đã tồn tại;
  chủ đề chưa ai viết KHÔNG BAO GIỜ xuất hiện trong AIO. Vẫn phải chạy
  đủ bước tìm COULD HAVE từ autocomplete / related searches / tin thời sự.
- **AIO kế thừa lỗi của nguồn.** Verify mọi số liệu qua nguồn chính chủ.
- **Không viết bám câu chữ AIO.** Đó là bản tổng hợp từ chính các đối
  thủ — bám theo là tự kéo mình về mức trung bình SERP.
- **AIO không ổn định** (regenerate theo phiên/thiết bị). Luôn ghi ngày
  snapshot + lưu ảnh chụp vào brief.

---

## STEP 2 — COMPETITOR HEADING EXTRACTION

### 2.1. Fetch Top 3-5 Competitor Content

```
Tool: web_fetch
URLs: Top 3-5 from SERP in Step 1
```

Extract heading structure per page:
- H1 (1 per page)
- All H2s
- H3s nested under each H2

> **v2.0 —** Nếu Bước 1.5.6 phát hiện domain được AIO trích dẫn nhưng
> không nằm trong Top 10, bóc heading các domain đó luôn.

### 2.2. Heading Frequency Matrix

Build a frequency table of H2s shared across competitors. Thêm cột `AIO`
nếu SERP có AI Overview:

```
H2 Topic                          | URL 1 | URL 2 | URL 3 | AIO | Frequency
----------------------------------|-------|-------|-------|-----|----------
Definition / Concept              |   ✓   |   ✓   |   ✓   |  ✓  |   3/3
Benefits                          |   ✓   |   ✓   |       |     |   2/3
How to implement                  |   ✓   |       |   ✓   |  ✓  |   2/3
...                               |       |       |       |     |
```

`Freq (x/N)` phải phản ánh đúng số nguồn đối thủ thực tế bóc được.

### 2.3. Classify H2s

- **MUST HAVE**: Frequency ≥2/3 → mandatory in outline
- **MUST HAVE (AIO)**: có trong AIO → mandatory bất kể frequency organic
- **SHOULD HAVE**: Frequency 1/3 + intent match → recommended
- **COULD HAVE**: Frequency 0/3 but hinted by PAA/related searches/
  autocomplete/tin thời sự → differentiator

> Freq organic cao nhưng AIO bỏ qua → **KHÔNG hạ hạng** (xem 1.5.3).

---

## STEP 3 — ENTITY & TOPIC ENRICHMENT

### 3.1. Knowledge Graph lookup

```
Tool: knowledge-graph:search_knowledge_graph
Query: {focus_keyword}
```

Extract:
- Entity type (@type for Schema)
- Related entities
- Authoritative description

### 3.2. Map entities to outline

Each entity should be mapped to a specific H2/H3 to increase topical depth. Record:

```
Entity: [name]
Type: [Person / Organization / Place / Thing / ...]
Relevance: [High / Medium / Low]
Suggested placement: H2 "[H2 name]"
```

---

## STEP 4 — KEYWORD EXPANSION & VOLUME

### 4.0 — Gộp nguồn từ Bước 1 vào pool (làm TRƯỚC 4.1)

Trước khi gọi tool suggestions/volume, gộp vào keyword pool ban đầu MỌI
cụm đã thu thập ở Bước 1–1.5:

```
- related_searches            (Bước 1.4)
- PAA questions               (Bước 1.4)
- ai_overview.related_questions (Bước 1.5, nếu có)
- Danh sách từ khóa phụ user cung cấp (nếu có)
```

Pool này là **"sàn" cố định, có thể audit**. KHÔNG gọi lại autocomplete
cho các cụm đã có sẵn từ Bước 1.

> **Vì sao có bước này:** Bước 1.4 vốn chỉ *hiển thị* related_searches/PAA,
> không có dòng nào bảo phải đưa chúng vào keyword pool. Hai bước tồn tại
> độc lập → dễ bỏ sót dù không cố ý. 4.0 là cầu nối tường minh giữa Bước 1
> và Bước 4.

### 4.1. Keyword suggestions (SerpAPI priority)

```
Tool: serpapi:keyword_suggestions
Query: {focus_keyword}
```

Returns: autocomplete + related searches + PAA (1 call covers all).

> Nếu user đã cung cấp sẵn danh sách từ khóa phụ đã research → dùng làm
> gốc, chỉ bổ sung volume/CPC, KHÔNG tự generate lại từ đầu.
>
> **v2.1 —** Nếu đổi tool giữa chừng (vd SerpApi → autocomplete → Keyword
> Tool), PHẢI nêu rõ việc đổi tool trong output và carry nguyên pool từ
> 4.0 sang. Đổi nguồn dữ liệu KHÔNG phải lý do để bất kỳ cụm nào rơi khỏi
> pool một cách âm thầm.

### 4.2. Enrich with volume/KD/Intent (Ahrefs secondary)

```
Tool: ahrefs:keywords-explorer-matching-terms
Params:
  keyword: {focus_keyword}
  country: en (or target country code)
  limit: 50
```

Gets: Volume, KD, CPC, Intent for each keyword variant.

### 4.3. Keyword Grouping

```
PRIMARY KEYWORD      → H1 + Title + opening sentence
SECONDARY KEYWORDS   → main H2s (3-5 keywords)
LSI/SEMANTIC         → H3 + body text
LONG-TAIL            → FAQ section + internal anchor text
```

> **Kiểm tra co-primary:** nếu một biến thể của từ khóa chính có volume
> cao hơn hẳn primary, đưa nó vào H1 + Meta Title + câu mở đầu như
> co-primary. Bỏ qua sẽ mất phần lớn volume của cluster.

### 4.3.5 — Macro/Micro Context Gate (lọc keyword phụ trước khi vào bảng Kept/Excluded)

**Không nhầm với 5.2 (Long-form/Short-form)** — đây là trục *mức độ
liên quan chủ đề* (semantic proximity với H1), khác trục *độ dài
section* ở Bước 5.2. Hai trục độc lập: một keyword có thể vừa thuộc
Micro Context vừa nằm trong section Long-form.

**a) Phân loại trước — Macro Context vs Micro Context**

- **Macro Context** = chủ đề chính của trang (H1/Title). Main Content
  phải xoay quanh đây.
- **Micro Context** = chủ đề phụ liên quan, chỉ hợp lệ trong
  Supplementary Content.
- Nếu keyword đại diện một **search intent khác hẳn** Macro Context
  (vd "định cư" trong bài "vé máy bay đi Mỹ") → đây KHÔNG phải Micro
  Context, mà là chủ đề cần trang riêng trong Topical Map. Loại khỏi
  outline này, note lại để đưa vào Bước 1.3 (Search Intent) làm case
  tách trang.

**b) Cổng lọc R/P/P — chạy TUẦN TỰ, không đếm phiếu ngang hàng**

> **Sửa so với bản gốc:** bản gốc dùng luật "≥2/3 tiêu chí trả lời
> LOẠI → bỏ", nhưng chính bảng tiêu chí gốc đã ghi rõ Popularity có
> ngoại lệ ("0 volume vẫn giữ nếu Relevance+Prominence cao") — nghĩa
> là 3 tiêu chí không đứng ngang hàng. Đếm phiếu 2/3 có thể mâu thuẫn
> với chính ngoại lệ đó. Thay bằng cổng tuần tự theo thứ tự ưu tiên:

```
1. Relevance = LOẠI (không phục vụ Macro Context)
   → LOẠI ngay, dừng tại đây. Không xét tiếp Prominence/Popularity.

2. Relevance = GIỮ, Prominence = GIỮ (thiếu keyword này bài mất trọng tâm)
   → GIỮ, bất kể Popularity = 0 hay có volume.
   → Đặt ở Main Content (xem 5.1).

3. Relevance = GIỮ, Prominence = LOẠI (chỉ là chi tiết phụ)
   → Xét Popularity:
     - Có demand thật (volume hoặc autocomplete xác nhận) → GIỮ,
       đặt ở Supplementary Content (5.1), KHÔNG tách H2 riêng.
     - 0 volume kéo dài, không có tín hiệu demand khác → LOẠI.
```

**c) Contextual Breakage test (bài test cuối, cấp câu/đoạn)**

Trước khi chốt vị trí trong outline (Step 5.1), tự hỏi: "Đoạn chứa
keyword phụ này còn trả lời được câu hỏi chính của H1 không?"
- Còn → giữ nguyên vị trí đã chốt ở (b).
- Không còn → tách H3 riêng hoặc loại khỏi bài, không nhồi.

**Cột `Lý do` ở bảng Kept/Excluded (4.4) PHẢI dùng nhãn từ cổng lọc
này** (vd "LOẠI — Relevance thấp, intent khác", "GIỮ — Prominence cao,
Main Content", "GIỮ — Micro Context, Supplementary Content, demand xác
nhận qua autocomplete") thay vì ghi chung chung "volume thấp".

> **Độ tin cậy & cần review:** cổng lọc tuần tự này là suy luận chuẩn
> hóa lại từ tài liệu gốc (Semantic SEO.pptx.txt + Topical Map SOP mục
> 9), ~70-75% — cao hơn bản đếm phiếu gốc (~55-60%) vì giải quyết được
> mâu thuẫn nội tại với ngoại lệ Popularity, nhưng vẫn cần Long Xuân
> chạy thử trên vài case thật (đặc biệt case biên: Relevance=GIỮ,
> Prominence=LOẠI, Popularity=GIỮ nhưng volume rất thấp) trước khi coi
> là luật cứng cho content team.

### 4.4 — Output bắt buộc: bảng Kept/Excluded

Sau khi enrich volume, **LUÔN** xuất bảng đầy đủ MỌI từ khóa trong pool
(kể cả từ related_searches / PAA / suggestions), đánh dấu Kept/Excluded +
lý do — **kể cả khi user không hỏi lại**. Không lọc âm thầm.

Cột bắt buộc:

```
| Keyword | Volume | Nguồn | Kept / Excluded | Lý do |
```

`Nguồn` = user-provided / related_search / PAA / AIO-question / suggestion / autocomplete
→ có cột này thì audit "cụm Bước 1 có sống sót không" chỉ bằng cách lọc
theo nguồn.

> **Phụ thuộc 4.0 ↔ 4.4 (đọc kỹ):** 4.4 chỉ giải trình được những gì ĐÃ
> vào pool. Nếu một cụm chưa bao giờ được đưa vào pool (vd đổi tool rồi
> lặng lẽ không generate), bảng Kept/Excluded vẫn sót nó. Vì vậy 4.0 và
> 4.4 là một **CẶP không tách rời**: 4.0 bơm đủ nguồn vào pool, 4.4 buộc
> mọi thứ trong pool phải được giải trình. Áp một cái mà thiếu cái kia thì
> lỗ hổng vẫn còn.

---

## STEP 5 — OUTLINE CONSTRUCTION

### 5.1. Standard Layout

```
H1: {Main title — contains PRIMARY keyword naturally}

Intro paragraph (50-80 words):
- Opening hook
- Mention PRIMARY keyword in first sentence
- Promise to the reader

H2 (1): {MUST HAVE from Frequency Matrix}
  H3 (1.1): ...
  H3 (1.2): ...

H2 (2): {MUST HAVE from Frequency Matrix}
  H3 (2.1): ...

H2 (3): {SHOULD HAVE}
  H3 (3.1): ...

H2 (4): {COULD HAVE — differentiator}

H2 (5): FAQ
  H3: [PAA Question 1]
  H3: [PAA Question 2]
  H3: [PAA Question 3]

Conclusion (CTA):
- Summary
- Internal link suggestions
- Call-to-action
```

> **Nếu SERP có AI Overview:** áp checklist 1.5.7 cho toàn bộ H2 —
> mỗi H2 mở đầu bằng đoạn trả lời trực tiếp 40–60 từ, dữ liệu định
> lượng đặt trong bảng có đơn vị, số liệu ghi mốc thời gian + nguồn.

> **Đặt keyword phụ:** vị trí Main Content vs Supplementary Content của
> mỗi keyword phụ đã được quyết định ở Bước 4.3.5 (Macro/Micro Context
> Gate) — Bước 5.1 chỉ lắp vào đúng vị trí đã chốt, không tự quyết lại.

### 5.2. Classify LONG-FORM vs SHORT-FORM (độ dài section)

> **v2.2 — đổi tên từ "MACRO vs MICRO":** tên cũ trùng với "Macro
> Context / Micro Context" ở Bước 4.3.5, nhưng là 2 trục khác nhau
> (độ dài section vs mức độ liên quan chủ đề với H1). Đổi tên để
> content team không đọc nhầm 2 khái niệm trong cùng 1 file.

Mark each H2 as:
- **LONG-FORM**: Long section, multiple H3s, >300 words — provides depth
- **SHORT-FORM**: Short section, 1-2 paragraphs, <200 words — quick supporting facts

Recommended ratios:
- Informational: ≥60% LONG-FORM
- Commercial: ≥50% LONG-FORM
- Landing page: ≥40% LONG-FORM

### 5.3. Word Count Estimate

```
Estimate = (number of H2s × 200) + (number of H3s × 100) + (intro 80 + conclusion 100)
```

Compare to Top 3 SERP: target ≥80% of the top-ranking page's word count.

---

## STEP 6 — META & SCHEMA

### 6.1. Meta Title

```
Rules:
- Max 60 characters
- PRIMARY keyword within the first 30 characters
- Add a compelling modifier: number, year, "best", "complete", "2026"
- Format: {Keyword} {Modifier} | {Brand if applicable}
```

Suggest 3 options for user to choose.

### 6.2. Meta Description

```
Rules:
- 140-160 characters
- PRIMARY keyword within the first 120 characters
- Benefit + CTA
- Avoid duplication with other pages on the site
```

Suggest 2 options.

### 6.3. Schema JSON-LD Skeleton

Choose @type based on page type + entity from Step 3:

```json
// Blog/Article
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "",
  "author": { "@type": "Person", "name": "" },
  "datePublished": "",
  "dateModified": "",
  "mainEntityOfPage": ""
}

// FAQ
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "",
      "acceptedAnswer": { "@type": "Answer", "text": "" }
    }
  ]
}

// Product / Service — depending on page type
```

> Ưu tiên `@type` cụ thể nhất khớp với entity ở Bước 3 (ví dụ `Airport`,
> `LocalBusiness`, `TouristAttraction`) thay vì `Place`/`Thing` chung —
> giúp Google khớp entity với Knowledge Panel.

---

## STEP 7 — WRITER BRIEFING

The briefing handed to the writer must include:

```markdown
# BRIEF: {Focus Keyword}

## 1. Basic Info
- Focus Keyword:
- Co-primary Keyword (nếu có):
- Search Volume:
- KD:
- Search Intent:
- Target Word Count:
- Deadline:

## 2. SERP Context
- Top 3 competitors (URL)
- Dominant format
- SERP Features to target: AI Overview / Featured Snippet / PAA / ...
- AIO snapshot date + cited sources

## 3. Tone of Voice
- Target persona
- Tone: [professional / friendly / authoritative / casual]
- POV: first person / second person / third person
- Good sample sentence / bad sample sentence

## 4. Complete Outline
[paste outline from Step 5]

## 5. Keyword Map
| Section | Primary KW | Secondary | LSI |
|---------|-----------|-----------|-----|
| H1      |           |           |     |
| Intro   |           |           |     |
| H2 (1)  |           |           |     |
...

## 6. Meta
- Title (3 options):
- Description (2 options):
- Schema @type:

## 7. Internal Link Suggestions
- Link to: [URL 1] — suggested anchor: "..."
- Link to: [URL 2] — suggested anchor: "..."
- Reverse link: trang nào nên trỏ NGƯỢC về bài này?

## 8. External Sources (citations)
- Which statistics need a source
- Which entities need a Wikipedia/official site reference

## 9. Must-Have Elements
- [ ] Primary keyword in H1
- [ ] Co-primary keyword in H1 + Title + opening (nếu có)
- [ ] Primary keyword in opening sentence
- [ ] Mỗi H2 mở đầu bằng đoạn trả lời trực tiếp 40–60 từ (nếu SERP có AIO)
- [ ] FAQ section with 5-7 questions from PAA/autocomplete
- [ ] CTA at the end
- [ ] Schema markup with correct @type
- [ ] Lịch review lại cho các section có tính thời sự
- [ ] Mọi keyword phụ đã qua cổng lọc 4.3.5 (Relevance → Prominence →
      Popularity) và nối được với Title/H1 — không nhồi từ khóa dưới
      danh nghĩa "phủ rộng"
```

---

## FINAL OUTPUT

The skill returns to the user:

1. **SERP Analysis Summary** (Step 1)
2. **AI Overview Deconstruction** (Step 1.5 — nếu có AIO)
3. **Heading Frequency Matrix** (Step 2)
4. **Entity Map** (Step 3)
5. **Keyword Map with volume/KD** (Step 4) — kèm **bảng Kept/Excluded** (4.4)
6. **Full Outline** (Step 5)
7. **Meta Title/Description options + Schema skeleton** (Step 6)
8. **Writer Briefing** (Step 7) — markdown format ready to paste into a doc

> **Định dạng bàn giao:** luôn xuất markdown trong chat trước. Chỉ tạo
> file Word/Excel khi user yêu cầu rõ sau khi đã review.

---

## PROHIBITED

This skill does NOT:
- Write the full article content (that's the job of the `content-writing` skill)
- Skip SERP analysis steps (Steps 1-2 are mandatory)
- Auto-select a keyword when the user has already provided one
- Generate an outline without actual SERP data
- **Copy số liệu trực tiếp từ AI Overview mà không verify nguồn chính chủ**
- **Đảo thứ tự H2 chỉ vì AIO xếp khác** (xem 1.5.4)
- **Bỏ related_searches / PAA của Bước 1 ra khỏi keyword pool** (xem 4.0)
- **Lọc bỏ từ khóa mà không xuất bảng Kept/Excluded** (xem 4.4)
- **Giữ keyword phụ trong outline mà không chạy qua cổng lọc 4.3.5**
  (Relevance → Prominence → Popularity) hoặc không gán rõ Main Content
  / Supplementary Content khi đặt vào outline (5.1)

---

## NOTES

- If SerpAPI quota is exhausted → fall back to manual `web_search` + `web_fetch`
- If Ahrefs is unavailable → use Google Keyword Planner MCP as a volume source
- If Knowledge Graph doesn't match an entity → skip Step 3, it's not mandatory
- For Vietnamese articles, set `hl: "vi"` and `location: "Vietnam"`
- For English articles, set `hl: "en"` and `location: "United States"` (or target country)
- **PAA vắng mặt có 2 nguyên nhân khác nhau:**
  - PAA vắng tự nhiên (keyword quá hẹp) → dùng autocomplete thay thế
  - PAA bị AI Overview thay thế → dùng `ai_overview.related_questions` +
    autocomplete. Ghi rõ nguyên nhân trong outline, đừng im lặng bỏ qua.
- **Zero-volume trên long-tail tiếng Việt là hành vi bình thường của công
  cụ**, không phải lỗi dữ liệu. Vẫn giữ làm secondary nếu autocomplete
  xác nhận demand thật. → cụm zero-volume vẫn phải xuất hiện trong bảng
  Kept/Excluded (4.4) với lý do rõ ràng, không xóa lặng lẽ.
- **Khi đổi tool giữa chừng** (SerpApi → autocomplete → Keyword Tool…):
  nêu rõ việc đổi + carry pool 4.0. Đây là lỗi hành vi hay tái phát —
  4.4 là lưới an toàn cuối, nhưng chỉ hiệu quả nếu 4.0 đã bơm đủ pool.
- Trước khi dựng outline, luôn kiểm tra cannibalization với các URL đã có
  trên site (`site:domain.com {keyword}`).

---

## CHANGELOG

### v2.2
**Mới:**
- `STEP 4.3.5 — Macro/Micro Context Gate`: tiêu chí lọc keyword phụ
  trước khi vào bảng Kept/Excluded (4.4), gồm (a) phân loại Macro
  Context vs Micro Context — tách trường hợp intent khác cần trang
  riêng; (b) cổng lọc Relevance → Prominence → Popularity chạy TUẦN
  TỰ (sửa từ luật đếm phiếu "≥2/3 tiêu chí LOẠI" của bản gốc, vì bản
  gốc mâu thuẫn với chính ngoại lệ đã ghi cho Popularity); (c)
  Contextual Breakage test cấp câu/đoạn trước khi chốt vị trí ở 5.1.
- Bước 5.1: thêm ghi chú tham chiếu 4.3.5 khi đặt keyword phụ vào
  Main Content / Supplementary Content.
- Bước 5.2: **đổi tên "MACRO vs MICRO" → "LONG-FORM vs SHORT-FORM"**
  để không trùng thuật ngữ với Macro/Micro Context ở 4.3.5 (hai trục
  khác nhau: độ dài section vs mức độ liên quan chủ đề).
- Bước 7, mục 9: thêm must-have "keyword phụ đã qua cổng lọc 4.3.5".
- PROHIBITED: cấm giữ keyword phụ trong outline mà không qua cổng lọc
  4.3.5 hoặc không gán rõ Main/Supplementary Content.

**Bối cảnh (vì sao đổi ≥2/3 thành cổng tuần tự):**
> Luật gốc "≥2/3 tiêu chí trả lời LOẠI → bỏ" coi 3 tiêu chí
> (Relevance/Prominence/Popularity) ngang hàng nhau khi đếm phiếu.
> Nhưng bảng tiêu chí gốc lại ghi rõ ngoại lệ: "0 volume vẫn có thể
> giữ nếu Relevance+Prominence cao" — tức Popularity không nên có
> trọng số ngang Relevance/Prominence. Cổng tuần tự (Relevance chặn
> trước, Prominence quyết định giữa Main/Supplementary, Popularity chỉ
> là tie-breaker khi Prominence thấp) loại bỏ mâu thuẫn này. Độ tin
> cậy nâng từ ~55-60% (bản đếm phiếu) lên ~70-75%, nhưng vẫn cần Long
> Xuân review trên case thật trước khi coi là luật cứng.

### v2.1
**Mới:**
- `STEP 4.0 — Gộp nguồn từ Bước 1 vào pool`: cầu nối tường minh đưa
  related_searches + PAA + ai_overview.related_questions + list user cung
  cấp vào keyword pool TRƯỚC khi gọi tool. Pool = "sàn" cố định, audit được.
- `STEP 4.4 — Output bắt buộc: bảng Kept/Excluded`: sau enrich volume,
  LUÔN xuất bảng mọi từ khóa trong pool + đánh dấu Kept/Excluded + lý do,
  kể cả khi user không hỏi. Cột `Nguồn` để audit theo nguồn.
- Bước 4.1: thêm ràng buộc — đổi tool giữa chừng phải nêu rõ + carry pool.
- Bước 1.4: ghi chú PAA/Related Searches là nguồn keyword bắt buộc cho 4.0.
- PROHIBITED: cấm bỏ related_searches/PAA khỏi pool; cấm lọc từ khóa mà
  không xuất bảng Kept/Excluded.
- NOTES: cụm zero-volume vẫn phải nằm trong bảng Kept/Excluded.

**Bối cảnh (đọc để hiểu vì sao 4.4 là output bắt buộc, không phải guideline):**
> Có 2 loại lỗi khác nhau đã dẫn tới việc bỏ sót từ khóa:
> - **Lỗi cấu trúc (skill thiếu):** related_searches ở Bước 1 không có cầu
>   nối sang Bước 4 → sửa bằng 4.0.
> - **Lỗi hành vi (không theo rule đã có):** đổi tool giữa chừng rồi lặng
>   lẽ không generate → text skill không chặn được hành vi. 4.4 route
>   quanh nó: biến "báo cáo từ khóa bị loại" từ kỳ vọng ngầm thành
>   deliverable bắt buộc mỗi lần, để omission luôn phải lộ ra.
>
> **4.0 và 4.4 là một cặp phụ thuộc.** 4.4 chỉ giải trình được thứ đã vào
> pool; 4.0 đảm bảo pool được bơm đủ. Thiếu một trong hai, lỗ hổng vẫn còn.

### v2.0
**Mới:**
- `STEP 1.5 — AI OVERVIEW DECONSTRUCTION` (8 tiểu mục), gồm quy trình
  chẩn đoán khi AIO block 1 lệch với H2-1 dự kiến
- Bước 1.4: thêm 2 trường output — trạng thái AIO + danh sách nguồn AIO
  trích dẫn (đánh dấu domain ngoài Top 10)
- Bước 2.2: thêm cột `AIO` vào Frequency Matrix
- Bước 2.3: thêm class `MUST HAVE (AIO)`
- Bước 4.3: ghi chú kiểm tra co-primary keyword
- Bước 7: brief bổ sung co-primary, AIO snapshot, reverse link, lịch review
- NOTES: phân biệt 2 nguyên nhân PAA vắng mặt; ghi chú zero-volume;
  nhắc kiểm tra cannibalization
- PROHIBITED: cấm copy số liệu AIO chưa verify; cấm đảo thứ tự H2 theo AIO

**Nguyên tắc cốt lõi của v2.0 — đọc kỹ:**
> AIO quyết định **ĐỘ PHỦ** nội dung, KHÔNG quyết định **CẤU TRÚC**.
> Độ phủ theo AIO. Thứ tự theo Top 3 organic. Số liệu theo nguồn chính chủ.

### v1.0
- 7-step workflow gốc
