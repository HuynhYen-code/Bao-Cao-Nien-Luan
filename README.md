# Template Báo Cáo Niên Luận (LaTeX - ĐH Cần Thơ)

Template LaTeX chuẩn hóa cho nhóm **2 thành viên** cùng soạn thảo báo cáo thông qua Git/GitHub (hoặc đồng bộ với Overleaf).

## 1. Cấu trúc thư mục

```text
BaoCaoNienLuan/
├── main.tex                  # File gốc để biên dịch toàn bộ báo cáo
├── .latexmkrc                # Cấu hình biên dịch tự động (pdflatex + biber + shell-escape)
├── config/
│   ├── info.tex              # Thông tin chung: tên đề tài, 2 sinh viên, MSSV, GVHD
│   ├── public.tex            # Khai báo các gói LaTeX
│   ├── headings.tex          # Định dạng tiêu đề Part/Chapter/Section
│   ├── page-setup.tex        # Header, footer và đánh số trang
│   ├── lists.tex             # Định dạng danh mục hình ảnh, bảng biểu
│   ├── tocs.tex              # Định dạng mục lục
│   ├── refs.tex              # Cấu hình tài liệu tham khảo (biblatex + biber)
│   ├── code-cell.tex         # Môi trường chèn code pythonminted
│   └── line-for-hand-writing.tex
├── minor-pages/              # Bìa ngoài, bìa trong, nhận xét, cảm ơn, mục lục, viết tắt, tóm lược
├── part-01/                  # Phần I: Giới thiệu (sec-01 .. sec-06)
├── part-02/                  # Phần II: Nội dung (chap-01 .. chap-03)
├── part-03/                  # Phần III: Kết luận (sec-01 .. sec-02)
├── images/                   # Hình ảnh minh họa (logo.png và images/part-02/chap-01..03/)
└── bib/
    └── refs.bib              # Danh sách tài liệu tham khảo (BibTeX)
```

## 2. Cập nhật thông tin đề tài và thành viên

Mở file `config/info.tex` và điền đầy đủ thông tin một lần duy nhất:
- `\titleVi`, `\titleEn`: Tên đề tài tiếng Việt và tiếng Anh.
- `\studentOneName`, `\studentOneId`: Họ tên và MSSV thành viên 1.
- `\studentTwoName`, `\studentTwoId`: Họ tên và MSSV thành viên 2.
- `\studentCourse`: Khóa học.
- `\advisorName`: Học vị và họ tên giảng viên hướng dẫn.
- `\reportLocationDate`: Địa điểm và tháng/năm (ví dụ: `Cần Thơ, 12/2026`).

Thông tin này sẽ tự động đồng bộ vào `minor-pages/outer-cover.tex`, `minor-pages/inner-cover.tex` và `minor-pages/thanks.tex`.

## 3. Quy trình làm việc nhóm 2 thành viên (Git / GitHub)

### Thiết lập ban đầu (1 lần)
1. **Thành viên 1** tạo repository mới trên GitHub (không cần tạo sẵn README/gitignore vì repo local đã có) và đẩy code lên:
   ```bash
   git remote add origin <URL_REPO_GITHUB>
   git push -u origin main
   ```
2. Vào **Settings → Collaborators** trên GitHub để mời **Thành viên 2**.
3. **Thành viên 2** clone repository về máy:
   ```bash
   git clone <URL_REPO_GITHUB>
   ```

### Phân chia file để hạn chế xung đột (merge conflict)
Do báo cáo đã được tách nhỏ thành từng chương/mục riêng, 2 thành viên nên phân công theo file/thư mục độc lập, ví dụ:
- **Thành viên A**: `part-01/`, `part-02/chap-01/`, `minor-pages/abstract-*.tex`
- **Thành viên B**: `part-02/chap-02/`, `part-02/chap-03/`, `part-03/`, `minor-pages/acronym.tex`
- Hình ảnh đặt đúng thư mục chương tương ứng (`images/part-02/chap-01/`, `chap-02/`, `chap-03/`) và đặt tên file rõ ràng, không dấu.

