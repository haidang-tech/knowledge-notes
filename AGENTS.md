# AGENTS.md — Study Scrapbook (4 môn học)

Tài liệu này giúp AI/coding agent hiểu toàn bộ dự án mà **không cần đọc hết 25 file HTML**.
Đọc file này trước khi sửa bất cứ thứ gì.

---

## 1. Tổng quan

- **Loại dự án:** website tĩnh thuần HTML/CSS/JS (không build, không framework, không package.json, có git).
- **Mục đích:** sổ tay học tập (study scrapbook) cho **4 môn**, mỗi chương là 1 trang HTML độc lập chứa: bài học tiếng Việt, sơ đồ SVG nội tuyến, code/ví dụ, bài quiz và các **Interactive Lab** chạy bằng JS thuần.
- **Chạy:** mở trực tiếp `index.html` bằng trình duyệt (offline OK). Triển khai tĩnh kiểu GitHub Pages.
- **Ngôn ngữ UI:** tiếng Việt (giữ thuật ngữ chuyên ngành tiếng Anh). `<html lang="vi">`.
- **Tổng số file:** **25 HTML** = 1 `index.html` (hub) + **24 chương**.

### Cây thư mục

```
D:\knowledge-notes\
├── index.html                          # Hub duy nhất: liệt kê 24 chương của 4 môn
├── AGENTS.md                           # File này
├── README.md                           # Giới thiệu dự án cho người đọc
├── DW-DM\                              # MIS3009 — Kho & Khai phá dữ liệu (7 chương)
│   ├── chapter-1-data-warehouse-overview.html
│   ├── chapter-2-data-warehouse-schemas.html
│   ├── chapter-3-olap.html
│   ├── chapter-4-overview-of-data-mining.html
│   ├── chapter-5-data-classification.html
│   ├── chapter-6-data-clustering.html
│   └── chapter-7-association-rules.html
├── Digital-Transformation\             # Chuyển đổi số (5 chương)
│   ├── chapter-1-overview-of-digital-transformation.html
│   ├── chapter-2-digital-transformation-strategy.html
│   ├── chapter-3-digital-transformation-roadmap.html
│   ├── chapter-4-digital-maturity-assessment.html
│   └── chapter-5-digitization-and-internal-process-digitalization.html
├── DA-with-Python\                     # Phân tích dữ liệu bằng Python (7 chương)
│   ├── chapter-1-business-analytics.html
│   ├── chapter-2-numpy.html
│   ├── chapter-3-pandas.html
│   ├── chapter-4-data-preprocessing.html
│   ├── chapter-5-tests-of-hypothesis.html
│   ├── chapter-6-data-mining-regression.html
│   └── chapter-7-time-series-forecasting.html
└── Research-method\                    # RMD3001 — Phương pháp nghiên cứu khoa học (5 chương)
    ├── chapter-1-overview-of-scientific-research.html
    ├── chapter-2-identifying-research-urgency-and-the-research-problem.html
    ├── chapter-3-citation-methods.html
    ├── chapter-4-literature-review.html
    └── chapter-5-scale-development-and-questionnaire-design.html
```

**Không có** `index.html` riêng trong 4 thư mục con. Mọi nút "Trang chủ / Mục lục" của chapter đều trỏ `../index.html`.

---

## 2. Quy ước chung bắt buộc (đã thống nhất)

Mỗi file chapter phải có đủ các thành phần sau:

| Thành phần | Quy ước |
|---|---|
| `<title>` | `Chapter 0N: <Tên chương> — <Tên môn> Scrapbook` (số 2 chữ số). Tên môn: `MIS3009 Study Scrapbook`, `Digital Transformation Scrapbook`, `Python for Data Analysis Scrapbook`, `Research Method Scrapbook`. |
| `<head>` | `charset UTF-8`, viewport, font Google (mỗi bộ font riêng — xem bảng dưới) |
| CSS | Nhúng trong `<style>`, mỗi bộ có palette CSS riêng — **không dùng file CSS ngoài** |
| JS | Nhúng trong `<script>` cuối `<body>`, không import module ngoài |
| SVG | Nội tuyến, không load ảnh ngoài (trừ font Google) |
| Thanh điều hướng trên | Có nút về trang chủ `../index.html`, nav-mini prev/next, checkbox "Đánh dấu đã đọc" |
| Footer cuối trang | DA-with-Python, DT & Research-method: 3 `nav-card` (Chương trước / Trang chủ / Chương tiếp theo). DW-DM: 2 `nav-card` (`prev` + `next`); ch1 `prev` trỏ `../index.html`, ch7 `next` trỏ `../index.html` ("Hoàn thành! →"). |
| Link chapter cùng bộ | Tương đối trong cùng thư mục, **không có `./`** (vd `chapter-2-numpy.html`) |
| Link về hub | Luôn `../index.html` |
| Anchor về đầu trang | `<main ... id="top">` (mỗi bộ đặt trên thẻ `<main>`/wrapper tương ứng) |
| Section id | `#sec-1`… (DA), `#sec1`… (DW-DM), `#ch1-s1`… (DT), id mô tả như `#big-picture`, `#foundations`, `#synthesis`… (Research-method) — giữ đúng convention của bộ đó |

