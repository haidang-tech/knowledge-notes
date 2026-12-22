# AGENTS.md — Study Scrapbook (6 môn học)

Tài liệu này giúp AI/coding agent hiểu toàn bộ dự án mà **không cần đọc hết 42 file HTML**.
Đọc file này trước khi sửa bất cứ thứ gì. Mọi trạng thái mô tả dưới đây đã được đồng bộ và kiểm tra trên toàn repo.

---

## 1. Tổng quan

- **Loại dự án:** website tĩnh thuần HTML/CSS/JS (không build, không framework, không package.json, có git).
- **Mục đích:** sổ tay học tập (study scrapbook) cho **6 môn**, mỗi chương là 1 trang HTML độc lập chứa: bài học tiếng Việt, sơ đồ SVG nội tuyến, code/ví dụ, bài quiz và các **Interactive Lab** chạy bằng JS thuần.
- **Chạy:** mở trực tiếp `index.html` bằng trình duyệt (offline OK). Triển khai tĩnh kiểu GitHub Pages.
- **Ngôn ngữ UI:** tiếng Việt (giữ thuật ngữ chuyên ngành tiếng Anh). `<html lang="vi">`.
- **Tổng số file:** **42 HTML** = 1 `index.html` (hub) + **41 chương**.

### Cây thư mục

```
D:\knowledge-notes\
├── index.html                          # Hub duy nhất: liệt kê 41 chương của 6 môn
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
├── Research-method\                    # RMD3001 — Phương pháp nghiên cứu khoa học (5 chương)
    ├── chapter-1-overview-of-scientific-research.html
    ├── chapter-2-identifying-research-urgency-and-the-research-problem.html
    ├── chapter-3-citation-methods.html
    ├── chapter-4-literature-review.html
    └── chapter-5-scale-development-and-questionnaire-design.html
├── IT-PM\                              # IT-PM — Project Management for IT (9 chương)
│   ├── chapter_1_overview_of_project_management_scrapbook.html
│   ├── chapter_2_software_development_methodologies_scrapbook.html
│   ├── chapter_3-scrum-framework-2017-scrapbook.html
│   ├── chapter_4-project-scope-management-scrapbook.html
│   ├── chapter_5_project_time_management.html
│   ├── chapter_6_project_cost_management.html
│   ├── chapter_7_project_quality_management.html
│   ├── chapter_8_project_risk_management.html
│   └── chapter_9_project_configuration_management_scrapbook.html
└── Statistic\                          # Thống kê — Statistics (8 chương)
    ├── Chapter1-kienthucnentang.html
    ├── Chapter2-Thongkemota.html
    ├── chapter-3-probability-distributions-scrapbook.html
    ├── chapter-4-inferential-statistics-scrapbook.html
    ├── Chapter5-cacphepkiemdinh.html
    ├── chapter-6-correlation-and-regression-scrapbook.html
    ├── chapter-7-advanced-statistics-scrapbook.html
    └── chapter-8-practical-tools-and-libraries-da-python-scrapbook.html
```

**Không có** `index.html` riêng trong 6 thư mục con. Mọi nút "Trang chủ / Mục lục" của chapter đều trỏ `../index.html`.
**Lưu ý:** tên file IT-PM giữ nguyên kiểu cũ (`chapter_N_...` / `chapter_N-...`) và tên file Statistic giữ nguyên kiểu `ChapterN-...` — không đổi tên để tránh hỏng link; link nội bộ vẫn dùng tên file trực tiếp không `./`.

---

## 2. Quy ước chung bắt buộc (đã thống nhất)

