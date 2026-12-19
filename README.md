# Báo Cáo Niên Luận — Nhận Dạng (AC) & Dự Đoán Sớm Hành Động (AA) với V-JEPA 2 / 2.1

Repository LaTeX chuẩn hóa theo mẫu **ĐH Cần Thơ** cho nhóm **2 thành viên (Phi Yên & Kiệt)**, thiết kế ánh xạ 1-1 sang bài báo khoa học quốc tế.

## 1. Cấu trúc thư mục

```text
BaoCaoNienLuan/
├── main.tex                       # File gốc để biên dịch toàn bộ báo cáo
├── .latexmkrc                     # Cấu hình biên dịch tự động (pdflatex + biber + shell-escape)
├── config/
│   ├── info.tex                   # Thông tin chung: tên đề tài, 2 sinh viên, MSSV, GVHD
│   └── ...                        # Cấu hình template ĐH Cần Thơ (headings, page-setup, refs...)
├── minor-pages/                   # Bìa ngoài/trong, nhận xét, cảm ơn, mục lục, viết tắt, tóm lược
│   ├── acronym.tex                # Danh mục từ viết tắt (26 thuật ngữ) [Kiệt]
│   ├── abstract-vi.tex            # Tóm lược tiếng Việt [Phi Yên]
│   └── abstract-en.tex            # Abstract tiếng Anh [Kiệt]
├── part-01/                       # Phần I: Giới thiệu (sec-01 .. sec-06)
│   ├── sec-01/sec-01.tex          # 1. Đặt vấn đề (AC & AA + EK100 audit + Diving48) [Phi Yên]
│   ├── sec-02/sec-02.tex          # 2. Nghiên cứu liên quan [Kiệt]
│   ├── sec-03/sec-03.tex          # 3. Mục tiêu đề tài [Phi Yên]
│   ├── sec-04/sec-04.tex          # 4. Đối tượng và phạm vi nghiên cứu [Kiệt]
│   ├── sec-05/sec-05.tex          # 5. Phương pháp nghiên cứu [Phi Yên]
│   └── sec-06/sec-06.tex          # 6. Bố cục quyển báo cáo [Kiệt]
├── part-02/                       # Phần II: Nội dung (3 Chương chuẩn ĐH Cần Thơ)
│   ├── chap-01/                   # Chương 1: Cơ sở lý thuyết, Bài toán & Kiểm toán giao thức
│   │   ├── sec-01/sec-01.tex      # 1. Mô tả bài toán AC & AA (tương đồng Diving48) [Kiệt]
│   │   ├── sec-02/sec-02.tex      # 2. Cơ sở lý thuyết (V-JEPA 2/2.1, Probe, Loss, XAI) [Kiệt]
│   │   └── sec-03/sec-03.tex      # 3. Kiểm toán EK100 Strict-PTS & tập phân tầng dev80 [Phi Yên]
│   ├── chap-02/                   # Chương 2: Dữ liệu, Kiến trúc AC--AA & Khung XAI
│   │   ├── sec-01/sec-01.tex      # 1. Dữ liệu Phòng Máy 20+ giờ (dùng chung AC & AA) [Kiệt]
│   │   ├── sec-02/sec-02.tex      # 2. Thiết kế & cải tiến nhánh AC (M2->M3, Compact, AC+) [Kiệt]
│   │   ├── sec-03/sec-03.tex      # 3. Thiết kế & cải tiến nhánh AA (V4--V5, V5+) [Phi Yên]
│   │   ├── sec-04/sec-04.tex      # 4. Khung White-Box XAI nhân quả (AC & AA) [Kiệt chủ trì]
│   │   └── sec-05/sec-05.tex      # 5. Cài đặt tối ưu hóa & đo lường Pareto [Phi Yên]
│   └── chap-03/                   # Chương 3: Kết quả thực nghiệm, XAI & Đánh giá
│       ├── sec-01/sec-01.tex      # 1. Kết quả EK100 Full & ek100_dev_80v [Phi Yên]
│       ├── sec-02/sec-02.tex      # 2. Kết quả nhánh AC trên Phòng Máy 20+ giờ [Kiệt]
│       ├── sec-03/sec-03.tex      # 3. Kết quả nhánh AA trên Phòng Máy 20+ giờ [Phi Yên]
│       ├── sec-04/sec-04.tex      # 4. Kết quả White-Box XAI & cải tiến AC+/V5+ [Kiệt chủ trì]
│       └── sec-05/sec-05.tex      # 5. Đối sánh tổng hợp AC--AA, Ablation & Thảo luận [Phi Yên]
├── part-03/                       # Phần III: Kết luận
│   ├── sec-01/sec-01.tex          # 1. Kết quả đạt được [Phi Yên]
│   └── sec-02/sec-02.tex          # 2. Hướng phát triển [Kiệt]
├── images/                        # Hình ảnh đặt đúng thư mục chap-01 / chap-02 / chap-03
└── bib/refs.bib                   # Tài liệu tham khảo (11 mục BibTeX chuẩn)
```