### Bốn bộ khác nhau về CSS/JS nội bộ (được phép, không cần đồng nhất 100%)

| | DW-DM | Digital-Transformation | DA-with-Python | Research-method |
|---|---|---|---|---|
| Font | Be Vietnam Pro + Patrick Hand | Be Vietnam Pro + Patrick Hand | Be Vietnam Pro + JetBrains Mono + Mali + Patrick Hand | Be Vietnam Pro + IBM Plex Mono + Patrick Hand |
| Biến màu chính | `--paper`, `--ink`, `--line`, `--butter`, `--mint`… | `--paper`, `--ink`, `--line`, `--ch-accent`, `--ch-accent-dark`, `--ch-tape` | `--paper`, `--card`, `--accent`, `--accent-bg`, `--ink-soft`, `--rule`… | `--paper`, `--paper-deep`, `--card`, `--ink`, `--accent`, `--accent-bg`, `--accent-tape`… |
| Ribbon class | `.ribbon` > `.ribbon-inner` > `.ribbon-left` / `.ribbon-right` | `.top-ribbon` > `.ribbon-inner` > `.ribbon-left` / `.ribbon-right` | `.ribbon-nav` > `.ribbon-inner` > `.ribbon-brand` / `.ribbon-links` / `.ribbon-chnav` / `.ch-switcher` | `.top-ribbon` > `.ribbon-inner` > `.ribbon-left` / `.toc-pills` / `.ribbon-right` |
| Nút home | `.back-home` (trong `.ribbon-left`) | `.home-btn` (trong `.ribbon-left`) | `.ribbon-home` (đầu `.ribbon-inner`) | `.home-pill` (trong `.ribbon-left`) |
| Prev/next mini trên ribbon | `.nav-mini` (chỉ ch1 có next, ch7 chỉ có prev) | `.nav-mini` (ch1 chỉ next, ch5 chỉ prev) | `.nav-mini` trong `.ribbon-chnav` (ch1 chỉ next, ch7 chỉ prev) | `.nav-mini` trong `.ribbon-right` (ch1 chỉ next, ch5 chỉ prev) |
| Checkbox đã đọc | `.done-toggle#doneToggleLabel` > `input#chapterDoneChk` | `.done-toggle#chapterDoneLabel` > `input#chapterDoneCheck` | `.done-toggle#chapterDoneLabel` > `input#chapterDoneChk` | `.done-toggle#chapterDoneLabel` > `input#chapterDoneChk` + `#chapterDoneText` |
| Chapter id trong JS | `<body data-chapter-id="chN">` | `const CHAPTER_ID = "chN"` | `<body data-chapter-id="chN">` | `<body data-chapter-id="chN">` + `const CHAPTER_ID = "chN"` trong IIFE đầu |
| Footer nav | `<nav class="chapter-nav">` + 2 card `.nav-card.prev` / `.nav-card.next` (ch1 prev → `../index.html`; ch7 next → `../index.html`) | `<nav class="chapter-footer-nav">` + 3 card `.nav-card` / `.center` / `.right` | `<nav class="chapter-footer-nav">` + 3 card `.nav-card` / `.center` / `.right` | `<nav class="chapter-footer-nav">` + 3 card `.nav-card` / `.center` / `.right` |
| Scroll progress | `.scroll-progress-wrap` > `#scrollProgressBar` | `.scroll-track` > `#scrollProgressFill` | `#progress-wrap` > `#progress-bar` | `.progress-track` > `#progressFill` |
| Footer credit | `MIS3009 — Data Warehousing & Data Mining • Scrapbook Study Guide …` | `… • Digital Transformation Scrapbook …` | `Scrapbook Study Guide • Khóa học Phân tích dữ liệu bằng Python (2026) …` | `Sổ tay học tập tương tác • RMD3001 – Phương pháp nghiên cứu khoa học (Faculty of Business Administration, DUE) …` |
| CSS đã thêm khi thống nhất format | `.nav-mini` | (có sẵn) | block `/* Unified chapter chrome … */` (`.ribbon-home`, `.ribbon-chnav`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`) đặt trước `/* Responsive */` | block `/* Unified chapter chrome (nav-mini, done-toggle, footer nav) */` (`.ribbon-right`, `.nav-mini`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`) đặt trước `/* Responsive tweaks */` |