| Thành phần            | Quy ước                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `<!DOCTYPE html>`     | Viết hoa, dòng 1 ở **cả 42 file** (kể cả `index.html`).                                                                                                                                                                                                                                                                                                                                          |
| `<head>`              | `  <meta charset="UTF-8" />`, viewport, `<title>`, 2 `<link rel="preconnect">`, 1 `<link ... rel="stylesheet" />` Google Fonts — **tất cả thụt lề 2 space và self-closing `/>`**. `  <style>` dòng 10, dòng 11 để trống, CSS bắt đầu `:root {` ở cột 0. Cuối file có block `:root` override màu chương ở cột 0 (thuộc tính thụt 2 space), 1 dòng trống, rồi `  </style>` và `</head>` ở cột 0.   |
| `<title>`             | `Chapter 0N: <Tên chương> — <Tên môn> Scrapbook` (số 2 chữ số). Hậu tố môn: `MIS3009 Study Scrapbook`, `Digital Transformation Scrapbook`, `Python for Data Analysis Scrapbook`, `Research Method Scrapbook`, `IT-PM Study Scrapbook`, `Statistics Study Scrapbook`. |
| CSS                   | Nhúng trong `<style>`, mỗi bộ có palette CSS riêng — **không dùng file CSS ngoài**.                                                                                                                                                                                                                                                                                                              |
| JS                    | Nhúng trong `<script>` cuối `<body>`, không import module ngoài.                                                                                                                                                                                                                                                                                                                                 |
| SVG                   | Nội tuyến, không load ảnh ngoài (trừ Google Fonts).                                                                                                                                                                                                                                                                                                                                              |
| Thanh điều hướng trên | Có nút về trang chủ `../index.html`, `nav-mini` prev/next (đầu/cuối bộ chỉ có 1 nút), checkbox "Đánh dấu đã đọc", thanh scroll progress.                                                                                                                                                                                                                                                         |
| Mục lục nhanh (TOC)   | DW-DM, DT, IT-PM & Statistic: `<nav class="toc-bar">` **ngoài `<main>`, sticky dưới ribbon**, gồm `.toc-inner` > `.toc-pill` + scroll-spy `.active`. DA & RM: pill nằm ngay trong ribbon (`.ribbon-links` / `.toc-pills`) + `.active`. Bỏ nhãn "Mục lục:" và khung nét đứt ở DW-DM.                                                             |
| Footer cuối trang     | Cả 6 bộ: đúng **2 `nav-card`** trong `<nav class="chapter-footer-nav">` (Chương trước / Chương tiếp theo), **mỗi card có màu nền riêng** (xem bảng dưới). **Không có card "Mục lục / Trang chủ" ở giữa.** Ở ch1 card trái trỏ `../index.html` (nhãn "← Bắt đầu" / "Về trang chủ mục lục"); ở chương cuối card phải trỏ `../index.html` ("Hoàn tất N chương 🎉" / "Xem tiến độ tại trang chủ →"). |
| Link chapter cùng bộ  | Tương đối trong cùng thư mục, **không có `./`** (vd `chapter-2-numpy.html`).                                                                                                                                                                                                                                                                                                                     |
| Link về hub           | Luôn `../index.html` (trong 6 thư mục con, không viết `./index.html` hay `index.html`).                                                                                                                                                                                                                                                                                                          |
| Link từ `index.html`  | Dạng `./TÊN_THƯ_MỤC/tên-file.html` (vd `./DW-DM/chapter-1-data-warehouse-overview.html`).                                                                                                                                                                                                                                                                                                        |
| Anchor về đầu trang   | Mọi chapter có `<main ... id="top">` (DW-DM, IT-PM & Statistic còn có thêm nút nổi `.to-top`).                                                                                                                                                                                                                                                                                                              |
| Section id            | `#sec-1`… (DA), `#sec1`… (DW-DM, Statistic), `#ch1-s1`… (DT), id mô tả như `#big-picture`, `#foundations`, `#synthesis`… (Research-method), id mô tả `#big-picture`, `#fundamentals`, `#sec-1`… (IT-PM) — **giữ đúng convention của bộ đó khi sửa**.                                                                                                                                                        |
| Class chung           | Tên class chuẩn hóa ở cả 6 bộ: `.nav-mini`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`, `.nav-card.right`.                                                                                                                                                                                                                                                                               |
| Không dùng            | Link/ảnh/CSS/JS ngoài; `href="./chapter-*"`; card giữa ở footer nav; `<!doctype html>` chữ thường; meta/link thiếu `/>`.                                                                                                                                                                                                                                                                         |

### Các bộ khác nhau về CSS/JS nội bộ (được phép, không cần đồng nhất 100%)

|                             | DW-DM                                                                                                                       | Digital-Transformation                                                                                                              | DA-with-Python                                                                                                                                                   | Research-method                                                                                                                                                                                        |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Font                        | Be Vietnam Pro + Patrick Hand                                                                                               | Be Vietnam Pro + Patrick Hand                                                                                                       | Be Vietnam Pro + JetBrains Mono + Mali + Patrick Hand                                                                                                            | Be Vietnam Pro + IBM Plex Mono + Patrick Hand                                                                                                                                                          |
| Biến màu chính              | `--paper`, `--paper-alt`, `--ink`, `--line`, `--butter`, `--mint`, `--ch-color`…                                            | `--paper`, `--ink`, `--line`, `--ch-accent`, `--ch-accent-dark`, `--ch-tape`, `--paper-soft`…                                       | `--paper`, `--card`, `--accent`, `--accent-bg`, `--accent-dark`, `--butter`, `--ink-soft`, `--rule`…                                                             | `--paper`, `--paper-deep`, `--card`, `--ink`, `--accent`, `--accent-bg`, `--accent-tape`, `--butter`…                                                                                                  |
| Ribbon class                | `<nav class="ribbon">` > `.ribbon-inner` > `.ribbon-left` / `.ribbon-right`                                                 | `<header class="top-ribbon">` > `.ribbon-inner` > `.ribbon-left` / `.ribbon-right`                                                  | `<nav class="ribbon-nav">` > `.ribbon-inner` > `.ribbon-brand` / `.ribbon-links` / `.ribbon-chnav` / `.ch-switcher`                                              | `<nav class="top-ribbon">` > `.ribbon-inner` > `.ribbon-left` / `.toc-pills` / `.ribbon-right`                                                                                                         |
| Nút home                    | `.back-home` (trong `.ribbon-left`)                                                                                         | `.home-btn` (trong `.ribbon-left`)                                                                                                  | `.ribbon-home` (đầu `.ribbon-inner`)                                                                                                                             | `.home-pill` (trong `.ribbon-left`)                                                                                                                                                                    |
| Brand / tiêu đề trên ribbon | `.ribbon-brand` + `.dot-badge`                                                                                              | `.ribbon-title`                                                                                                                     | `.ribbon-brand` (link `#top`)                                                                                                                                    | `.chapter-badge-nav`                                                                                                                                                                                   |
| Prev/next mini trên ribbon  | `.nav-mini` trong `.ribbon-right` (ch1 chỉ có next, ch7 chỉ có prev)                                                        | `.nav-mini` trong `.ribbon-right` (ch1 chỉ next, ch5 chỉ prev)                                                                      | `.nav-mini` trong `.ribbon-chnav` (ch1 chỉ next, ch7 chỉ prev)                                                                                                   | `.nav-mini` trong `.ribbon-right` (ch1 chỉ next, ch5 chỉ prev)                                                                                                                                         |
| Mục lục nhanh (TOC)         | `<nav class="toc-bar">` ngoài `<main>` (sticky, `top: var(--ribbon-h)`) > `.toc-inner` > `.toc-pill` + scroll-spy `.active` | `<nav class="toc-bar">` ngoài `<main>` (sticky, `top: 49px`) > `.toc-inner` > `.toc-pill` + scroll-spy `.active`                    | `.ribbon-links` trong `.ribbon-nav` + scroll-spy `.active`                                                                                                       | `.toc-pills` trong `.top-ribbon` + scroll-spy `.active`                                                                                                                                                |
| Checkbox đã đọc             | `.done-toggle#doneToggleLabel` > `input#chapterDoneChk` + `span#chapterDoneText`                                            | `.done-toggle#chapterDoneLabel` > `input#chapterDoneCheck` + `span#chapterDoneText`                                                 | `.done-toggle#chapterDoneLabel` > `input#chapterDoneChk` (span không id)                                                                                         | `.done-toggle#chapterDoneLabel` > `input#chapterDoneChk` + `span#chapterDoneText`                                                                                                                      |
| Class khi đã đọc            | `.checked` (trên `#doneToggleLabel`)                                                                                        | `.is-done` (trên `#chapterDoneLabel`)                                                                                               | `.checked` (trên `#chapterDoneLabel`)                                                                                                                            | `.is-done` (trên `#chapterDoneLabel`)                                                                                                                                                                  |
| Chapter id trong JS         | `<body data-chapter-id="chN">`                                                                                              | `const CHAPTER_ID = "chN"` (body không dataset)                                                                                     | `<body data-chapter-id="chN">`                                                                                                                                   | `<body data-chapter-id="chN">` + `const CHAPTER_ID = "chN"` trong IIFE đầu                                                                                                                             |
| Footer nav (2 card màu)     | `.nav-card` nền `--butter`, viền `#e2cc6f`; `.nav-card.right` nền `--ch-color`                                              | `.nav-card` nền `--ch-tape` (fallback `--butter`); `.nav-card.right` nền `--ch-accent`, chữ `--ch-accent-dark`                      | `.nav-card` nền `--butter`, viền `--butter-border`; `.nav-card.right` nền `--accent-bg`, chữ `--accent-dark`                                                     | `.nav-card` nền `--butter`; `.nav-card.right` nền `--accent-bg`, chữ `--accent`                                                                                                                        |
| Scroll progress             | `.scroll-progress-wrap` > `#scrollProgressBar` (trong `nav.ribbon`)                                                         | `.scroll-track` > `#scrollProgressFill` (trong `header.top-ribbon`)                                                                 | `#progress-wrap` > `#progress-bar` (ngoài ribbon, đầu body)                                                                                                      | `.progress-track` > `#progressFill` (ngoài ribbon, đầu body)                                                                                                                                           |
| Footer credit               | `<footer class="footer-note">` — `MIS3009 — Data Warehousing & Data Mining • Scrapbook Study Guide …`                       | `<footer class="site-footer">` — `Digital Transformation Study Scrapbook (DUE, 2026) • Chapter 0N: … • Self-contained Offline HTML` | `<p class="footer-note">` — `Scrapbook Study Guide • Khóa học Phân tích dữ liệu bằng Python (2026) …`                                                            | `<footer class="page-footer">` — `Sổ tay học tập tương tác • RMD3001 – Phương pháp nghiên cứu khoa học (Faculty of Business Administration, DUE) • …`                                                  |
| CSS chuẩn hóa / marker      | `.nav-mini`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`, `.to-top`, TOC sticky                                      | `.nav-mini`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`                                                                     | block `/* Unified chapter chrome … */` (`.ribbon-home`, `.ribbon-chnav`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`) đặt trước marker `/* Responsive */` | block `/* Unified chapter chrome (nav-mini, done-toggle, footer nav) */` (`.ribbon-right`, `.nav-mini`, `.done-toggle`, `.chapter-footer-nav`, `.nav-card`) đặt trước marker `/* Responsive tweaks */` |

> **Đừng xóa marker** `/* Responsive */` (DA) và `/* Responsive tweaks */` (RM) — script/kiểm tra có thể dựa vào nó.

### IT-PM (bộ thứ 5 — 9 chương)

IT-PM dùng **cùng pattern với DW-DM** (đã đồng nhất chrome vào cuối mỗi file):

- Ribbon: `<nav class="ribbon">` > `.ribbon-inner` > `.ribbon-left` (`.back-home` + `.ribbon-brand` có `.dot-badge`) / `.ribbon-right` (`.nav-mini` + `.done-toggle#doneToggleLabel` > `input#chapterDoneChk` + `span#chapterDoneText`), thanh scroll progress `.scroll-progress-wrap` > `#scrollProgressBar`.
- Class khi đã đọc: `.checked`. Body: `<body data-chapter-id="chN">`.
- TOC: `<nav class="toc-bar">` ngoài `<main>`, `.toc-inner` > `.toc-pill` + scroll-spy `.active`. Ch3 & ch4 có thêm nút `.btn-print` ("In / Lưu PDF") ở cuối `.toc-inner`.
- Footer nav: `.nav-card` nền `var(--butter, #fff3b0)`; `.nav-card.right` nền `var(--ch-color)`, chữ `var(--ch-color-dark)`. Credit: `<footer class="footer-note">` ngoài `<main>` (sau nút `.to-top#toTopBtn`).
- CSS chrome là block `/* ===== Unified chapter chrome (IT-PM) ===== */` ở cuối `<style>`, kết thúc bằng block `:root` override: `--ch-color`, `--ch-color-dark`, `--ch-tape`, `--accent-dot`. CSS cũ (`.toc-ribbon`, `.toc-inner` cũ, `.progress-track`…) còn sót lại nhưng **không còn element nào dùng** — có thể dọn khi sửa file.
- JS chrome là IIFE `initItpmChrome()` thêm cuối `<script>`: done toggle + scroll progress + `.to-top` + `--ribbon-h` + scroll-spy `.toc-pill`.
- Section id giữ theo từng file: ch1 `#big-picture, #fundamentals, #framework, #pm-role, #lifecycle, #certs, #summary`; ch2 `#big-picture, #structured, #rad, #agile, #selector`; ch3/ch4 `#overview, #sec-1…, #sec-labs, #sec-quiz`; ch5 `#overview, #big-picture, #fundamentals, #processes, #cpm, #control, #agile`; ch6 `#overview, #bigpicture, #fundamentals, #processes, #cocomo, #evm, #modern, #sources`; ch7 `#overview, #big-picture, #fundamentals, #gurus, #processes, #agile`; ch8 `#overview, #bigpicture, #fundamentals, #plan, #qual, #quant, #responses, #agile, #sources`; ch9 `#overview, #big-picture, #concepts, #process, #practices, #auditing`. **Giữ nguyên id khi sửa.**
- Ch3 & ch4 giữ khối "Sources and Scope" trong `<div class="sources-box">` (trước đây là `<footer class="sources-box">`) đặt trong `<main>` ngay trước `.chapter-footer-nav`.

### Statistic (bộ thứ 6 — 8 chương)

Statistic dùng **cùng pattern với IT-PM/DW-DM** (đã đồng nhất chrome ở cuối mỗi file):

- Tên file: ch1, ch2, ch5 giữ kiểu cũ (`ChapterN-...html`), ch3, ch4, ch6, ch7, ch8 dùng kiểu mới (`chapter-N-...-scrapbook.html`) — không đổi tên để tránh hỏng link.
- Ribbon: `<nav class="ribbon">` > `.ribbon-inner` > `.ribbon-left` (`.back-home` + `.ribbon-brand` có `.dot-badge`) / `.ribbon-right` (`.nav-mini` + `.done-toggle#doneToggleLabel` > `input#chapterDoneChk` + `span#chapterDoneText`), thanh scroll progress `.scroll-progress-wrap` > `#scrollProgressBar`.
- Class khi đã đọc: `.checked`. Body: `<body data-chapter-id="chN">`.
- TOC: `<nav class="toc-bar">` ngoài `<main>`, `.toc-inner` > `.toc-pill` + scroll-spy `.active`. Section id `#sec1`… giữ theo từng file: ch1 `sec1`–`sec7`, ch2 `sec1`–`sec7`, ch3 `sec1`–`sec7`, ch4 `sec1`–`sec7`, ch5 `sec1`–`sec8`, ch6 `sec1`–`sec6`, ch7 `sec1`–`sec8`, ch8 `sec1`–`sec6` (ch3, ch4, ch6, ch7, ch8 còn có pill `#overview` trỏ tới hero).
- Footer nav: `.nav-card` nền `var(--butter, #fff3b0)`; `.nav-card.right` nền `var(--ch-color)`, chữ `var(--ch-color-dark)`. Credit: `<footer class="footer-note">` ngoài `<main>` (sau nút `.to-top#toTopBtn`).
- CSS chrome là block `/* ===== Unified chapter chrome (Statistics) ===== */` ở cuối `<style>`, kết thúc bằng block `:root` override: `--ch-color`, `--ch-color-dark`, `--ch-tape`, `--accent-dot`. CSS cũ (`.toc-ribbon`, `.toc-chip`, `.toc-inner` cũ…) còn sót lại nhưng **không còn element nào dùng** — vô hại.
- JS chrome là IIFE `initStatChrome()` thêm cuối `<script>`: done toggle + scroll progress + `.to-top` + `--ribbon-h` + scroll-spy `.toc-pill`.
- Storage key: `scrapbook_statistics_8ch_progress_v1` (index: `STORAGE_KEYS.stat`).

### localStorage — 6 key tiến độ riêng

| Môn                    | `STORAGE_KEY` (trong chapter)                      | Key trong `index.html` |
| ---------------------- | -------------------------------------------------- | ---------------------- |
| DW-DM                  | `scrapbook_dwdm_7chapters_progress_v1`             | `STORAGE_KEYS.dwdm`    |
| Digital-Transformation | `scrapbook_digital_transformation_5ch_progress_v1` | `STORAGE_KEYS.dt`      |
| DA-with-Python         | `scrapbook_da_python_7ch_progress_v1`              | `STORAGE_KEYS.da`      |
| Research-method        | `scrapbook_research_method_5ch_progress_v1`        | `STORAGE_KEYS.rm`      |
| IT-PM                  | `scrapbook_itpm_9ch_progress_v1`                   | `STORAGE_KEYS.itpm`    |
| Statistic              | `scrapbook_statistics_8ch_progress_v1`             | `STORAGE_KEYS.stat`    |

- Dữ liệu lưu: object JSON dạng `{ "ch1": true, "ch2": false, ... }` (id nội bộ `ch1`…`chN`, **không** prefix theo môn).
- Chapter đọc/ghi key của môn mình; index đọc/ghi cả 6 key, mỗi môn 1 object riêng trong biến `progress = { dwdm, dt, da, rm, itpm, stat }`.
- **Không đổi tên 6 key này** và không đổi id `chN` của chương đang có, nếu không người dùng sẽ mất tiến độ đã tick.
- **DT** còn dùng key phụ cho checkbox mục tiêu trong hero: `STORAGE_KEY + "_goals_" + CHAPTER_ID + "_" + cb.dataset.goal` (value `"1"`).
- **Research-method** dùng key phụ cho checklist trong lab: `rmd3001_chk_<data-store-key>` (value JSON object theo id checkbox) — không phải key tiến độ chương.

---

## 3. `index.html` — hub duy nhất

Cấu trúc code trong `<script>` cuối file:

1. `STORAGE_KEYS` — map 6 môn → 6 key localStorage.
2. `SUBJECTS` — `{ dwdm: { label: "MIS3009 • DW & DM", total: 7 }, dt: { label: "Chuyển đổi số", total: 5 }, da: { label: "Python for Data Analysis", total: 7 }, rm: { label: "RMD3001 • Research Method", total: 5 }, itpm: { label: "IT-PM • Project Management", total: 9 }, stat: { label: "Thống kê • Statistics", total: 8 } }`.
3. `chapters` — mảng **41 object**, mỗi object có các trường:

   ```js
   {
     id: "ch1",                 // trùng data-chapter-id / CHAPTER_ID của chapter (ch1…chN)
     subject: "dwdm" | "dt" | "da" | "rm" | "itpm" | "stat",
     number: "Chapter 01",      // hiển thị trên pill
     partLabel: "DW • Ch 1",    // badge nhỏ: DW • , DM • , DT • , DA • , RM • , IT-PM • , STAT •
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

   Thứ tự mảng: **7 DW-DM → 5 DT → 7 DA → 5 RM → 9 IT-PM → 8 Statistic** (tổng 41).

4. Hàm/logic:
   - `loadProgress(subject)` / `saveProgress(subject)` — đọc/ghi `localStorage`.
   - `isDone(ch)` — `progress[ch.subject][ch.id]`.
   - `updateProgressUI()` — cập nhật `#progressText`, `#progressFill`, `#progressBar`, `#spCount-<subject>`, `#spFill-<subject>` (6 thanh tiến độ môn).
   - `render()` — lọc theo `currentFilter` (`all | dwdm | dt | da | rm | itpm | stat | todo | done`) + keyword search (number, title, description, lab, href, subject label); dựng card `.polaroid` bằng `innerHTML`, gắn listener cho checkbox (`data-subject`, `data-id`).
   - `filterButtons` — nút `.filter-btn[data-filter]` trong hero; `searchInput` là `#searchInput`; grid là `#chapterGrid`; empty state là `#emptyState`.
5. HTML chính:
   - `nav.ribbon`: `.ribbon-brand` "Study Scrapbook • 6 Môn", tổng tiến độ `#progressText` "Đã xem 0 / 41 chapters", `#progressBar` (`aria-valuemax="41"`), `#progressFill`.
   - `header.hero`: tag, `h1`, mô tả, `.subject-progress` (6 ô `.sp-item[data-subject="dwdm"|"dt"|"da"|"rm"|"itpm"|"stat"]`), `.controls` (search + filter buttons: Tất cả 41, DW & DM 7, Chuyển đổi số 5, Python DA 7, Research Method 5, IT-PM 9, Thống kê 8, Chưa đọc, Đã đọc).
   - `.divider` ("Danh sách 41 chương học"), `#chapterGrid.grid`, `#emptyState`, `aside.sticky-note` (đoạn khích lệ ngắn bằng tiếng Anh, không chứa số liệu).
   - `footer`.

- `index.html` dùng `<!DOCTYPE html>` viết hoa; `<head>` lồng thụt lề theo cấu trúc `html > head` của riêng hub (2 space/level), các thẻ meta/link vẫn self-closing `/>`.

### Khi thêm/xóa/sửa chương phải cập nhật đồng bộ

- Mảng `chapters` trong `index.html`.
- Số đếm trong nhãn filter buttons + text "Danh sách N chương học" + `aria-valuemax` của `#progressBar` + text mặc định "Đã xem 0 / N chapters" + `aria-label` của grid.
- `SUBJECTS[subject].total` và `spCount-*` mặc định (hiện 7 DW-DM, 5 DT, 7 DA, 5 RM, 9 IT-PM, 8 Statistic).
- Sticky-note khích lệ (không chứa số liệu cần đồng bộ).
- Nếu thêm bộ môn mới: thêm entry `STORAGE_KEYS` + `SUBJECTS`, CSS `.sp-item[data-subject="…"] .sp-fill`, `.part-badge` (dùng chung) / màu pill, filter button `data-filter`, nhánh lọc trong `render()`, 1 ô `.sp-item` trong hero, và cập nhật `progress` khởi tạo + grid `.subject-progress`.

---

## 4. Cấu trúc 1 file chapter (mẫu chung)

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chapter 0N: … — … Scrapbook</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?…" rel="stylesheet" />
  <style>
  :root { … palette + font vars của bộ … }
  …
  :root { --ch-color / --accent … block override màu chương, cột 0, props 2 space … }
  </style>
</head>
<body [data-chapter-id="chN"]>
  <!-- ribbon/top nav: home link, brand+chapter title, nav-mini prev/next, checkbox đã đọc, scroll progress -->
  <!-- DW-DM, DT, IT-PM & Statistic: <nav class="toc-bar"> sticky pill bar (toc-inner > toc-pill) đặt NGOÀI <main>, ngay sau ribbon -->
  <main … id="top">
    <header/hero> Chapter badge, h1, subtitle
    <div class="note-box note-abstract"> (DW-DM) / <div class="sticky abstract"> (RM/DA) / <div class="note abstract"> (IT-PM ch6/8) / <section class="hero-card"> (DT) — tổng quan chương
    <section class="section-card" id="…"> nhiều section bài học + SVG diagram-polaroid + lab cards + quiz
    <nav class="chapter-footer-nav"> 2 nav-card có màu: .nav-card (prev) / .nav-card.right (next)
    <p class="footer-note"> credit (hoặc footer class riêng của bộ: DW-DM, IT-PM & Statistic `footer.footer-note`, DT `footer.site-footer`, RM `footer.page-footer`)
  </main>
  <!-- (DW-DM, IT-PM & Statistic có nút .to-top) -->
  <!-- (DT/RM: footer nằm ngoài hoặc trong main tùy bộ — xem file thực tế; DA: p.footer-note trong main) -->
  <script> … JS: done toggle + scroll progress (+ TOC scroll-spy ở DW-DM/DT) + lab logic … </script>
</body>
</html>
```

Vị trí TOC chính xác hiện tại:

- **DW-DM, DT, IT-PM, Statistic:** `<nav class="toc-bar">` nằm giữa ribbon/header và `<main>` (sticky dưới ribbon); `aria-label="Mục lục nhanh chương"`; mỗi link là `.toc-pill` với `href="#sec…"` của bộ.
- **DA:** TOC là `.ribbon-links` nằm trong `.ribbon-inner` (ẩn trên mobile cùng `.ch-switcher`).
- **RM:** TOC là `.toc-pills` nằm giữa `.ribbon-left` và `.ribbon-right` (ẩn ở `max-width: 720px`).

### JS mẫu cho checkbox đã đọc

```js
// DA-with-Python — pattern chuẩn
const STORAGE_KEY = "scrapbook_da_python_7ch_progress_v1";
function loadChapterProgress() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
  } catch {
    return {};
  }
}
function saveChapterProgress(obj) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(obj));
  } catch {}
}
// đọc document.body.dataset.chapterId, set checkbox #chapterDoneChk,
// toggle class .checked trên #chapterDoneLabel, đổi text span thành "Đã đọc xong" / "Đánh dấu đã đọc"
```

Các bộ khác:

- **DW-DM:** body `data-chapter-id`; `#doneToggleLabel` / `#chapterDoneChk` / `#chapterDoneText`; class `.checked`; JS chạy trong `DOMContentLoaded`; scroll progress `#scrollProgressBar` + nút `.to-top#toTopBtn`; ngoài ra JS đặt `--ribbon-h` theo chiều cao `.ribbon` và scroll-spy `.toc-pill`.
- **DT:** `const CHAPTER_ID = "chN"`; `#chapterDoneLabel` / `#chapterDoneCheck` / `#chapterDoneText`; class `.is-done`; scroll progress `#scrollProgressFill`; scroll-spy `.toc-pill` với `IntersectionObserver`.
- **DA:** body `data-chapter-id`; `#chapterDoneLabel` / `#chapterDoneChk`; class `.checked`; span đầu tiên trong label đổi text; scroll progress `#progress-bar` + scroll-spy `.ribbon-links a`.
- **Research-method:** body `data-chapter-id="chN"` + `const CHAPTER_ID = "chN"` trong IIFE đầu; `STORAGE_KEY = "scrapbook_research_method_5ch_progress_v1"`; `#chapterDoneLabel` / `#chapterDoneChk` / `#chapterDoneText`; class `.is-done`; text `"Đã đọc xong"` / `"Đánh dấu đã đọc"`; scroll progress `#progressFill`; scroll-spy `.toc-pills a[href^="#"]`.
- **IT-PM:** body `data-chapter-id="chN"`; `STORAGE_KEY = "scrapbook_itpm_9ch_progress_v1"`; `#doneToggleLabel` / `#chapterDoneChk` / `#chapterDoneText`; class `.checked`; text `"Đã đọc xong"` / `"Đánh dấu đã đọc"`; scroll progress `#scrollProgressBar` + nút `.to-top#toTopBtn`; IIFE `initItpmChrome()` đặt `--ribbon-h` theo chiều cao `.ribbon` và scroll-spy `.toc-pill` (giống DW-DM).
- **Statistic:** body `data-chapter-id="chN"`; `STORAGE_KEY = "scrapbook_statistics_8ch_progress_v1"`; `#doneToggleLabel` / `#chapterDoneChk` / `#chapterDoneText`; class `.checked`; text `"Đã đọc xong"` / `"Đánh dấu đã đọc"`; scroll progress `#scrollProgressBar` + nút `.to-top#toTopBtn`; IIFE `initStatChrome()` đặt `--ribbon-h` theo chiều cao `.ribbon` và scroll-spy `.toc-pill` (giống IT-PM).

