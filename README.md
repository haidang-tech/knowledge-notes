# 📚 Study Scrapbook — 6 Môn học · 41 Chapters

Sổ tay học tập dạng **scrapbook** cho **sáu môn học**, được viết hoàn toàn bằng **HTML/CSS/JavaScript thuần**. Mỗi chương là một trang HTML tự chứa, trình bày bài giảng tiếng Việt, sơ đồ SVG nội tuyến, ví dụ code (Python cho môn DA), quiz tự chấm và các **Interactive Lab** chạy ngay trên trình duyệt — không cần build, không cần cài đặt, không phụ thuộc framework.

> Mở `index.html` là bắt đầu học. Tiến độ được lưu tự động trong `localStorage` của trình duyệt.

---

## ✨ Tính năng

- **Hub 41 chương / 6 môn** với thẻ polaroid, washi tape và hiệu ứng nghiêng giấy thủ công.
- **Tìm kiếm tức thời** theo tên chương, mô tả, lab hoặc tên file.
- **9 bộ lọc**: Tất cả, DW & DM, Chuyển đổi số, Python DA, Research Method, IT-PM, Thống kê, Chưa đọc, Đã đọc.
- **Theo dõi tiến độ** theo từng môn (6 thanh riêng) và tổng tiến độ 41 chương.
- **Nội dung phong phú**: lý thuyết có cấu trúc, bảng so sánh, sơ đồ SVG, code Python / ví dụ thực tế, mẹo ghi nhớ.
- **60+ Interactive Lab / checklist tương tác** và các quiz tự chấm giúp kiểm tra hiểu bài ngay tại chỗ.
- **Responsive** cho desktop, tablet và mobile; có thanh tiến độ cuộn trang, điều hướng chương trước/sau.
- **Chạy offline** (chỉ font Google cần mạng; nếu offline, trình duyệt tự dùng font dự phòng).

---

## 🚀 Chạy dự án

### Cách 1 — Mở trực tiếp

Kéo thả hoặc nhấp đúp vào `index.html`. Toàn bộ website hoạt động mà không cần server.

### Cách 2 — Chạy local server (khuyến nghị khi kiểm tra link)

```bash
# Python 3
python -m http.server 8000

# hoặc Node.js
npx serve .
```

Sau đó mở `http://localhost:8000`.

### Triển khai

Đây là site tĩnh 100%, có thể đẩy thẳng lên **GitHub Pages**, **Netlify**, **Vercel** hoặc bất kỳ hosting tĩnh nào — không cần bước build.

---

## 🗂️ Cấu trúc thư mục