## 2. Phân công chi tiết cho 2 thành viên (cân đối 11 vs. 12 file, không đụng độ file)

| Thành viên | Trục nghiên cứu phụ trách | Các file `.tex` sở hữu chính |
| :--- | :--- | :--- |
| **Phi Yên** (TV1) | **Nhánh AA**, Kiểm toán **EK100 Full**, đối chứng **`ek100_dev_80v`**, cài đặt Pareto & tổng hợp so sánh **AC vs. AA** | `minor-pages/abstract-vi.tex`, `part-01/sec-01`, `part-01/sec-03`, `part-01/sec-05`, `part-02/chap-01/sec-03`, `part-02/chap-02/sec-03`, `part-02/chap-02/sec-05`, `part-02/chap-03/sec-01`, `part-02/chap-03/sec-03`, `part-02/chap-03/sec-05` *(phối hợp Kiệt bảng AC)*, `part-03/sec-01` |
| **Kiệt** (TV2) | **Nhánh AC** (Diving48-style & Causal Online), dữ liệu **Phòng Máy 20+ giờ**, cơ sở lý thuyết chung & khung **White-Box XAI** | `minor-pages/acronym.tex`, `minor-pages/abstract-en.tex`, `part-01/sec-02`, `part-01/sec-04`, `part-01/sec-06`, `part-02/chap-01/sec-01`, `part-02/chap-01/sec-02`, `part-02/chap-02/sec-01`, `part-02/chap-02/sec-02`, `part-02/chap-02/sec-04` *(phối hợp Phi Yên phần AA-XAI)*, `part-02/chap-03/sec-02`, `part-02/chap-03/sec-04` *(phối hợp Phi Yên cột V5B/V5+)*, `part-03/sec-02` |

> **Lưu ý:** Hai thành viên chỉ phối hợp nhẹ trên 3 bảng giao nhau (`chap-02/sec-04`, `chap-03/sec-04` điền cột `V5B/V5+` và `chap-03/sec-05` điền số `AC+`), các phần còn lại hoàn toàn tách file riêng nên hầu như **không xảy ra merge conflict**.

## 3. Thông tin chung & Quy trình Git

1. Điền đầy đủ họ tên, MSSV, khóa, GVHD và thời gian tại `config/info.tex`.
2. Trước khi làm việc:
   ```bash
   git pull --rebase origin main
   ```
3. Nên tạo nhánh riêng theo thành viên hoặc theo chương:
   ```bash
   # Phi Yên
   git checkout -b feat/aa-phiyen
   # Kiệt
   git checkout -b feat/ac-kiet
   ```
4. Viết mỗi câu trên một dòng và không commit file tạm (`main.pdf`, `*.aux`, `*.log`, `*.toc`... đã có trong `.gitignore`).

## 4. Hướng dẫn biên dịch báo cáo

- **VS Code + MiKTeX / TeX Live:** Mở `main.tex` và nhấn **Ctrl+S** (hoặc chạy `latexmk main.tex`). Nếu `biber` cần cập nhật mục trích dẫn mới, chạy `biber main` rồi `latexmk main.tex`.
- **Overleaf:** Chọn **Compiler = pdfLaTeX** trong **Menu -> Settings**.
- **Đánh số đề mục:** Template tắt đánh số tự động trong `config/headings.tex`, cần ghi rõ số thứ tự trong tiêu đề `\section`, `\subsection`, `\subsubsection`.
- **Bảng biểu:** Template dùng `\hline` và `\adjustbox{max width=\textwidth}{...}` (không nạp gói `booktabs`).
