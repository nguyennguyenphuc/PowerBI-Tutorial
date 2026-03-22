# Research Notes — Power BI Lesson 2: Data Transformation and Modeling

## Phạm vi
- **Chủ đề:** Data Transformation and Modeling trong Power BI
- **Đối tượng:** Sinh viên AI/Data mới bắt đầu học Power BI, đã có kiến thức Lesson 1 (giao diện, kết nối dữ liệu, chọn chart)
- **Chiều sâu:** Hướng dẫn thực hành step-by-step với ví dụ cụ thể
- **Phạm vi:** Lý thuyết + Thực hành Power Query, Star Schema, Relationships, DAX cơ bản

## Nguồn đã đọc

### 1. Microsoft Learn — Star Schema Guidance
- **URL:** https://learn.microsoft.com/en-us/power-bi/guidance/star-schema
- **Key concepts:**
  - Star schema: mature modeling approach — classify tables as **dimension** or **fact**
  - **Dimension tables:** mô tả business entities (products, people, places, time). Có key column + descriptive columns cho filtering/grouping
  - **Fact tables:** lưu observations/events (sales orders, stock balances). Chứa dimension key columns + numeric measure columns
  - Relationship cardinality: one-to-many (dimension → fact)
  - Filter propagation: từ dimension → fact table
  - Concepts liên quan: Measures, Surrogate keys, Snowflake dimensions, Role-playing dimensions, Slowly changing dimensions

### 2. Microsoft Learn — Power Query Editor Overview
- **URL:** https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-query-overview
- **Key concepts:**
  - Power Query Editor: công cụ chính để transform/shape data
  - Ribbon tools: Home, Transform, Add Column
  - Queries pane, Data pane, Query Settings pane
  - Applied Steps: ghi lại mọi transformation step

### 3. Web Search — Power Query Data Cleaning Techniques
- **Key concepts:**
  - **Data Types:** Đảm bảo đúng data type (text, number, date, currency)
  - **Remove Duplicates:** Loại bỏ dòng trùng lặp
  - **Handle Missing Values (Nulls):** Remove/Replace null values
  - **Text Manipulation:** Trim spaces, Change case, Replace values — giải quyết synonyms
  - **Split/Merge Columns:** Tách/gộp cột theo delimiter
  - **Filter/Sort:** Lọc và sắp xếp dữ liệu
  - **Remove Unnecessary Columns/Rows:** Loại bỏ cột/dòng không cần thiết
  - **Data Profiling:** Kiểm tra chất lượng dữ liệu (Column Quality, Distribution, Profile)
  - M Language: ngôn ngữ phía sau Power Query

### 4. Web Search — Star Schema / Dimensional Modeling
- **Key concepts:**
  - **Kimball model:** Approach phổ biến cho dimensional modeling
  - **Fact Table characteristics:** Tall & narrow, transactional, chứa measures + foreign keys
  - **Dimension Table characteristics:** Wide, descriptive, chứa primary keys, mostly text
  - **Date Dimension:** Luôn cần có, rất quan trọng
  - **Best practices:** Surrogate keys, single-direction filtering, avoid bidirectional

### 5. Web Search — DAX SUM Function & Calculated Measures
- **Key concepts:**
  - **DAX (Data Analysis Expressions):** Formula language cho Power BI
  - **Measure vs Calculated Column:** Measure = dynamic, không lưu trong table, tính khi cần dựa trên filter context. Calculated Column = row-by-row, lưu trong model
  - **SUM syntax:** `Total Sales = SUM(Sales[Amount])`
  - **Filter Context:** DAX measures thay đổi kết quả dựa trên filter context
  - Các hàm cơ bản khác: AVERAGE, COUNT, COUNTROWS, MIN, MAX

### 6. Web Search — Data Relationships in Power BI
- **Key concepts:**
  - **Autodetect:** Power BI tự tìm relationships khi load tables cùng lúc
  - **Manual creation:** Drag-drop trong Model View hoặc Manage Relationships dialog
  - **Cardinality types:** One-to-One, One-to-Many (phổ biến nhất), Many-to-Many
  - **Cross-filter direction:** Single (default, recommended) vs Bidirectional
  - **Active vs Inactive relationships:** Chỉ 1 active relationship giữa 2 tables

## Kiến thức tổng hợp

### Concepts chính (từ đơn giản → phức tạp)

1. **Power Query Editor** — "nhà bếp" chuẩn bị nguyên liệu trước khi nấu (phân tích)
2. **Data Cleaning techniques** — standardize text, remove duplicates/nulls, fix data types
3. **Star Schema** — cấu trúc Fact + Dimension tables
4. **Relationships** — kết nối các bảng lại với nhau
5. **DAX Measures** — tạo calculated measures (SUM, AVERAGE...)

### Flow dẫn dắt bài viết