```text
knowledge-notes/
├── index.html                 # Hub duy nhất: 41 chương, tìm kiếm, lọc, tiến độ
├── README.md                  # File này
├── AGENTS.md                  # Quy ước chi tiết cho người/agent chỉnh sửa dự án
├── DW-DM/                     # MIS3009 — Kho & Khai phá dữ liệu (7 chương)
│   ├── chapter-1-data-warehouse-overview.html
│   ├── chapter-2-data-warehouse-schemas.html
│   ├── chapter-3-olap.html
│   ├── chapter-4-overview-of-data-mining.html
│   ├── chapter-5-data-classification.html
│   ├── chapter-6-data-clustering.html
│   └── chapter-7-association-rules.html
├── Digital-Transformation/    # Chuyển đổi số (5 chương)
│   ├── chapter-1-overview-of-digital-transformation.html
│   ├── chapter-2-digital-transformation-strategy.html
│   ├── chapter-3-digital-transformation-roadmap.html
│   ├── chapter-4-digital-maturity-assessment.html
│   └── chapter-5-digitization-and-internal-process-digitalization.html
├── DA-with-Python/            # Phân tích dữ liệu bằng Python (7 chương)
│   ├── chapter-1-business-analytics.html
│   ├── chapter-2-numpy.html
│   ├── chapter-3-pandas.html
│   ├── chapter-4-data-preprocessing.html
│   ├── chapter-5-tests-of-hypothesis.html
│   ├── chapter-6-data-mining-regression.html
│   └── chapter-7-time-series-forecasting.html
├── Research-method/           # RMD3001 — Phương pháp nghiên cứu khoa học (5 chương)
│   ├── chapter-1-overview-of-scientific-research.html
│   ├── chapter-2-identifying-research-urgency-and-the-research-problem.html
│   ├── chapter-3-citation-methods.html
│   ├── chapter-4-literature-review.html
│   └── chapter-5-scale-development-and-questionnaire-design.html
├── IT-PM/                     # IT-PM — Project Management for IT (9 chương)
│   ├── chapter_1_overview_of_project_management_scrapbook.html
│   ├── chapter_2_software_development_methodologies_scrapbook.html
│   ├── chapter_3-scrum-framework-2017-scrapbook.html
│   ├── chapter_4-project-scope-management-scrapbook.html
│   ├── chapter_5_project_time_management.html
│   ├── chapter_6_project_cost_management.html
│   ├── chapter_7_project_quality_management.html
│   ├── chapter_8_project_risk_management.html
│   └── chapter_9_project_configuration_management_scrapbook.html
└── Statistic/                 # Thống kê — Statistics (8 chương)
    ├── Chapter1-kienthucnentang.html
    ├── Chapter2-Thongkemota.html
    ├── chapter-3-probability-distributions-scrapbook.html
    ├── chapter-4-inferential-statistics-scrapbook.html
    ├── Chapter5-cacphepkiemdinh.html
    ├── chapter-6-correlation-and-regression-scrapbook.html
    ├── chapter-7-advanced-statistics-scrapbook.html
    └── chapter-8-practical-tools-and-libraries-da-python-scrapbook.html
```

Không có `index.html` riêng trong từng thư mục môn: mọi nút "Trang chủ" đều quay về `../index.html`.

---

## 📖 Danh sách chương

### MIS3009 — Kho & Khai phá dữ liệu (DW & DM)

| # | Chương | Nội dung chính | Lab |
|---|---|---|---|
| 01 | [Data Warehouse Overview](DW-DM/chapter-1-data-warehouse-overview.html) | OLTP → ODS (Class I/II/III), ETL & SSIS, 4 đặc trưng của Inmon, kiến trúc 3 tầng, Data Mart | ODS & Data Mart Selector, OmniShop Tracer |
| 02 | [Data Warehouse Schemas](DW-DM/chapter-2-data-warehouse-schemas.html) | Dimensions, Hierarchies, Measures, Fact Table, Star / Snowflake / Galaxy Schema | Additivity Checker, Star vs Snowflake Estimator |
| 03 | [Online Analytical Processing (OLAP)](DW-DM/chapter-3-olap.html) | OLAP vs OLTP, Data Cube, ROLAP/MOLAP/HOLAP, Roll-up / Drill-down / Slice / Dice / Pivot, MDX | Mini Cube Playground, Sparsity Calc |
| 04 | [Overview of Data Mining](DW-DM/chapter-4-overview-of-data-mining.html) | Predictive vs Descriptive, CRISP-DM, chất lượng dữ liệu, tiền xử lý | Binning, IQR Outlier, Min-Max & Z-Score |
| 05 | [Data Classification](DW-DM/chapter-5-data-classification.html) | Decision Tree ID3, Entropy / Information Gain, Confusion Matrix, ROC-AUC, Random Forest, KNN, Naïve Bayes | ID3 Entropy, Confusion Matrix Fβ, KNN, Bayes |
| 06 | [Data Clustering](DW-DM/chapter-6-data-clustering.html) | Khoảng cách Euclidean/Manhattan/Cosine, K-Means, Elbow, Silhouette, Hierarchical & Dendrogram | Distance Calc, Dendrogram Cut, K-Means Simulator |
| 07 | [Association Rules](DW-DM/chapter-7-association-rules.html) | Itemset, Support / Confidence / Lift, Downward Closure, Apriori, mlxtend | Live Apriori Rule Miner |