> Lưu ý marker CSS: DA-with-Python có marker `/* Responsive */`; Research-method có marker `/* Responsive tweaks */`. **Đừng xóa các marker này** (script/kiểm tra dựa vào nó). Ở cả 4 bộ, CSS chuẩn hóa dùng các class chung tên: `.nav-mini`, `.done-toggle`; DT/DA/RM dùng chung `.chapter-footer-nav` + `.nav-card`.

### localStorage — 4 key tiến độ riêng

| Môn | `STORAGE_KEY` (trong chapter) | Key trong `index.html` |
|---|---|---|
| DW-DM | `scrapbook_dwdm_7chapters_progress_v1` | `STORAGE_KEYS.dwdm` |
| Digital-Transformation | `scrapbook_digital_transformation_5ch_progress_v1` | `STORAGE_KEYS.dt` |
| DA-with-Python | `scrapbook_da_python_7ch_progress_v1` | `STORAGE_KEYS.da` |
| Research-method | `scrapbook_research_method_5ch_progress_v1` | `STORAGE_KEYS.rm` |

- Dữ liệu lưu: object JSON dạng `{ "ch1": true, "ch2": false, ... }` (id nội bộ `ch1`…`chN`, **không** prefix theo môn).
- Chapter đọc/ghi key của môn mình; index đọc/ghi cả 4 key, mỗi môn 1 object riêng trong biến `progress = { dwdm, dt, da, rm }`.
- **Không đổi tên 4 key này** nếu không muốn người dùng mất tiến độ đã tick.
- DT còn dùng thêm key phụ cho checkbox mục tiêu: `STORAGE_KEY + "_goals_" + CHAPTER_ID + "_" + cb.dataset.goal` (value `"1"`).
- Tương tự, Research-method dùng key phụ cho checklist trong lab: `rmd3001_chk_<data-store-key>` (value JSON object theo id checkbox) — không phải key tiến độ chương.

---

## 3. `index.html` — hub duy nhất

Cấu trúc code trong `<script>` cuối file:

1. `STORAGE_KEYS` — map 4 môn → 4 key localStorage.
2. `SUBJECTS` — `{ dwdm: { label: "MIS3009 • DW & DM", total: 7 }, dt: { label: "Chuyển đổi số", total: 5 }, da: { label: "Python for Data Analysis", total: 7 }, rm: { label: "RMD3001 • Research Method", total: 5 } }`.
3. `chapters` — mảng **24 object**, mỗi object có các trường:
   ```js
   {
     id: "ch1",                 // trùng data-chapter-id / CHAPTER_ID của chapter (ch1…chN)
     subject: "dwdm" | "dt" | "da" | "rm",
     number: "Chapter 01",      // hiển thị trên pill
     partLabel: "DW • Ch 1",    // badge nhỏ: DW • , DM • , DT • , DA • , RM •
     title: "...",              // tên chương hiển thị
     description: "...",        // mô tả ngắn cho card
     lab: "Lab: ...",           // tag lab
     href: "./DW-DM/chapter-1-....html",  // đường dẫn từ index (có ./TÊN_THƯ_MỤC/)
     color: "#d4f1e4",          // màu pill chapter (--pill-bg)
     tapeColor: "#fef0b3",      // màu washi tape
     tilt: "-1.1deg",           // --tilt xoay card
     tapeTilt: "-3deg"          // --tape-tilt
   }
   ```
   Thứ tự mảng: **7 DW-DM → 5 DT → 7 DA → 5 RM** (tổng 24).