### Thao tác Git hằng ngày
Trước khi bắt đầu viết hoặc trước khi push, luôn kéo thay đổi mới nhất từ nhóm:
```bash
git pull --rebase origin main
```
Nếu có dùng nhánh riêng theo từng phần:
```bash
git checkout -b feat/chap-01
# ... chỉnh sửa và commit ...
git push -u origin feat/chap-01
```
Sau đó tạo Pull Request trên GitHub để thành viên còn lại xem nhanh rồi merge vào `main`.

### Mẹo tránh conflict khi cùng sửa chung một file `.tex`
- **Viết mỗi câu trên một dòng**: Git so sánh theo từng dòng; ngắt dòng sau mỗi câu giúp 2 người sửa khác câu trong cùng một đoạn văn vẫn tự động gộp được mà không báo conflict.
- **Không commit file sinh ra khi biên dịch** (`main.pdf`, `*.aux`, `*.log`, `*.toc`...) — các file này đã được chặn sẵn trong `.gitignore`.

## 4. Hướng dẫn biên dịch báo cáo

### Cách 1: Biên dịch trên máy (VS Code + MiKTeX / TeX Live)
1. Cài đặt **MiKTeX** (hoặc **TeX Live**) và **VS Code** kèm extension **LaTeX Workshop** (`.vscode/extensions.json` sẽ gợi ý tự động).
2. Mở thư mục này bằng VS Code và mở `main.tex`, nhấn **Ctrl+S** (hoặc bấm nút Build) — `.vscode/settings.json` và `.latexmkrc` đã cấu hình sẵn `latexmk` (`pdflatex` + `biber` + `-shell-escape`).
3. Hoặc chạy trực tiếp bằng terminal:
   ```bash
   latexmk main.tex
   ```
   Để dọn file tạm sau khi biên dịch:
   ```bash
   latexmk -C
   ```

> **Lưu ý về gói `minted` (tô màu mã nguồn):** `config/public.tex` có nạp `\usepackage{minted}`, yêu cầu máy có sẵn Python và thư viện `pygments` (`pip install Pygments`) cùng cờ `-shell-escape` (đã bật sẵn trong `.latexmkrc`). Nếu không cần chèn code bằng `pythonminted`, bạn có thể comment dòng `\usepackage{minted}` trong `config/public.tex` và `\input{config/code-cell}` trong `main.tex`.

### Cách 2: Biên dịch trên Overleaf
Nếu dùng Overleaf, đảm bảo chọn **Compiler = pdfLaTeX** trong mục **Menu → Settings** (vì template dùng `\usepackage[utf8]{vietnam}`).

## 5. Tham khảo nhanh cú pháp trong template

- **Đánh số đề mục:** Template tắt đánh số tự động ở `config/headings.tex`, vì vậy cần ghi rõ số thứ tự trong tên mục (ví dụ `\subsection{1. Đặt vấn đề}`, `\subsubsection{1.1. ...}`).
- **Chèn hình ảnh:**
  ```latex
  \begin{figure}[H]
      \centering
      \includegraphics[width=0.8\linewidth]{images/part-02/chap-01/ten-anh.png}
      \vspace{0.3cm}
      \caption{Mô tả hình ảnh}
      \label{fig:ten-nhan}
  \end{figure}
  ```
  Tham chiếu trong văn bản: `Hình~\ref{fig:ten-nhan}`.
- **Chèn bảng biểu:** xem mẫu trong `part-02/chap-02/sec-02/sec-02.tex`, tham chiếu bằng `Bảng~\ref{tab:ten-nhan}`.
- **Trích dẫn tài liệu:** thêm mục BibTeX vào `bib/refs.bib` và gọi `\cite{khoa-trich-dan}` trong văn bản.