### Chuyển đổi số (Digital Transformation)

| # | Chương | Nội dung chính | Lab |
|---|---|---|---|
| 01 | [Overview of Digital Transformation](Digital-Transformation/chapter-1-overview-of-digital-transformation.html) | Digitization / Digitalization / Digital Transformation, 4 trụ cột, Industry 4.0, 7 yếu tố thúc đẩy, 8 rào cản | 4 Pillars Simulator, Barrier Audit, Order Tracer |
| 02 | [Digital Transformation Strategy](Digital-Transformation/chapter-2-digital-transformation-strategy.html) | Trường phái chiến lược, mục tiêu SMART, ROI 6 tiêu chí, văn hóa đổi mới | Strategy Coherence, ROI Prioritizer, Culture Readiness |
| 03 | [The Digital Transformation Roadmap](Digital-Transformation/chapter-3-digital-transformation-roadmap.html) | Lộ trình Rogers (2023): hiện trạng → ưu tiên → giải pháp → thí điểm → mở rộng | Vision Map, P/O Statement Builder, 4-Gate Validation |
| 04 | [Digital Maturity Assessment](Digital-Transformation/chapter-4-digital-maturity-assessment.html) | DMM, MAX DMM, DBI Việt Nam, khung năng lực DTC, tự đánh giá | DBI Calculator & Radar, MAX DMM Ladder, VRIO |
| 05 | [Digitization & Internal Process Digitalization](Digital-Transformation/chapter-5-digitization-and-internal-process-digitalization.html) | Tín hiệu tương tự → số, tự động hóa back-office, OM 4.0 | ADC Wave Simulator, Binary Text Encoder, Back-Office Mapper |

### Phân tích dữ liệu bằng Python (DA with Python)

| # | Chương | Nội dung chính | Lab |
|---|---|---|---|
| 01 | [Business Analytics](DA-with-Python/chapter-1-business-analytics.html) | BA vs Business Analysis, Descriptive / Predictive / Prescriptive, 4 giai đoạn ra quyết định | FreshMart Forecast Simulator, Make-vs-Buy Break-Even |
| 02 | [NumPy — Numerical Python](DA-with-Python/chapter-2-numpy.html) | ndarray, vectorization, broadcasting, fancy indexing, ufunc, đại số tuyến tính | Broadcasting Checker, Axis Aggregation, Monte Carlo |
| 03 | [Pandas — Tabular Data Analysis](DA-with-Python/chapter-3-pandas.html) | Series / DataFrame, `.loc` vs `.iloc`, groupby / merge / pivot, time series, ABC Analysis | `.loc` vs `.iloc` Explorer, ABC Inventory Classifier |
| 04 | [Data Preprocessing](DA-with-Python/chapter-4-data-preprocessing.html) | Missing values, ngoại lệ IQR / Z-Score, quy tắc 68–95–99.7, chuẩn hóa | IQR Box Plot, Empirical Rule Curve, Normalization |
| 05 | [Tests of Hypothesis](DA-with-Python/chapter-5-tests-of-hypothesis.html) | Z-Test, t-Test, paired test, One-Way ANOVA, Tukey's HSD, p-value | One-Sample Z-Test, Two-Sample Z-Test, One-Way ANOVA |
| 06 | [Data Mining & Regression](DA-with-Python/chapter-6-data-mining-regression.html) | Apriori, K-Means, Decision Trees (ID3/C4.5/CART), OLS, Logistic Regression | Apriori Explorer, K-Means Step-by-Step, Regression & Logistic |
| 07 | [Time-Series Analysis and Forecasting](DA-with-Python/chapter-7-time-series-forecasting.html) | MA / EMA, độ chính xác dự báo, tính dừng, ARIMA / Box-Jenkins, mùa vụ | Forecast Accuracy, Smoothing, Differencing & AR(1), Seasonality |