---

## 5. Checklist khi sửa dự án

- **Sửa link:** chapter cùng thư mục dùng tên file trực tiếp (không `./`); về hub luôn `../index.html`; từ index dùng `./TÊN_THƯ_MỤC/tên-file.html`.
- **Không đổi** 6 `STORAGE_KEY` và id `chN` của chương đang có.
- **Không sửa nội dung bài học/SVG/lab** khi đang làm task về format/link/UI chrome.
- **CSS:** chỉ thêm block/class mới hoặc sửa đúng selector cần thiết, không phá class cũ; giữ marker `/* Responsive */` ở DA và `/* Responsive tweaks */` ở RM.
- **Title** phải theo đúng pattern mục 2 (số 2 chữ số `0N`) với đúng hậu tố môn.
- **Head** giữ đúng format chuẩn mục 2 (DOCTYPE hoa, meta/link 2 space + `/>`, `<style>` dòng 10, dòng 11 trống, `:root` cuối cột 0, blank line trước `  </style>`).
- **Footer nav** giữ đúng 2 card có màu (không thêm lại card "Mục lục / Trang chủ" ở giữa).
- **Đồng bộ index ↔ chapter:** link, số chương, mô tả, lab tag, màu không bắt buộc khớp CSS chapter.
- **Kiểm tra sau khi sửa:**
  1. Mọi `href` nội bộ (trừ `#…`, `http…`, `mailto:`, placeholder `${…}`) phải trỏ tới file tồn tại (tính theo thư mục chứa file).
  2. Không còn `href="./index.html"` hoặc `href="index.html"` thiếu `../` trong **6 thư mục con**.
  3. Không còn link chapter cùng thư mục dạng `href="./chapter-*.html"` hoặc `href="./Chapter*.html"` trong **6 thư mục con** (chỉ dùng tên file trực tiếp).
  4. Mọi chapter có `<main ... id="top">`; 42 file dùng `<!DOCTYPE html>` viết hoa; 41 chapter có `<head>` chuẩn (meta/link thụt 2 space, `/>`, không dòng thừa sau `<style>`, block `:root` cuối đồng nhất).
  5. Không còn `.nav-card.center`; mỗi chapter có đúng 2 `nav-card` trong `<nav class="chapter-footer-nav">`.
  6. Tất cả `<script>` parse được bằng `new vm.Script(...)` (Node).
  7. `index.html`: `chapters.length === 41`, đúng **7/5/7/5/9/8** theo subject (`dwdm`/`dt`/`da`/`rm`/`itpm`/`stat`), `href` không trùng, `id` không trùng trong cùng subject.