4. Hàm/logic:
   - `loadProgress(subject)` / `saveProgress(subject)` — đọc/ghi `localStorage`.
   - `isDone(ch)` — `progress[ch.subject][ch.id]`.
   - `updateProgressUI()` — cập nhật `#progressText`, `#progressFill`, `#progressBar`, `#spCount-<subject>`, `#spFill-<subject>` (4 thanh tiến độ môn).
   - `render()` — lọc theo `currentFilter` (`all | dwdm | dt | da | rm | todo | done`) + keyword search (number, title, description, lab, href, subject label); dựng card `.polaroid` bằng `innerHTML`, gắn listener cho checkbox (`data-subject`, `data-id`).
   - `filterButtons` — nút `.filter-btn[data-filter]` trong hero; `searchInput` là `#searchInput`; grid là `#chapterGrid`; empty state là `#emptyState`.
5. HTML chính:
   - `nav.ribbon`: brand "Study Scrapbook • 4 Môn", tổng tiến độ `0 / 24`.
   - `header.hero`: tag, `h1`, mô tả, `.subject-progress` (4 ô `.sp-item[data-subject="dwdm"|"dt"|"da"|"rm"]`), `.controls` (search + filter buttons: Tất cả 24, DW & DM 7, Chuyển đổi số 5, Python DA 7, Research Method 5, Chưa đọc, Đã đọc).
   - `.divider` ("Danh sách 24 chương học"), `#chapterGrid.grid`, `#emptyState`, `aside.sticky-note` (1 đoạn khích lệ ngắn bằng tiếng Anh).
   - `footer`.

### Khi thêm/xóa/sửa chương phải cập nhật đồng bộ
- Mảng `chapters` trong `index.html`.
- Số đếm trong nhãn filter buttons + text "Danh sách N chương học" + `aria-valuemax` của `#progressBar` + text mặc định "Đã xem 0 / N chapters" + `aria-label` của grid.
- `SUBJECTS[subject].total` và `spCount-*` mặc định.
- Sticky-note khích lệ (không chứa số liệu cần đồng bộ).
- Nếu thêm bộ môn mới: thêm entry `STORAGE_KEYS` + `SUBJECTS`, CSS `.sp-item[data-subject="…"] .sp-fill`, `.part-badge` (dùng chung) / màu pill, filter button `data-filter`, nhánh lọc trong `render()`, 1 ô `.sp-item` trong hero, và cập nhật `progress` khởi tạo + grid `.subject-progress`.

---

## 4. Cấu trúc 1 file chapter (mẫu chung)

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chapter 0N: … — … Scrapbook</title>
  <link rel="preconnect" ...> ×2
  <link href="https://fonts.googleapis.com/css2?…" rel="stylesheet">
  <style> … CSS riêng của bộ + CSS chuẩn hóa … </style>
</head>
<body [data-chapter-id="chN"]>
  <!-- ribbon/top nav: home link, brand+chapter title, nav-mini prev/next, checkbox đã đọc, scroll progress -->
  <main … id="top">
    <header/hero> Chapter badge, h1, subtitle
    <div class="note-box note-abstract"> (DW-DM) / <div class="sticky abstract"> (RM/DA) / <section class="hero-card"> (DT) — tổng quan chương
    <nav toc-bar> các mục nhanh
    <section class="section-card" id="…"> nhiều section bài học + SVG diagram-polaroid + lab cards + quiz
    <nav class="chapter-footer-nav"> 3 nav-card prev / home / next (DW-DM: 2 card)
    <p class="footer-note"> credit (hoặc footer class riêng của bộ)
  </main>
  <!-- (DW-DM có nút .to-top) -->
  <script> … JS: done toggle + scroll progress + lab logic … </script>