### RMD3001 — Phương pháp nghiên cứu khoa học (Research Method)

| # | Chương | Nội dung chính | Lab |
|---|---|---|---|
| 01 | [Tổng quan về nghiên cứu khoa học](Research-method/chapter-1-overview-of-scientific-research.html) | Scientific research, phân loại theo object / function / nature, quy trình 8 bước, 9 tiêu chí chất lượng, đạo đức & 4 xu hướng mới | Phân loại đề tài, Self-Audit 9 tiêu chí |
| 02 | [Xác định tính cấp thiết và vấn đề nghiên cứu](Research-method/chapter-2-identifying-research-urgency-and-the-research-problem.html) | Research urgency, đặt tên đề tài tránh 7 lỗi, mục tiêu, 6 loại biến (IV/DV/IVV/MV/CV/CFV), H₀/H₁, research proposal 8 phần | Title Mistake Detector, 6 Variables Mapper, H₀/H₁ Simulator |
| 03 | [Phương pháp trích dẫn](Research-method/chapter-3-citation-methods.html) | In-text citation (parenthetical, narrative, direct quote), Reference List A–Z, cú pháp APA cho sách / bài báo / chương sách / website | In-Text Switcher, APA Citation Builder |
| 04 | [Tổng quan tài liệu nghiên cứu](Research-method/chapter-4-literature-review.html) | Narrative vs. systematic review, quy trình 5 bước, Google Scholar / Elicit, sơ đồ sàng lọc PRISMA, cấu trúc viết 3 phần | PRISMA Funnel, 4W Keyword Builder |
| 05 | [Phát triển thang đo và thiết kế bảng hỏi](Research-method/chapter-5-scale-development-and-questionnaire-design.html) | Quy trình Churchill 8 bước, 4 cấp độ đo (nominal/ordinal/interval/ratio), Likert / Semantic Differential / Stapel, thiết kế bảng hỏi 8 bước, pilot test | Construct Explorer, Scale Sandbox, Double-Barreled Fixer, Pilot Checklist |

### IT-PM — Project Management for IT (Quản trị dự án CNTT)

| # | Chương | Nội dung chính | Lab |
|---|---|---|---|
| 01 | [Tổng quan về Quản trị dự án](IT-PM/chapter_1_overview_of_project_management_scrapbook.html) | Project vs. routine operations, SMART, Triple Constraint, 10 Knowledge Areas, vai trò PM, 5 Process Groups, PMP vs. PSM | Triple Constraint Simulator, Process Group Tabs |
| 02 | [Các phương pháp phát triển phần mềm](IT-PM/chapter_2_software_development_methodologies_scrapbook.html) | Structured Design, RAD, Agile (XP & Scrum), tiêu chí chọn methodology | Methodology Selector |
| 03 | [The Scrum Framework (2017 Guide)](IT-PM/chapter_3-scrum-framework-2017-scrapbook.html) | 3 pillars, 5 values, 3 roles, 5 events, 3 artifacts & DoD, thay đổi 2016 → 2017, CampusCare Sprint | Sprint Time-Box, Team Size & Capacity, Quiz |
| 04 | [Project Scope Management](IT-PM/chapter_4-project-scope-management-scrapbook.html) | Scope fundamentals, 6 quy trình PMBOK, Agile scope, công cụ & case LMS | Scope & Cost Labs, Quiz |
| 05 | [Project Time Management](IT-PM/chapter_5_project_time_management.html) | 7 quy trình tiến độ, Gantt, CPM, Crashing, Critical Chain, Agile/Kanban | PERT, EVM, Scrum, Kanban |
| 06 | [Project Cost Management](IT-PM/chapter_6_project_cost_management.html) | Khái niệm tài chính, 4 quy trình chi phí, COCOMO, EVM, Agile/FinOps | NPV, PERT, COCOMO, EVM, Agile |
| 07 | [Project Quality Management](IT-PM/chapter_7_project_quality_management.html) | ISO 25010, Quality Gurus, PDCA, 3 quy trình chất lượng, CoQ, 7 tools, Agile/DevOps & AI | CoQ Breakdown, Sample Size, DPMO/Sigma |
| 08 | [Project Risk Management](IT-PM/chapter_8_project_risk_management.html) | Risk fundamentals, 7 quy trình quản lý rủi ro, Agile & công cụ | Probability-Impact Matrix, EMV, Reserve, Monte Carlo |
| 09 | [Project Configuration Management](IT-PM/chapter_9_project_configuration_management_scrapbook.html) | Khái niệm cấu hình & baselines, SCM process & CMP, 5 thực hành SCM, auditing, GitOps, DORA & AI | SemVer & Conventional Commit Builder |