- Có thể tạo script Node tạm (ngoài repo, ví dụ trong `%TEMP%`) để kiểm tra các mục trên.

## 6. Ghi chú nhỏ đã biết

- `DA-with-Python`: 2 tiêu đề chứa dấu em dash trong tên chương nên `<title>` có 2 dấu `—` là **Chapter 02** (`Chapter 02: NumPy — Numerical Python — Python for Data Analysis Scrapbook`) và **Chapter 03** (`Chapter 03: Pandas — Tabular Data Analysis — Python for Data Analysis Scrapbook`) — bình thường.
- `DA-with-Python` chapter 6 dùng `&amp;` trong `<title>` (`Data Mining &amp; Regression`); `Digital-Transformation` chapter 5 dùng `&` thô trong `<title>` (`Digitization & Internal Process Digitalization`) — pre-existing, trình duyệt chấp nhận.
- `DA-with-Python` có `.ch-switcher` (pill 7 chương trong ribbon) nhưng ẩn trên mobile cùng `.ribbon-links` ở `max-width: 720px`.
- `Research-method` giữ `<h1>` dạng "Chương N: …" (tiếng Việt) trong khi `<title>` dùng "Chapter 0N: … — Research Method Scrapbook". Section id là id mô tả: ch1 `#big-picture, #foundations, #types, #process, #quality, #synthesis`; ch2 `#big-picture, #urgency, #topic, #variables, #proposal, #synthesis`; ch3 `#big-picture, #intext, #reflist, #apa, #synthesis`; ch4 `#big-picture, #types, #workflow, #writing, #synthesis`; ch5 `#big-picture, #scale-dev, #scale-types, #questionnaire, #synthesis`. **Giữ nguyên id khi sửa.**
- `Research-method` dùng `.lab-card` / `.lab-badge` / `.lab-title` cho lab & checklist (một số checklist lưu tiến độ riêng bằng `rmd3001_chk_<data-store-key>`, không liên quan key tiến độ chương).
- `DW-DM` có thêm nút nổi `.to-top#toTopBtn` (hiện khi cuộn > 360px) và ribbon brand có `.dot-badge` màu chương.
- `index.html` có CSS `.sp-item[data-subject="rm"] .sp-fill { background: #b07cc6; }`, `.sp-item[data-subject="itpm"] .sp-fill { background: #d9825c; }`, `.sp-item[data-subject="stat"] .sp-fill { background: #8a6fd0; }` và `.subject-progress` dùng 6 cột.
- `IT-PM`: 9 file giữ tên gốc (không đổi tên để tránh hỏng link); đã đồng nhất chrome (ribbon + toc-bar + done toggle + scroll progress + `.to-top` + footer 2 card + `footer.footer-note`); Tiêu đề chương 1–2 vẫn tiếng Việt trong `<title>` (`Chapter 01: Tổng quan về Quản trị dự án — IT-PM Study Scrapbook`). Ch3/4 có `.sources-box` là `<div>` trong `<main>` (không phải `<footer>`). CSS cũ không dùng (`.toc-ribbon`, `.progress-track`, `#progress-bar-wrap`) vẫn còn — vô hại.
- `Statistic`: 8 file (tên gốc giữ nguyên, gồm 5 file kiểu mới `chapter-N-...-scrapbook.html`); đã đồng nhất chrome (ribbon + toc-bar + done toggle + scroll progress + `.to-top` + footer 2 card + `footer.footer-note`), `<title>` dạng `Chapter 0N: … — Statistics Study Scrapbook`, section id `#sec1`…, storage key `scrapbook_statistics_8ch_progress_v1`. Ch1, ch2, ch5 có lab-card; ch3, ch4, ch6 không có lab; ch7, ch8 có bảng lọc nhanh (`#methodTable`, `#libTable`). CSS cũ không dùng (`.toc-ribbon`, `.toc-chip`, `.toc-inner` cũ, `.footer-note` div) vẫn còn — vô hại.
- Mỗi chapter là file tự chứa hoàn chỉnh (~1.240–1.670 dòng; DA ch7 ~2.780 dòng; IT-PM các chương ~560–2.800 dòng; Statistic ~1.100–1.460 dòng); khi sửa nên dùng tìm chuỗi chính xác (edit theo pattern) thay vì viết lại toàn file.
- Các thay đổi đã hoàn tất gần đây (đừng làm ngược lại): bỏ `./` ở link chapter nội bộ; thêm `id="top"` cho `<main>` mọi chapter; chuẩn hóa `<head>` cả 41 chapter + doctype hoa; đồng bộ footer 6 bộ thành 2 card màu (bỏ card giữa); DW-DM chuyển TOC sang sticky pill bar `.toc-pill` giống DT kèm scroll-spy; DW-DM thêm `#chapterDoneText` và `footer.footer-note`; thêm bộ IT-PM (9 chương) vào hub, index và chuẩn hóa chrome đồng nhất; IT-PM dùng `scrapbook_itpm_9ch_progress_v1`; thêm bộ Statistic (8 chương) vào hub, index, chuẩn hóa chrome đồng nhất, dùng `scrapbook_statistics_8ch_progress_v1`.
