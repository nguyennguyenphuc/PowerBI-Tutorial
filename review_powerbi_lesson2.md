# Review Report — Lesson 2: Data Transformation and Modeling (Lần 2)

## Tổng quan
- **Chủ đề:** Data Cleaning (Power Query), Star Schema, Relationships, DAX cơ bản
- **Độ dài:** 6 sections chính (I–VI) + tham khảo, ~790 dòng
- **Ấn tượng chung:** Bài viết **hoàn thiện hơn nhiều** so với lần review trước. Thuật ngữ nhất quán, nội dung bổ sung từ sách Power Query rất giá trị (đặc biệt các pitfall). Một số chỗ cần sửa nhỏ.

---

## Đánh giá tổng thể

| Tiêu chí | Điểm | Nhận xét |
|:---------|:----:|:---------|
| Tính dễ hiểu | ⭐⭐⭐⭐⭐ | Ví dụ cụ thể, ẩn dụ tốt ("nhà bếp"), pipeline diagram rõ ràng |
| Tính đầy đủ | ⭐⭐⭐⭐ | Đã bổ sung nhiều pitfall hữu ích. Chỉ thiếu nhỏ: Add Column from Examples |
| Tính chính xác | ⭐⭐⭐⭐ | Có 1 typo (CRITICAL). Schema khớp ví dụ tốt hơn trước |
| Hình minh họa | ⭐⭐⭐ | 8 hình đều vẫn là placeholder — chưa có screenshot thực |
| Code blocks | ⭐⭐⭐⭐⭐ | DAX/M code chính xác, có giải thích, tên bảng/cột khớp schema |
| Giọng văn | ⭐⭐⭐⭐⭐ | Thân thiện, dùng "chúng ta", không hàn lâm |
| Flow dẫn dắt | ⭐⭐⭐⭐ | Pipeline rõ. Section II.C–II.D hơi dày tip/warning boxes |
| Tính tự nhiên | ⭐⭐⭐⭐ | Đọc mượt, ít cụm từ máy móc |
| Không AI-style | ⭐⭐⭐⭐ | Không quá nhiều `---`, câu ngắn gọn |
| **TỔNG** | **38/45** | Tăng từ ~30/45 lần trước |

---

## Vấn đề phát hiện

### 🔴 CRITICAL

**🔍 ISSUE-1: Typo "Locale kác" — lỗi chính tả quan trọng**
- **Section:** II.D, dòng 240
- **Mô tả:** Tiêu đề box ghi `"Locale kác nhau"` — thiếu dấu `h`, đúng phải là **"khác"**
- **Đề xuất:** Sửa thành `"Locale khác nhau có thể gây lỗi Date"`

### 🟡 CLARITY

**🔍 ISSUE-2: Section II.C–II.D quá nhiều box liên tiếp**
- **Section:** II.C (dòng 156–189) và II.D (dòng 232–246)
- **Mô tả:** II.C có **5 box** liên tiếp. II.D có **4 box** liên tiếp. Đọc liên tục nhiều box gây cảm giác "ngợp".
- **Đề xuất:** Thêm 1-2 câu text bình thường xen giữa các box để "giãn" nội dung.

**🔍 ISSUE-3: "Sẽ học chi tiết ở bài nâng cao" thiếu cụ thể**
- **Section:** II.C, dòng 189
- **Đề xuất:** Ghi cụ thể bài nào, hoặc đổi thành "Đây là chủ đề nâng cao, sẽ học ở các bài sau."

### 🟠 COMPLETENESS

**🔍 ISSUE-4: 8/8 hình vẫn là placeholder**
- **Đề xuất:** Chụp screenshot Power BI Desktop cho ít nhất 3 hình chính

### 🔵 STYLE

**🔍 ISSUE-5: Dấu ¶ cho concept box ít phổ biến**
- **Đề xuất:** Đổi `¶ Khái niệm:` thành `📖 Khái niệm:` cho nhất quán với emoji

### 🟢 MINOR

**🔍 ISSUE-6: "giả sử" nên in đậm ở IV.C dòng 533**
- **Đề xuất:** In đậm: `"**giả sử** bảng Fact_Sales có thêm cột ShipDate"`

---

## Đề xuất cải tiến
1. Sửa typo "kác" → "khác" (CRITICAL)
2. Xen text giữa các box ở II.C–II.D
3. Screenshot thực cho 3 hình chính
4. Đổi ¶ sang 📖
5. In đậm "giả sử" ở IV.C