### Thống kê — Statistics

| # | Chương | Nội dung chính | Lab |
|---|---|---|---|
| 01 | [Kiến Thức Nền Tảng Về Thống Kê](Statistic/Chapter1-kienthucnentang.html) | Population vs. Sample, Parameter vs. Statistic, sampling methods, bias & error, variable types, 4 thang đo Stevens, research designs | Systematic Sampling, Standard Error, 2×2 Design Explorer |
| 02 | [Thống Kê Mô Tả](Statistic/Chapter2-Thongkemota.html) | Central tendency, dispersion, position, distribution shape, outliers, cross-tabulation, visualization | Descriptive Stats & Outlier Calculator (1.5 × IQR) |
| 03 | [Xác Suất & Phân Phối Xác Suất](Statistic/chapter-3-probability-distributions-scrapbook.html) | Probability basics, conditional probability & Bayes, random variables, PMF/PDF/CDF/PPF, expectation/variance/covariance, discrete & continuous distributions, LLN, CLT | — |
| 04 | [Thống Kê Suy Diễn](Statistic/chapter-4-inferential-statistics-scrapbook.html) | Point & interval estimation, confidence level & margin of error, sample size, hypothesis testing framework, Type I/II errors & power, effect size, one/two-tailed tests, assumptions | — |
| 05 | [Hệ Thống Các Phép Kiểm Định Giả Thuyết](Statistic/Chapter5-cacphepkiemdinh.html) | One-sample tests, independent & paired groups, ANOVA & non-parametric, categorical tests, proportions, A/B testing, cheat sheet | A/B Testing Sample Size (MDE) |
| 06 | [Phân Tích Tương Quan & Hồi Quy](Statistic/chapter-6-correlation-and-regression-scrapbook.html) | Covariance, correlation coefficients, partial correlation, correlation vs. causation, linear regression, OLS & assumptions, logistic regression, confusion matrix | — |
| 07 | [Thống Kê Nâng Cao Cho NCKH & Phân Tích Chuyên Sâu](Statistic/chapter-7-advanced-statistics-scrapbook.html) | Cronbach's Alpha, EFA & CFA, PCA, time series, resampling, Bayesian statistics, causal inference (DiD) | Bộ lọc nhanh phương pháp |
| 08 | [Công Cụ & Thư Viện Thực Hành Phân Tích Dữ Liệu với Python](Statistic/chapter-8-practical-tools-and-libraries-da-python-scrapbook.html) | NumPy & Pandas, Matplotlib & Seaborn, SciPy & Pingouin, Statsmodels vs. Scikit-learn, bảng chọn nhanh thư viện | Bộ lọc & tìm kiếm thư viện |

---

## 🧪 Interactive Lab hoạt động thế nào?

Mỗi lab là một khối HTML + CSS + JavaScript thuần, không gọi API, không cần backend:

