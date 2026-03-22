# Writing Teacher — Nhật ký kinh nghiệm

> File này được agent tự động cập nhật sau mỗi lần viết bài.
> **QUAN TRỌNG:** Đọc file này ĐẦU TIÊN trước khi viết bài mới.

---

## Lỗi đã mắc & bài học

| # | Lỗi | Bối cảnh | Cách đã sửa | Bài học |
|:-:|:----|:---------|:------------|:-------|
| 1 | Đánh số subsection bị xáo trộn (A→B→C→**E**→D→F) | `tableau_preprocessing_functions.md` Section III | Đổi lại thứ tự: C→D(Type Conversion)→E(Ad-hoc)→F(Logical) | Luôn kiểm tra thứ tự chữ cái/số trước khi submit |
| 2 | Lỗi đánh máy: `táng` thay vì `tháng`, `trỪn` thay vì `trên` | Cả 2 bài Tableau | Sửa trực tiếp | Cần đọc lướt lại để phát hiện typo trước khi nộp bài |
| 3 | Hình ảnh placeholder chưa được điền — ✅ **ĐÃ SỬA** bằng cách trích xuất từ PDF nguồn | Cả 2 bài Tableau | Render PDF → PNG (pymupdf dpi=200), crop vùng hình cần → save vào `images/`, chèn `![caption](images/file.png)` + italics caption | Quy trình: (1) render tất cả trang PDF, (2) xem từng trang tìm hình phù hợp, (3) crop vùng cần, (4) chèn inline với caption |
| 4 | Section E của Preprocessing gộp 2 chủ đề không liên quan: Ad-hoc Calculation + xử lý NULL | `tableau_preprocessing_functions.md` | Tách thành 2 section độc lập | Mỗi section chỉ nên có 1 chủ đề rõ ràng |
| 5 | Typo trong sections mới viết: "kích thước" (kích), "mảt người" (mắt), tham chiếu "3 loại" cũ | `tableau_basic_charts.md` sections VI, VIII, X | Sửa trực tiếp qua review | Khi mở rộng bài → luôn chạy review pass toàn bộ file, đặc biệt sections mới + tham chiếu cũ |
| 6 | Tên bảng không nhất quán: ví dụ dùng `Sales[Amount]` nhưng dataset tên là `Fact_Sales` | `powerbi_lesson2` Section V.A bảng Measure vs Calculated Column | Đổi thành `Fact_Sales[Amount]` | Khi dùng nhiều bảng, luôn kiểm tra tên bảng trong ví dụ có khớp với schema đã định nghĩa |
| 7 | Ví dụ Calculated Column dùng cột `Cost` nhưng schema không có cột này | `powerbi_lesson2` Section V.A | Đổi ví dụ thành `IF(Fact_Sales[Amount] > 1000000, "High", "Low")` | Ví dụ phải dùng đúng các cột đã định nghĩa trong schema — không được "bịa" cột mới |
| 8 | Dịch "Cardinality" thành "Lực lượng" — không phổ biến, sinh viên bối rối | `powerbi_lesson2` Section IV.A | Đổi thành "kiểu quan hệ về số lượng" | Dịch thuật ngữ nên ưu tiên **nghĩa dễ hiểu** hơn là dịch sát từ điển |
| 9 | Ví dụ VAR dùng `Fact_Sales[Cost]` nhưng schema không có cột Cost | `powerbi_lesson2` Section V.E (bổ sung từ NotebookLM) | Đổi thành Avg Revenue Per Unit dùng Amount và Quantity | Khi bổ sung nội dung từ nguồn mới, luôn **đối chiếu ví dụ với schema** đã định nghĩa — nguồn PDF có thể dùng schema khác |

## Mẫu viết hiệu quả

| # | Chủ đề | Cấu trúc | Tại sao hiệu quả |
|:-:|:-------|:---------|:-----------------|
| 1 | Discrete vs Continuous Date (Basic Charts) | Bảng so sánh + ví dụ "đường bị đứt" + hướng dẫn khắc phục | Bắt đúng pain point thực tế của người dùng Tableau mới |
| 2 | Pattern "Khi nào dùng" cho từng chart type | Câu hỏi phân tích → Chart → Lý do | Xuất phát từ câu hỏi, không phải từ data — đúng tư duy phân tích |
| 3 | Quick Reference Table cuối bài (Preprocessing) | "Vấn đề thực tế" → "Hàm xử lý" → "Ví dụ nhanh" | Sắp xếp theo góc nhìn người dùng (problem-first) thay vì tên hàm |
| 4 | Pattern chèn hình: `![alt](path)` + `*Caption italic*` | Hình → Caption italic → Giải thích trong text | Đúng chuẩn AIO2025: luôn cho xem hình trước, caption mô tả, text tham chiếu |
| 5 | Star Schema how-to: 2 cách tách bảng | Cách 1: Chuẩn bị Excel (mỗi sheet = 1 bảng). Cách 2: Reference + Remove Columns trong Power Query | Sinh viên cần biết HOW, không chỉ WHAT — luôn có hướng dẫn thực hành |

## Mẹo viết bài

1. **Hình ảnh Tableau là bắt buộc** — không thể để placeholder. Chụp màn hình Tableau Desktop ngay khi viết từng bước.
2. **Bảng tổng kết nên dùng "Vấn đề thực tế" làm cột đầu**, không dùng tên hàm — giúp người đọc tra cứu theo nhu cầu thay vì phải nhớ tên hàm.
3. **Kiểm tra thứ tự đánh số subsection** (A, B, C...) trước khi nộp — đặc biệt khi reorder section trong quá trình viết.
4. **Mỗi section chỉ 1 chủ đề** — không gộp 2 chủ đề khác nhau vào cùng một subsection dù chúng "có phần liên quan".
5. **Compute Using trong Quick Table Calculation**: đừng quên giải thích tại sao chọn "Cell" vs "Table" — đây thường là điểm gây nhầm lẫn nhất.
6. **Quy trình chèn hình từ PDF**: render PDF → view_file tìm trang phù hợp → crop/copy vào `images/` → chèn `![Hình N: mô tả](images/file.png)` + dòng italic `*Hình N: caption chi tiết*`. Luôn đặt hình ngay SAU đoạn văn mô tả bước liên quan.
7. **Luôn kiểm tra tên bảng/cột trong ví dụ** đối chiếu với schema đã định nghĩa — không được dùng cột chưa khai báo.
8. **Dịch thuật ngữ** ưu tiên nghĩa dễ hiểu hơn dịch sát từ điển. VD: "Cardinality" nên là "kiểu quan hệ về số lượng" chứ không phải "Lực lượng".
9. **Khi giải thích tính năng tool** (VD: Remove Duplicates), luôn nói rõ tiêu chí mặc định và cách thay đổi tiêu chí.
10. **Khi giới thiệu khái niệm (VD: Star Schema)**, luôn có cả WHAT (là gì) và HOW (để thực hiện, bấm vào đâu).
