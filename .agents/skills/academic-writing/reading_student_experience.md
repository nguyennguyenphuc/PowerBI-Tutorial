# Reading Student — Nhật ký kinh nghiệm

> File này được agent tự động cập nhật sau mỗi lần review bài viết.
> **QUAN TRỌNG:** Đọc file này ĐẦU TIÊN trước khi review bài mới.

---

## Vấn đề đã phát hiện khi review

| # | Loại | Vấn đề | Cách Teacher đã sửa | Pattern cần chú ý |
|:-:|:----:|:-------|:--------------------|:-----------------|
| 1 | CRITICAL | 5/5 hình bài Basic Charts và 3/3 hình bài Preprocessing đều là placeholder | Cần chụp màn hình Tableau thực | Tableau tutorial thiếu hình = sinh viên không biết giao diện thực trông như thế nào |
| 2 | CRITICAL | Subsection III A→B→C→E→D→F (E trước D) | Đổi lại D↔E | Khi review: luôn kiểm tra thứ tự label |
| 3 | CLARITY | Typo: `táng` (Basic Charts, dòng 137), `trỪn` (Preprocessing, dòng 248) | Sửa thành `tháng`, `trên` | Đọc lướt phát hiện typo trước khi nộp |
| 4 | CLARITY | Cột "Trục Y" của Text Table trong bảng tổng kết Basic Charts ghi "Dimension" nhưng thực tế Text Table kéo Measure vào ô Text, không phải Rows | Cần sửa thành "Dimension/Measure (vào ô Text)" | Kiểm tra bảng tổng kết đối chiếu với nội dung thực tế bài |
| 5 | COMPLETENESS | Basic Charts thiếu giải thích "Compute Using → Cell" cho Stacked Bar 100% | Thêm giải thích Cell vs Table | Khi đề cập setting phức tạp, luôn giải thích tại sao chọn option đó |
| 6 | COMPLETENESS | `date_part = 'week'` không có trong bảng tham chiếu nhưng hàm `WEEK()` được dùng sau đó | Thêm vào bảng | Bảng tham chiếu phải nhất quán với nội dung sử dụng sau đó |
| 7 | COMPLETENESS | Star Schema chỉ giải thích WHAT (là gì) mà không có HOW (làm sao tách bảng) | Thêm 2 cách: Excel sheets / Power Query Reference | Bài về công cụ: luôn có hướng dẫn thực hành cụ thể |
| 8 | COMPLETENESS | Dim_Date không có hướng dẫn tạo (khác Dim_Product có sẵn trong data) | Thêm tip: Power Query Blank Query / DAX CALENDARAUTO() | Bảng cần tạo riêng (không có sẵn) phải được chỉ rõ |
| 9 | CLARITY | "Cardinality" dịch thành "Lực lượng" không phổ biến | Đổi thành "kiểu quan hệ về số lượng" | Kiểm tra thuật ngữ dịch có phổ biến trong giới CNTT VN không |
| 10 | MINOR | Ví dụ dùng `Sales[Amount]` nhưng dataset tên `Fact_Sales` | Sửa thành `Fact_Sales[Amount]` | Đối chiếu tên bảng/cột trong ví dụ với schema đã định nghĩa |
| 11 | CRITICAL | Bảng Fact vs Dim (III.B) liệt kê "Cost" — cột không có trong schema Fact_Sales | Đổi thành "UnitPrice" | Bảng tổng quát cũng phải khớp schema cụ thể |
| 12 | CRITICAL | IV.C nói Fact_Sales "có 2 cột ngày" nhưng schema chỉ có OrderDate (không có ShipDate) | Thêm "giả sử" trước ví dụ | Khi dùng cột chưa khai báo, luôn ghi rõ là giả sử/ví dụ mở rộng |
| 13 | CLARITY | SUMX (V.F) nói SUM×SUM sai nhưng không giải thích tại sao | Thêm ví dụ số: 2 đơn hàng chứng minh sai | Mỗi claim "X sai" phải kèm ví dụ chứng minh |
| 14 | CLARITY | Reference Query box dùng "StockID, StockName" — không khớp dataset | Đổi thành "ProductID, ProductName, Category" | Concept box cũng phải dùng tên cột từ dataset mẫu |
| 15 | STYLE | "core of automation" trích dẫn tiếng Anh giữa câu Việt không dịch | Đổi thành "cốt lõi của tự động hóa" | Trích dẫn tiếng Anh phải có dịch hoặc dùng tiếng Việt trực tiếp |

## Checklist mở rộng (học từ kinh nghiệm)

Ngoài checklist chuẩn trong `reading_student_guide.md`, thêm các điểm kiểm tra đã học:

1. **Kiểm tra thứ tự đánh số subsection** — A, B, C... hay 1, 2, 3... có đúng thứ tự không?
2. **Kiểm tra bảng tổng kết** đối chiếu với nội dung chi tiết trong bài — có mâu thuẫn không?
3. **Đếm số hình placeholder** — bài Tableau không được có hình placeholder khi nộp
4. **Kiểm tra mỗi setting/option phức tạp** có giải thích "tại sao chọn" không?
5. **Bảng tham chiếu** (như date_part) phải đồng nhất với cách dùng trong phần sau
6. **Section gộp 2+ chủ đề** — mỗi section chỉ 1 chủ đề rõ ràng
7. **Kiểm tra tên bảng/cột trong ví dụ** đối chiếu với schema đã định nghĩa trước đó trong bài
8. **Kiểm tra khái niệm có WHAT + HOW** — giải thích là gì không đủ, cần chỉ cách làm
9. **Kiểm tra thuật ngữ dịch** có phổ biến trong giới CNTT VN không (không dịch sát nhưng khó hiểu)

## Lỗi thường gặp khi review

1. **Đọc bỏ qua số thứ tự section** — nhìn vào nội dung mà quên kiểm tra số thứ tự A/B/C
2. **Không đối chiếu bảng tổng kết với nội dung bài** — dễ bỏ sót mâu thuẫn giữa 2 phần
3. **Bỏ qua hình placeholder** — tưởng là sẽ điền sau nên không flag, nhưng đây là CRITICAL nếu không có hình khi nộp