| Bộ môn | Class khối lab | Nhãn | Ví dụ |
|---|---|---|---|
| DW-DM | `.lab-card` + `.lab-badge` | `Interactive Lab N` | Bộ gợi ý kiến trúc ODS Latency & Data Mart |
| Digital-Transformation | `.lab-box` + `.lab-ribbon` | `🧪 Interactive Lab N.x` | 4 Pillars Simulator, DBI Calculator |
| DA-with-Python | `.lab-card` + `.lab-title` | `🧪 Interactive Lab N` | `.loc` vs `.iloc` Explorer, One-Way ANOVA |
| Research-method | `.lab-card` + `.lab-badge` / `.lab-title` | `Interactive Lab`, `Mini-Lab`, `Self-Audit`… | APA Citation Builder, PRISMA Funnel, Scale Sandbox |
| IT-PM | `.lab-card`, `.lab-panel`, `.lab` | `🧪 Interactive Lab…` | Triple Constraint Simulator, NPV/COCOMO/EVM, SemVer Builder |
| Statistics | `.lab-card` (ch1, ch2, ch5), bảng lọc nhanh (ch7, ch8) | `Interactive Lab` / `Interactive Explorer` | Systematic Sampling, Standard Error, A/B Testing, Method & Library Filter |

Ngoài ra DA-with-Python còn dùng `.quiz-box` với các nút `.quiz-opt`; đáp án đúng/sai và giải thích được xử lý bởi hàm `answerQuiz()` trong từng trang. Một số checklist trong Research-method tự lưu trạng thái riêng qua key `rmd3001_chk_<data-store-key>`.

---

## 💾 Tiến độ học tập

Mỗi môn lưu một object JSON dạng `{ "ch1": true, "ch2": false, ... }` dưới sáu key riêng:

| Môn | Key `localStorage` |
|---|---|
| DW & DM | `scrapbook_dwdm_7chapters_progress_v1` |
| Chuyển đổi số | `scrapbook_digital_transformation_5ch_progress_v1` |
| Python DA | `scrapbook_da_python_7ch_progress_v1` |
| Research Method | `scrapbook_research_method_5ch_progress_v1` |
| IT-PM | `scrapbook_itpm_9ch_progress_v1` |
| Statistics | `scrapbook_statistics_8ch_progress_v1` |

- Trang chương ghi trạng thái khi tick "Đánh dấu đã đọc".
- `index.html` đọc cả sáu key để vẽ thanh tiến độ tổng (41 chương) và từng môn.
- **Không đổi tên sáu key này**, nếu không người học sẽ mất tiến độ đã tích.
- Chuyển đổi số có thêm key phụ cho checkbox mục tiêu: `STORAGE_KEY + "_goals_" + CHAPTER_ID + "_" + goal`.

Muốn đặt lại tiến độ: mở DevTools → Application → Local Storage và xóa sáu key trên.

---

## 🛠️ Công nghệ

| Thành phần | Sử dụng |
|---|---|
| Markup | HTML5, `lang="vi"`, SVG nội tuyến |
| Styling | CSS3 thuần: custom properties, Grid, Flexbox, `clamp()`, animation/transition |
| Logic | JavaScript ES6+ thuần (DOM API, `localStorage`, không module, không thư viện) |
| Font | Google Fonts: Be Vietnam Pro, Patrick Hand, JetBrains Mono, IBM Plex Mono, Mali (tùy bộ môn) |
| Build tool | Không có — chạy trực tiếp file HTML |
| Package manager | Không có `package.json`, không dependency |

---

## 🎨 Ngôn ngữ thiết kế

- Nền giấy `--paper` có chấm bi, đường kẻ nét đứt, bóng đổ mềm.
- Thẻ chương kiểu **polaroid** xoay nhẹ (`--tilt`), dán bằng **washi tape** (`--tape-tilt`, `--tape-color`).
- Mỗi môn có bảng màu riêng (mint, butter, coral, sky, lavender, peach, sage).
- Tiêu đề dùng font viết tay **Patrick Hand**; nội dung dùng **Be Vietnam Pro**; code dùng **JetBrains Mono** / **IBM Plex Mono**.
- Sáu bộ có CSS/JS nội bộ khác nhau (tên class ribbon, footer, checkbox…) nhưng thống nhất ở các class dùng chung như `.nav-mini`, `.done-toggle`; tất cả dùng chung `.chapter-footer-nav` + `.nav-card`.