</body>
</html>
```

### JS mẫu cho checkbox đã đọc (DA-with-Python — pattern chuẩn)

```js
const STORAGE_KEY = "scrapbook_da_python_7ch_progress_v1";
function loadChapterProgress() {
  try { return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}"); } catch { return {}; }
}
function saveChapterProgress(obj) {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(obj)); } catch {}
}
// đọc document.body.dataset.chapterId, set checkbox #chapterDoneChk,
// toggle class .checked trên #chapterDoneLabel, đổi text span thành "Đã đọc xong" / "Đánh dấu đã đọc"
```

Các bộ khác:
- **DW-DM:** body `data-chapter-id`, `#doneToggleLabel` / `#chapterDoneChk`, class `.checked`.
- **DT:** `const CHAPTER_ID = "chN"`, `#chapterDoneLabel` / `#chapterDoneCheck` / `#chapterDoneText`, class `.is-done`.
- **Research-method:** body `data-chapter-id="chN"` + `const CHAPTER_ID = "chN"` trong IIFE đầu; `STORAGE_KEY = "scrapbook_research_method_5ch_progress_v1"`; `#chapterDoneLabel` / `#chapterDoneChk` / `#chapterDoneText`; class `.is-done`; text `"Đã đọc xong"` / `"Đánh dấu đã đọc"`.

---

## 5. Checklist khi sửa dự án

- **Sửa link:** chapter cùng thư mục dùng tên file trực tiếp (không `./`); về hub luôn `../index.html`; từ index dùng `./TÊN_THƯ_MỤC/tên-file.html`.
- **Không đổi** 4 `STORAGE_KEY` và id `chN` của chương đang có.
- **Không sửa nội dung bài học/SVG/lab** khi đang làm task về format/link.
- **CSS:** chỉ thêm block/class mới, không phá class cũ; giữ marker `/* Responsive */` ở DA và `/* Responsive tweaks */` ở RM.
- **Title** phải theo đúng pattern mục 2 (số 2 chữ số `0N`) với đúng hậu tố môn.
- **Đồng bộ index ↔ chapter:** link, số chương, mô tả, lab tag, màu không bắt buộc khớp CSS chapter.
- **Kiểm tra sau khi sửa:**
  1. Mọi `href` nội bộ (trừ `#…`, `http…`, `mailto:`, placeholder `${…}`) phải trỏ tới file tồn tại (tính theo thư mục chứa file).
  2. Không còn `href="./index.html"` hoặc `href="index.html"` thiếu `../` trong **4 thư mục con**.
  3. Tất cả `<script>` parse được bằng `new vm.Script(...)` (Node).
  4. `index.html`: `chapters.length === 24`, đúng **7/5/7/5** theo subject (`dwdm`/`dt`/`da`/`rm`), `href` không trùng, `id` không trùng trong cùng subject.
- Có thể tạo script Node tạm (ngoài repo, ví dụ trong `%TEMP%`) để kiểm tra các mục trên.

## 6. Ghi chú nhỏ đã biết

- `DA-with-Python`: 2 tiêu đề chứa dấu em dash trong tên chương nên `<title>` có 2 dấu `—` (vd `Chapter 02: NumPy — Numerical Python — Python for Data Analysis Scrapbook`) — bình thường.
- `Digital-Transformation` dùng `&` thô trong `<title>` chương 5 — pre-existing, trình duyệt chấp nhận.
- `DA-with-Python` không có CSS class `.ch-switcher` dùng trên mobile: bộ này ẩn `.ch-switcher` và `.ribbon-links` ở `max-width: 720px`.
- `Research-method` giữ `<h1>` dạng "Chương N: …" (tiếng Việt) trong khi `<title>` dùng "Chapter 0N: … — Research Method Scrapbook". Section id là id mô tả: ch1 `#big-picture, #foundations, #types, #process, #quality, #synthesis`; ch2 `#big-picture, #urgency, #topic, #variables, #proposal, #synthesis`; ch3 `#big-picture, #intext, #reflist, #apa, #synthesis`; ch4 `#big-picture, #types, #workflow, #writing, #synthesis`; ch5 `#big-picture, #scale-dev, #scale-types, #questionnaire, #synthesis`. Giữ nguyên id khi sửa.
- `Research-method` dùng `.lab-card` / `.lab-badge` / `.lab-title` cho lab & checklist (một số checklist lưu tiến độ riêng bằng `rmd3001_chk_<data-store-key>`, không liên quan key tiến độ chương).
- `index.html` có CSS `.sp-item[data-subject="rm"] .sp-fill { background: #b07cc6; }` và `.subject-progress` dùng 4 cột.
- Mỗi chapter là file tự chứa hoàn chỉnh (~1000–2000 dòng; DA ch7 ngoại lệ ~2800 dòng); khi sửa nên dùng tìm chuỗi chính xác (edit theo pattern) thay vì viết lại toàn file.