```
Dữ liệu thô (messy)
    │
    ▼
Power Query: Làm sạch + Transform
    │
    ▼
Star Schema: Tổ chức thành Fact + Dimension
    │
    ▼
Relationships: Kết nối các bảng
    │
    ▼
DAX: Tạo measures để phân tích
    │
    ▼
Kết quả: Data model sẵn sàng cho visualization
```

### Dataset mẫu gợi ý

Sử dụng dataset bán hàng (Sales) đơn giản:
- **Fact_Sales:** OrderID, Date, ProductID, CustomerID, Quantity, UnitPrice, Amount
- **Dim_Product:** ProductID, ProductName, Category, SubCategory
- **Dim_Customer:** CustomerID, CustomerName, City, Region
- **Dim_Date:** Date, Year, Quarter, Month, MonthName, DayOfWeek

→ Xuyên suốt bài, dùng dataset này cho tất cả ví dụ

## Outline sơ bộ

### I. Giới thiệu (1-2 trang)
- Bối cảnh: Dữ liệu thô từ thực tế luôn "bẩn" — cần xử lý trước khi phân tích
- Vấn đề thực tế: duplicate, sai data type, tên không thống nhất ("Hà Nội" vs "Ha Noi" vs "HN")
- Lesson 2 sẽ cover 4 kỹ năng: Clean → Model → Relate → Calculate
- Hình tổng quan: pipeline từ raw data → clean model

### II. Data Cleaning với Power Query (5-6 trang)
#### II.A. Power Query Editor là gì?
- Giới thiệu giao diện Power Query Editor
- Applied Steps — "lịch sử" các bước transform
- Hình: giao diện Power Query Editor

#### II.B. Standardize Text (giải quyết synonyms)
- Ví dụ: cột "Thành phố" có "Hà Nội", "Ha Noi", "HN" → chuẩn hóa thành "Hà Nội"
- Replace Values
- Trim, Clean

#### II.C. Quản lý Rows và Columns
- Remove Rows: blank, duplicate, errors
- Remove/Keep Columns: chỉ giữ cột cần thiết
- Reorder columns

#### II.D. Sửa Data Types
- Ví dụ: cột "Price" bị nhận là Text → đổi sang Currency/Decimal
- Cột "Date" dạng Text → đổi sang Date
- Tại sao quan trọng: sai data type → phép tính sai, sort sai

### III. Dimensional Modeling — Star Schema (3-4 trang)
#### III.A. Tại sao cần tổ chức dữ liệu?
- Flat table (1 bảng duy nhất) vs Star Schema (nhiều bảng)
- Ví dụ: 1 bảng Sales có 50 cột → tách thành Fact + Dim

#### III.B. Fact Table vs Dimension Table
- Bảng so sánh chi tiết
- Ví dụ cụ thể với dataset Sales
- Hình: sơ đồ Star Schema

#### III.C. Thiết kế Star Schema cho dataset mẫu
- Step-by-step: từ flat table → tách thành 4 bảng
- Hình: kết quả cuối cùng trong Model View

### IV. Establishing Data Relationships (2-3 trang)
#### IV.A. Relationship là gì?
- Khái niệm: liên kết giữa 2 bảng qua key column
- Cardinality: One-to-Many (phổ biến nhất)
- Cross-filter direction

#### IV.B. Tạo Relationships trong Power BI
- Cách 1: Autodetect
- Cách 2: Drag-drop trong Model View
- Cách 3: Manage Relationships dialog
- Hình: trước và sau khi tạo relationships

### V. Introduction to DAX (3-4 trang)
#### V.A. DAX là gì?
- Data Analysis Expressions — ngôn ngữ tính toán trong Power BI
- Measure vs Calculated Column — khi nào dùng gì?

#### V.B. Tạo Measure đầu tiên: Total Sales
- SUM function: `Total Sales = SUM(Fact_Sales[Amount])`
- Step-by-step trong Power BI Desktop
- Filter Context: measure thay đổi theo filter

#### V.C. Các hàm DAX cơ bản khác
- AVERAGE, COUNT, COUNTROWS, MIN, MAX
- Bảng tóm tắt: Hàm → Cú pháp → Ví dụ → Khi nào dùng

### VI. Tổng kết (1 trang)
- Bảng Quick Reference: Pipeline hoàn chỉnh
- Checklist: Các bước kiểm tra data model

### VII. Tài liệu tham khảo
- Microsoft Learn documentation
- The Definitive Guide to DAX (Ferrari & Russo)
- Power Query documentation

## Câu hỏi mở
1. Dataset mẫu nên dùng file Excel có sẵn hay tạo mới? → Nên tạo Excel mẫu đơn giản để sinh viên follow along
2. Có cần cover M Language không? → Chỉ nhắc nhẹ, không deep dive (quá advanced cho Lesson 2)
3. Lesson 1 đã cover những gì về kết nối dữ liệu? → Cần đảm bảo Lesson 2 tiếp nối smooth