---

## ➕ Thêm một chương mới

1. **Tạo file** trong thư mục môn, đặt tên `chapter-N-ten-chuong.html`, dựa trên một chương cùng bộ làm mẫu.
2. **Cập nhật `<title>`** theo mẫu:
   - `Chapter 0N: <Tên chương> — MIS3009 Study Scrapbook`
   - `Chapter 0N: <Tên chương> — Digital Transformation Scrapbook`
   - `Chapter 0N: <Tên chương> — Python for Data Analysis Scrapbook`
   - `Chapter 0N: <Tên chương> — Research Method Scrapbook`
   - `Chapter 0N: <Tên chương> — IT-PM Study Scrapbook`
   - `Chapter 0N: <Tên chương> — Statistics Study Scrapbook`
3. **Khai báo chương** trong mảng `chapters` của `index.html` với đủ trường: `id`, `subject`, `number`, `partLabel`, `title`, `description`, `lab`, `href`, `color`, `tapeColor`, `tilt`, `tapeTilt`.
4. **Đồng bộ số liệu** trong `index.html`:
   - Nhãn filter ("Tất cả (N)", số của từng môn).
   - `SUBJECTS[subject].total`, text `spCount-*` mặc định.
   - `aria-valuemax` của `#progressBar`, text "Đã xem 0 / N chapters".
   - Dòng "Danh sách N chương học" và `aria-label` của grid.
5. **Nối điều hướng**: cập nhật nút "chương tiếp theo" của chương trước và "chương trước" của chương sau (hoặc trỏ `../index.html` ở đầu/cuối bộ).
6. **Kiểm tra link tương đối**: chương cùng thư mục dùng tên file trực tiếp (không `./`), về hub luôn `../index.html`.

Chi tiết đầy đủ về quy ước, cấu trúc từng bộ và checklist kiểm tra nằm trong [`AGENTS.md`](AGENTS.md).

---

## ✅ Kiểm tra nhanh trước khi commit

- Mọi `href` nội bộ trỏ tới file tồn tại.
- Không còn `href="./index.html"` hoặc `href="index.html"` thiếu `../` trong sáu thư mục môn.
- Mọi `<script>` parse được (có thể kiểm tra bằng `new vm.Script(...)` trong Node).
- `index.html`: `chapters.length === 41`, đúng 7/5/7/5/9/8 theo môn, `id` không trùng trong cùng môn, `href` không trùng.
- Mở thử một chương ở desktop và mobile: ribbon, tiến độ cuộn, checkbox "đã đọc", lab và quiz vẫn hoạt động.

---

## 🌐 Trình duyệt hỗ trợ

Các trình duyệt hiện đại: Chrome, Edge, Firefox, Safari (bản gần đây). Một số hiệu ứng làm mờ (`backdrop-filter`) có thể khác nhẹ giữa các trình duyệt nhưng không ảnh hưởng nội dung.

---

## 📝 Ghi chú

- Đây là tài liệu học tập cá nhân; nội dung bài giảng được tóm tắt và biên soạn lại từ tài liệu môn học.
- Mỗi file chương dài khoảng 1.200–2.800 dòng và tự chứa hoàn toàn — khi chỉnh sửa nên tìm chuỗi chính xác để thay thế, tránh viết lại toàn file.
- Font Google cần Internet ở lần tải đầu; khi offline trang vẫn hiển thị bình thường với font dự phòng.
- Không có giấy phép chính thức đi kèm; vui lòng ghi nguồn nếu chia sẻ lại.
