# Lesson 2: Data Transformation and Modeling

## I. Giới thiệu

Ở Lesson 1, chúng ta đã biết cách kết nối và import dữ liệu vào Power BI. Nhưng thực tế, dữ liệu khi vừa import vào hiếm khi "sạch" và sẵn sàng phân tích ngay.

Hãy tưởng tượng bạn nhận file Excel từ phòng kinh doanh. Cột "Thành phố" có khi ghi "Hà Nội", có khi "Ha Noi", thậm chí "HN" — tất cả đều chỉ cùng một thành phố. Cột giá bán lẽ ra phải là số, nhưng bị nhận thành text vì ai đó nhập sai. Phân tích trên dữ liệu "bẩn" như vậy, kết quả sẽ hoàn toàn sai lệch.

Lesson 2 sẽ giúp chúng ta giải quyết vấn đề này qua **4 bước cốt lõi**:

1. **Làm sạch dữ liệu** bằng Power Query — chuẩn hóa text, xóa dòng thừa, sửa data type
2. **Tổ chức dữ liệu** theo Star Schema — tách thành Fact table và Dimension table
3. **Kết nối các bảng** bằng Relationships — để dữ liệu "nói chuyện" với nhau
4. **Tạo phép tính** bằng DAX — viết các measure cơ bản như Total Sales

Bốn bước này tạo thành một **pipeline hoàn chỉnh**, đưa dữ liệu từ trạng thái thô sơ ban đầu đến một data model gọn gàng, sẵn sàng cho visualization:

```
Raw Data (Excel, CSV...)
    │
    ▼
Power Query: Làm sạch + Chuẩn hóa
    │
    ▼
Star Schema: Tổ chức Fact + Dimension
    │
    ▼
Relationships: Kết nối các bảng
    │
    ▼
DAX Measures: Tạo phép tính
    │
    ▼
Data Model sẵn sàng → Report & Dashboard
```

*Hình 1: Pipeline xử lý dữ liệu trong Power BI — từ raw data đến data model hoàn chỉnh.*

Trong suốt bài viết, chúng ta sẽ dùng chung một **dataset bán hàng mẫu** gồm các bảng: `Fact_Sales` (dữ liệu giao dịch), `Dim_Product` (thông tin sản phẩm), `Dim_Customer` (thông tin khách hàng), và `Dim_Date` (bảng ngày tháng). Mỗi bước thực hành đều áp dụng trực tiếp lên dataset này, giúp các bạn thấy rõ kết quả từng giai đoạn.

## II. Data Cleaning với Power Query

### II.A. Power Query Editor — "Nhà bếp" chuẩn bị dữ liệu

Trước khi phân tích, dữ liệu cần được "nấu nướng" — làm sạch, cắt gọt, định hình lại cho phù hợp. Công cụ chuyên dụng cho việc này trong Power BI chính là **Power Query Editor**. Chúng ta có thể mở Power Query Editor bằng cách vào **Home → Transform Data**.

Giao diện Power Query Editor gồm 4 khu vực chính:

- **Ribbon (thanh công cụ trên cùng):** Chứa các tab Home, Transform, Add Column — nơi tập trung hầu hết các thao tác biến đổi dữ liệu.
- **Queries Pane (bên trái):** Danh sách tất cả các bảng (query) đang được xử lý. Mỗi bảng Excel import vào sẽ xuất hiện ở đây.
- **Data Preview (giữa):** Hiển thị dữ liệu hiện tại của bảng đang chọn. Đây là nơi chúng ta xem kết quả sau mỗi bước transform.
- **Query Settings (bên phải):** Quan trọng nhất là phần **Applied Steps** (Các bước đã áp dụng) — ghi lại **toàn bộ lịch sử** các bước biến đổi mà chúng ta đã thực hiện. Mỗi step tương ứng với một công thức trong ngôn ngữ **M** (ngôn ngữ lập trình phía sau Power Query). Chúng ta có thể click vào bất kỳ step nào để xem dữ liệu **tại thời điểm đó**, sửa đổi step, xóa step, hoặc chèn step mới giữa hai step có sẵn.

![Hình 2: Giao diện Power Query Editor với 4 khu vực chính](images/power_query_editor_interface.png)

*Hình 2: Giao diện Power Query Editor — Ribbon ở trên, Queries bên trái, Data Preview ở giữa, và Applied Steps bên phải.*

> **💡 Mẹo:** Nên bật **Formula Bar** (vào tab View → tick Formula Bar) để xem công thức M phía sau mỗi step. Nhờ đó chúng ta có thể kiểm tra xem Power BI đang làm gì "phía sau hậu trường". Ngoài ra, chuột phải vào step → **Properties** để đổi tên step cho dễ hiểu hơn — ví dụ đổi "Changed Type" thành "Sửa kiểu dữ liệu cột Amount".

Một tính năng rất hữu ích khác là **Data Profiling** — giúp chúng ta "chẩn đoán" chất lượng dữ liệu trước khi bắt tay cleaning. Để bật: vào tab **View** → tick chọn:

- **Column Quality:** Hiển thị thanh màu ở đầu mỗi cột, cho biết **% Valid** (hợp lệ), **% Error** (lỗi), và **% Empty** (rỗng). Nếu thấy cột nào có nhiều Error hoặc Empty, đó là cột cần xử lý trước.
- **Column Distribution:** Hiển thị biểu đồ nhỏ cho thấy phân bố giá trị — có bao nhiêu giá trị **distinct** (khác nhau) và bao nhiêu giá trị **unique** (chỉ xuất hiện 1 lần). Hữu ích để phát hiện cột nào nên làm key.
- **Column Profile:** Hiển thị thống kê chi tiết cho cột đang chọn — min, max, count, null count... Rất tiện khi cần hiểu nhanh đặc điểm dữ liệu.

> **⚠️ Lưu ý:** Mặc định, Data Profiling chỉ phân tích **1000 dòng đầu**. Để phân tích toàn bộ dataset, click vào dòng trạng thái phía dưới cửa sổ và chọn **"Column profiling based on entire data set"**.

> **💡 Mẹo nâng cao: Hàm `Table.Profile`**
>
> Theo cuốn *Collect, Combine, and Transform Data Using Power Query*: ngoài Data Profiling trên giao diện, M language còn có hàm `Table.Profile` — được tác giả gọi là "viên ngọc ẩn". Hàm này trả về bảng chứa thống kê chi tiết cho mỗi cột: Min, Max, Average, Standard Deviation, Count, Null Count, và Distinct Count. Rất hữu ích khi muốn kiểm tra nhanh chất lượng dữ liệu bằng code M.

### II.B. Chuẩn hóa Text — Giải quyết Biến thể dữ liệu

Một trong những vấn đề phổ biến nhất khi làm việc với dữ liệu thực tế là **biến thể** (**variations**) — cùng một giá trị nhưng được ghi theo nhiều cách khác nhau. Ví dụ, trong bảng khách hàng, cột "City" có thể chứa:

| Giá trị trong cột City | Ý nghĩa thực |
|:-----------------------|:-------------|
| Hà Nội | Thành phố Hà Nội |
| Ha Noi | Cũng là Hà Nội (không dấu) |
| HN | Viết tắt Hà Nội |
| hà nội | Hà Nội nhưng viết thường |

Khi tạo biểu đồ theo thành phố, Power BI sẽ coi đây là **4 thành phố khác nhau** — dẫn đến kết quả phân tích sai hoàn toàn. Cùng chuẩn hóa vấn đề này bằng Power Query.

**Bước 1: Replace Values**

Chọn cột City trong Data Preview, sau đó vào **Home → Replace Values** (hoặc chuột phải → Replace Values). Hộp thoại Replace Values cho phép chúng ta thay thế từng giá trị:

- Value to Find: `Ha Noi` → Replace With: `Hà Nội`
- Value to Find: `HN` → Replace With: `Hà Nội`

Lặp lại cho mỗi giá trị cần chuẩn hóa. Sau khi thay thế, tất cả các giá trị sẽ thống nhất thành "Hà Nội".

> **⚠️ Lưu ý:** Khi Replace Values, hãy mở rộng **Advanced Options** và tick **Match Entire Cell Contents** nếu chỉ muốn thay thế khi **toàn bộ ô** khớp. Không tick tùy chọn này, Power Query sẽ thay thế **một phần** — ví dụ, thay "HN" có thể vô tình ảnh hưởng tới giá trị "JOHN" (chứa HN).

**Bước 2: Trim và Clean**

Ngoài biến thể tên gọi, dữ liệu text thường có **khoảng trắng thừa** ở đầu hoặc cuối chuỗi. Ví dụ: `" Hà Nội "` (có space ở đầu và cuối) sẽ bị coi là khác với `"Hà Nội"`. Để xử lý:

- Chọn cột City → vào tab **Transform → Format → Trim** — xóa khoảng trắng đầu/cuối
- Khi cần, dùng **Clean** — xóa các ký tự ẩn không in được (non-printable characters)

> **💡 Mẹo nâng cao:** Hàm `Text.Trim` trong M không chỉ xóa khoảng trắng — có thể truyền thêm danh sách ký tự cần xóa làm đối số thứ hai. Ví dụ: `Text.Trim(_, {" ", "#(tab)", "#(cr)", "#(lf)"})` sẽ xóa cả tab, carriage return, line feed. Hoặc `Text.Trim(_, {".", ","})` để xóa dấu chấm/phẩy nối đuôi.

**Bước 3: Thống nhất kiểu chữ**

Nếu dữ liệu có lẫn chữ hoa/thường ("hà nội" vs "Hà Nội"), chúng ta có thể dùng:

- **Capitalize Each Word:** Viết hoa chữ cái đầu mỗi từ → "hà nội" thành "Hà Nội"
- **UPPERCASE / lowercase:** Chuyển toàn bộ thành chữ hoa hoặc thường

Đường dẫn: chọn cột → tab **Transform → Format** → chọn kiểu chữ mong muốn.

> **⚠️ Lưu ý: Power Query phân biệt hoa/thường (case-sensitive)**
>
> Theo cuốn *Collect, Combine, and Transform Data Using Power Query* (Microsoft Press): Power Query **luôn phân biệt chữ hoa/chữ thường**, trong khi Data Model của Power BI thì không. Nếu cột key có giá trị `"Stock_1"` và `"STOCK_1"`, Power Query coi đây là **2 giá trị khác nhau**, nhưng Data Model coi là **trùng** — dẫn đến lỗi khi load dữ liệu. Vì vậy, luôn chuẩn hóa case (Lowercase/Uppercase) **trước** khi Remove Duplicates hoặc tạo Relationship.

> **💡 Mẹo: Lọc không phân biệt hoa/thường**
>
> Mặc định, khi dùng Text Filters → Contains để lọc "Mountain", Power Query sẽ **bỏ qua** các giá trị ghi là "mountain" (chữ thường). Để lọc không phân biệt hoa/thường, sửa công thức M trong Formula Bar — thêm `Comparer.OrdinalIgnoreCase` làm tham số thứ ba cho hàm `Text.Contains`:
>
> ```m
> // Trước: phân biệt hoa/thường
> each Text.Contains([Product], "Mountain")
> // Sau: không phân biệt hoa/thường
> each Text.Contains([Product], "Mountain", Comparer.OrdinalIgnoreCase)
> ```

![Hình 3: Before/After chuẩn hóa text — cột City từ nhiều cách ghi khác nhau thành giá trị thống nhất](images/text_standardization_before_after.png)

*Hình 3: Cột City trước và sau khi chuẩn hóa — tất cả các biến thể đều thống nhất thành "Hà Nội".*

> **⚠️ Lưu ý:** Với dữ liệu lớn, Replace Values từng cái sẽ mất thời gian. Có thể dùng **Merge Queries** để chuẩn hóa hàng loạt — sẽ học ở bài nâng cao.

### II.C. Quản lý Rows và Columns

Dữ liệu import thường chứa những dòng và cột không cần thiết cho phân tích. Power Query cung cấp nhiều công cụ để dọn dẹp chúng.

**Xóa dòng thừa (Remove Rows)**

Trong tab **Home**, nhóm **Reduce Rows** có các tùy chọn:

- **Remove Top Rows:** Xóa N dòng đầu tiên — hữu ích khi file Excel có tiêu đề phụ hoặc ghi chú ở trên cùng mà không phải header thật.
- **Remove Bottom Rows:** Xóa N dòng cuối — khi file có dòng tổng cộng hoặc ghi chú ở cuối.
- **Remove Blank Rows:** Xóa tất cả các dòng trống — dòng mà toàn bộ các cột đều rỗng.
- **Remove Duplicates:** Xóa các dòng trùng lặp. Mặc định, Power BI so sánh **toàn bộ các cột** — hai dòng phải giống hệt nhau mới bị coi là trùng. Nếu muốn xóa trùng theo **1 cột cụ thể** (VD: chỉ theo CustomerID), hãy chọn riêng cột đó trước khi bấm Remove Duplicates. Power BI giữ lại dòng **xuất hiện đầu tiên** và xóa các dòng trùng sau đó.
- **Remove Errors:** Xóa các dòng có giá trị lỗi (Error).

**Xóa/giữ cột (Remove/Keep Columns)**

Không phải cột nào cũng cần thiết cho phân tích. Ví dụ, cột "Ghi chú nội bộ" hay "Mã nhân viên nhập liệu" thường không cần trong report. Có 2 cách tiếp cận:

- **Remove Columns:** Chọn các cột muốn xóa → chuột phải → Remove Columns. Cách này phù hợp khi chỉ cần bỏ vài cột.
- **Choose Columns:** Vào Home → Choose Columns → tick chọn các cột muốn **giữ lại**. Cách này phù hợp hơn khi muốn giữ ít cột và bỏ nhiều cột.

Khi xóa hoặc giữ cột, cần lưu ý một số cạm bẫy ẩn mà nhiều người mới hay gặp:

> **⚠️ Lưu ý: Remove Columns có rủi ro ẩn**
>
> Theo cuốn *Collect, Combine, and Transform Data Using Power Query*: mỗi lần dùng Remove Columns, Power Query **hardcode tên cột** vào công thức M. Nếu sau này nguồn dữ liệu **xóa hoặc đổi tên** cột đó, query sẽ **fail khi refresh** — vì Power Query không tìm thấy cột để xóa nữa. **Choose Columns an toàn hơn**: nó chỉ giữ các cột được chọn, tự động bỏ qua cột mới hoặc cột bị xóa từ nguồn.

**Promote Headers (Đưa dòng đầu thành tiêu đề)**

Đôi khi Power BI không nhận đúng dòng đầu tiên là header. Dữ liệu sẽ có header tự động như "Column1", "Column2"... Để sửa: vào **Home → Use First Row as Headers**. Power Query sẽ lấy giá trị dòng đầu tiên đặt làm tên cột.

**Split Column và Merge Columns**

Đôi khi cần **tách** hoặc **gộp** cột để phù hợp phân tích:

- **Split Column:** Tách 1 cột thành nhiều cột dựa trên ký tự phân cách. Ví dụ: cột "Họ và Tên" chứa "Nguyễn Văn A" → tách thành cột "Họ" = "Nguyễn" và cột "Tên" = "Văn A". Đường dẫn: chọn cột → tab **Home → Split Column → By Delimiter** → chọn ký tự phân cách (dấu cách, dấu phẩy...).
- **Merge Columns:** Gộp nhiều cột thành 1 cột. Ví dụ: gộp cột "Mã vùng" + "Số điện thoại" thành cột "SĐT đầy đủ". Đường dẫn: chọn nhiều cột (giữ Ctrl) → tab **Transform → Merge Columns** → chọn separator.

Hai thao tác này rất phổ biến khi xử lý dữ liệu từ nhiều nguồn khác nhau. Tuy nhiên, cả Split Column và kéo thả cột đều có những cạm bẫy cần biết:

> **⚠️ Lưu ý: Cạm bẫy Split Column — chọn Rows thay vì Columns**
>
> Theo cuốn *Collect, Combine, and Transform Data Using Power Query*: khi tách cột chứa nhiều giá trị phân cách bằng dấu phẩy (VD: "Red, Blue, Yellow"), tùy chọn mặc định **Split into Columns** sẽ **hardcode số cột** dựa trên dữ liệu hiện tại. Nếu dữ liệu tương lai có nhiều giá trị hơn (VD: "Red, Blue, Yellow, Black, White"), các giá trị vượt quá sẽ **biến mất** — mất dữ liệu mà không báo lỗi!
>
> **Cách an toàn:** Trong hộp thoại Split Column by Delimiter, mở **Advanced Options** → chọn **Split into Rows** thay vì Columns. Cách này tạo thêm dòng cho mỗi giá trị thay vì thêm cột, không bị giới hạn số lượng.

> **⚠️ Lưu ý: Cạm bẫy kéo thả cột (Column Reordering)**
>
> Khi kéo thả cột để sắp xếp lại vị trí, Power Query sinh ra hàm `Table.ReorderColumns` và **hardcode tên tất cả các cột** trong bảng. Nếu bất kỳ cột nào bị đổi tên hoặc xóa từ nguồn, query sẽ lỗi khi refresh. **Giải pháp:** Hạn chế sắp xếp lại cột, hoặc nếu thật sự cần thì sửa mã M sử dụng `List.InsertRange` kết hợp `Table.ColumnNames` để chỉ tham chiếu các cột cần di chuyển.

> **💡 Khái niệm: Append Queries vs Merge Queries**
>
> Hai phép toán cốt lõi để kết hợp dữ liệu trong Power Query:
> - **Append Queries:** Xếp chồng dữ liệu **theo chiều dọc** (thêm dòng). VD: gộp báo cáo Quý 1 và Quý 2 thành 1 bảng. Nên dùng **Append Queries as New** để tạo query mới, giữ nguyên các query gốc.
> - **Merge Queries:** Nối dữ liệu **theo chiều ngang** (thêm cột) dựa trên cột key khớp. Tương tự VLOOKUP trong Excel nhưng mạnh hơn nhiều — hỗ trợ nhiều loại Join (Left Outer, Inner, Right Anti...).
>
> Đây là chủ đề nâng cao, sẽ học chi tiết ở các bài sau.

### II.D. Sửa Data Types — "Vấn đề nhỏ, hậu quả lớn"

Mỗi cột trong Power BI đều có một **data type** (kiểu dữ liệu) xác định cách Power BI hiểu và xử lý giá trị trong cột đó. Sai data type là một trong những lỗi phổ biến nhất và gây hậu quả nghiêm trọng nhất.

**Tại sao data type quan trọng?**

Hãy xem ví dụ: cột `Amount` (số tiền bán hàng) bị nhận thành kiểu **Text** thay vì **Number**. Khi đó:
- Không thể tạo measure SUM, AVERAGE trên cột này
- Sắp xếp (sort) sẽ theo thứ tự bảng chữ cái thay vì giá trị số: "9" sẽ đứng sau "80" vì "9" > "8" theo alphabet
- Biểu đồ Bar Chart không thể dùng cột này làm trục giá trị

**Các data types thường gặp trong Power BI:**

| Data Type | Icon | Khi nào dùng | Ví dụ |
|:----------|:----:|:-------------|:------|
| **Whole Number** | 123 | Số nguyên, không phần thập phân | OrderID, Quantity |
| **Decimal Number** | 1.2 | Số thực, có phần thập phân | UnitPrice, Discount |
| **Currency** | $ | Giá trị tiền tệ — tự động 4 chữ số thập phân | Amount, Revenue |
| **Percentage** | % | Giá trị phần trăm | DiscountRate, GrowthRate |
| **Date** | 📅 | Ngày (không có giờ) | OrderDate, ShipDate |
| **Date/Time** | 📅⏰ | Ngày + giờ | CreatedAt, LoginTime |
| **Text** | ABC | Chuỗi ký tự | ProductName, City |
| **True/False** | ✓/✗ | Giá trị logic | IsActive, HasDiscount |

**Cách sửa data type trong Power Query:**

Có 2 cách thông dụng:

1. **Click icon trên header cột:** Mỗi cột có một icon nhỏ bên cạnh tên cột (ABC cho text, 123 cho number...). Click vào icon → chọn data type phù hợp.
2. **Dùng Transform tab:** Chọn cột → tab **Transform → Data Type** → chọn kiểu mong muốn.

Ví dụ với dataset Sales: cột `Amount` đang là Text → click icon → chọn **Currency**. Cột `OrderDate` đang là Text → chọn **Date**.

![Hình 4: Đổi data type bằng cách click icon trên header cột](images/change_data_type.png)

*Hình 4: Click icon bên trái tên cột để thay đổi data type — ở đây đổi Amount từ Text sang Currency.*

> **📖 Khái niệm: Currency vs Decimal Number**
>
> Cả hai đều lưu số có phần thập phân, nhưng **Currency** luôn giữ đúng **4 chữ số thập phân** với độ chính xác cao (fixed decimal). Khi làm việc với tiền tệ, luôn dùng Currency thay vì Decimal để tránh sai số làm tròn. Ví dụ: `100.1 × 3 = 300.3` (Currency) vs `300.30000000000004` (floating point).

> **⚠️ Lưu ý: Cạm bẫy "Changed Type" tự động**
>
> Khi import dữ liệu, Power Query **tự động thêm một step "Changed Type"** vào Applied Steps — step này hardcode **toàn bộ tên cột** vào công thức M. Nếu nguồn dữ liệu đổi tên hoặc xóa bất kỳ cột nào, query sẽ **fail khi refresh**. Đây là nguyên nhân #1 gây lỗi refresh theo cuốn *Collect, Combine, and Transform Data Using Power Query*.
>
> **Cách xử lý:** Xóa step Changed Type tự động → chỉ đổi data type **thủ công** cho những cột cần thiết → và đổi **càng muộn càng tốt** ("Better late than never" — Muộn còn hơn không). Đổi type muộn giúp: (1) giảm lỗi nếu cột bị xóa trước đó, (2) cải thiện performance vì Power Query chỉ convert type cho các dòng còn lại sau filter.
>
> **Tắt hẳn auto-detect:** Vào **File → Options and Settings → Options** (trong Power BI Desktop) hoặc **Data → Get Data → Query Options** (trong Excel) → chọn **Current File** (hoặc Current Workbook) → bỏ tick **"Automatically Detect Column Types and Headers for Unstructured Sources"**. Từ giờ, Power Query sẽ không tự sinh step Changed Type nữa.

> **⚠️ Lưu ý: Locale khác nhau có thể gây lỗi Date**
>
> Khi đổi cột Text sang Date, Power Query dùng **locale** mặc định để hiểu định dạng. Nơi dùng "MM/DD/YYYY" (Mỹ) sẽ khác "DD/MM/YYYY" (Anh). Nếu dữ liệu theo locale khác với cài đặt máy, cần **chỉ định locale rõ ràng** khi đổi type: sửa công thức M từ `type date` thành `type date using Culture.Current` hoặc locale cụ thể (VD: `"en-GB"`).

> **💡 Mẹo: Replace Errors khi đổi data type**
>
> Khi đổi cột từ Text sang Number mà có giá trị không chuyển được (VD: chữ "N/A"), Power Query tạo **Error**. Để xử lý: chọn cột → tab **Transform → Replace Values → Replace Errors** → nhập `null`. Các ô lỗi sẽ thay bằng giá trị rỗng, giúp quá trình tính toán không bị gán đoạn.

Sau khi hoàn tất tất cả các bước cleaning, nhấn **Home → Close & Apply** để đưa dữ liệu đã làm sạch trở lại Power BI Desktop. Các bước transform sẽ được lưu lại và **tự động chạy lại** mỗi khi chúng ta refresh data.

Đây chính là sức mạnh cốt lõi của Power Query: **tự động hóa quy trình chuẩn bị dữ liệu**. Theo cuốn *Collect, Combine, and Transform Data Using Power Query* (Microsoft Press), đây là **cốt lõi của tự động hóa** — thay vì phải dọn dẹp dữ liệu bằng tay mỗi lần nhận file mới, chỉ cần thiết lập 1 lần trong Power Query, sau đó mọi lần refresh đều tự động áp dụng đúng các bước đã cấu hình.

### II.E. Bẫy lọc "nguy hiểm" — Dangerous Filtering

Khi dùng bộ lọc trong Power Query, nhiều bạn hay click vào filter control rồi **bỏ tick** giá trị muốn loại. Cách này tiện nhưng có thể gây ra lỗi nghiêm trọng mà không dễ phát hiện. Ví dụ tổng quát dưới đây minh họa cho bất kỳ cột dạng text nào (không riêng dataset mẫu).

**Vấn đề:** Khi số giá trị được chọn bằng hoặc ít hơn số giá trị bị bỏ chọn, Power Query tạo **điều kiện dương** (positive condition) — liệt kê cụ thể các giá trị được giữ lại. Ví dụ, bỏ tick "Đen" trong danh sách 6 màu, Power Query có thể tạo:

```m
// ❌ Nguy hiểm: chỉ giữ 5 giá trị cụ thể
= Table.SelectRows(... each [Color] = "Xanh" or [Color] = "Đỏ" or ...)
```

Nếu tương lai dữ liệu có thêm màu "Vàng" hoặc "Tím", những màu mới này **tự động bị lọc ra** vì không nằm trong danh sách!

**Cách an toàn:** Thay vì bỏ tick trong Filter pane, hãy dùng **Text Filters → Does Not Equal** → nhập giá trị muốn loại ("Đen"). Power Query sẽ tạo **điều kiện âm** (negative condition):

```m
// ✅ An toàn: loại trừ đúng giá trị không muốn
= Table.SelectRows(... each [Color] <> "Đen")
```

Giá trị mới trong tương lai sẽ **tự động được giữ lại** — đúng với ý định ban đầu.

## III. Dimensional Modeling — Star Schema

### III.A. Tại sao cần tổ chức dữ liệu?

Sau khi làm sạch, bước tiếp theo là **tổ chức** dữ liệu theo một cấu trúc hợp lý. Nhiều bạn khi mới bắt đầu thường để tất cả dữ liệu trong **một bảng duy nhất** (flat table) — tên khách hàng, tên sản phẩm, ngày mua, số tiền... tất cả gom vào một chỗ. Cách này tuy đơn giản nhưng gây ra nhiều vấn đề:

- **Dữ liệu lặp lại:** Khách hàng "Nguyễn Văn A" mua 100 đơn hàng → tên, địa chỉ, số điện thoại của anh A bị lặp 100 lần.
- **File phình to:** Dữ liệu lặp làm bảng nặng hơn nhiều lần so với cần thiết.
- **Khó bảo trì:** Nếu khách hàng đổi địa chỉ, phải sửa ở tất cả 100 dòng.
- **Hiệu năng kém:** Power BI phải xử lý nhiều dữ liệu trùng lặp, làm report chậm.
- **Tốn bộ nhớ:** Theo cuốn *Microsoft Power BI Data Analyst Certification Guide*, Power BI nén dữ liệu theo cột — cột có nhiều giá trị lặp lại sẽ được nén tốt. Nhưng flat table làm giảm hiệu quả nén, tăng kích thước model.

Giải pháp cho vấn đề này là **Star Schema** (**Lược đồ hình sao**) — cách tổ chức dữ liệu thành nhiều bảng nhỏ, mỗi bảng có một vai trò rõ ràng, liên kết với nhau qua key columns. Khi vẽ sơ đồ, cấu trúc này trông như một ngôi sao — bảng chính ở giữa, các bảng phụ bao quanh.

> **💡 Star Schema vs Snowflake Schema**
>
> Ngoài Star Schema, bạn có thể nghe đến **Snowflake Schema** — tương tự nhưng các Dimension table được **tách nhỏ thêm** (normalize). Ví dụ: thay vì Dim_Product chứa cả Category và SubCategory, sẽ tách thêm bảng Dim_Category riêng. Tuy nhiên, theo hướng dẫn của Microsoft, **Star Schema được khuyến khích hơn** cho Power BI vì đơn giản và hiệu năng tốt hơn.

### III.B. Fact Table vs Dimension Table

Star Schema gồm 2 loại bảng chính:

**Fact Table** (**Bảng dữ kiện**) là bảng trung tâm, chứa dữ liệu **giao dịch** — những sự kiện xảy ra trong hoạt động kinh doanh. Mỗi dòng trong Fact table tương ứng với **một giao dịch cụ thể**: một đơn hàng, một lần thanh toán, một lần giao hàng. Bảng này chứa chủ yếu là **số liệu** (measures) mà chúng ta muốn phân tích: số tiền, số lượng, chi phí...

**Dimension Table** (**Bảng chiều**) là các bảng xung quanh, chứa thông tin **mô tả** — trả lời các câu hỏi "ai?", "cái gì?", "ở đâu?", "khi nào?" cho mỗi giao dịch. Ví dụ: khách hàng nào mua (Dim_Customer), sản phẩm nào được bán (Dim_Product), vào ngày nào (Dim_Date).

Bảng dưới đây tóm tắt sự khác biệt:

| Đặc điểm | Fact Table | Dimension Table |
|:----------|:-----------|:----------------|
| **Chứa** | Số liệu — Quantity, Amount, UnitPrice | Mô tả — ProductName, City, MonthName |
| **Số dòng** | Rất nhiều (hàng nghìn → hàng triệu) | Ít hơn (hàng chục → hàng trăm) |
| **Số cột** | Ít cột (keys + measures) | Nhiều cột (các thông tin mô tả) |
| **Thay đổi** | Liên tục (mỗi giao dịch mới = 1 dòng mới) | Ít thay đổi (sản phẩm, khách hàng ổn định) |
| **Vai trò** | Đo lường, tổng hợp (SUM, AVG...) | Lọc, nhóm, phân loại |

> **📖 Khái niệm: Granularity (Mức chi tiết)**
>
> **Granularity** nói đến mức chi tiết mà mỗi dòng trong Fact table thể hiện. Ví dụ: mỗi dòng là **1 đơn hàng** (order-level) hay **1 sản phẩm trong đơn hàng** (line item-level)? Trong dataset mẫu, mỗi dòng trong `Fact_Sales` là một line item — tức một sản phẩm cụ thể trong một đơn hàng.
>
> Theo *PBI Data Analyst Certification Guide*: *"Remember the grain of your report — you can't report on anything lower than your grain."* Nếu Fact table lưu theo **tháng**, bạn **không thể** drill-down xuống từng **ngày**. Vì vậy, nên lưu dữ liệu ở mức chi tiết nhất có thể.

### III.C. Thiết kế Star Schema cho dataset mẫu

Áp dụng cho bộ dữ liệu bán hàng, Star Schema của chúng ta sẽ gồm **4 bảng**.

Trong thực tế, có 2 cách phổ biến để có được các bảng riêng biệt:

- **Cách 1 (khuyến khích cho người mới):** Chuẩn bị sẵn trong Excel — mỗi **sheet** là một bảng (Sheet "Fact_Sales", Sheet "Dim_Product"...) rồi import tất cả vào Power BI.
- **Cách 2 (nâng cao hơn):** Import 1 flat table, sau đó trong Power Query, dùng **Reference** (chuột phải vào query → Reference) để tạo bản phân nhánh, rồi **Choose Columns** để chỉ giữ các cột cần thiết cho mỗi bảng, và **Remove Duplicates** để đảm bảo mỗi dòng là duy nhất trong Dimension table.

> **📖 Khái niệm: Reference Query vs Duplicate Query**
>
> Theo cuốn *Collect, Combine, and Transform Data Using Power Query*: Reference tạo một query mới **phân nhánh từ kết quả cuối** của query gốc. Cách làm cụ thể:
> 1. Chuột phải query gốc → **Reference** → đặt tên (VD: "Dim_Product")
> 2. Trong query mới, dùng **Choose Columns** để chỉ giữ các cột mô tả (ProductID, ProductName, Category...)
> 3. Chọn cột key → **Remove Duplicates** → hoàn thành Dimension table
> 4. Tương tự, Reference lại lần nữa từ query gốc để tạo Fact table — chỉ giữ cột giao dịch và key
>
> Ưu điểm: chỉ **đọc file nguồn 1 lần**, tất cả các bảng đều nhánh ra từ đó — tiết kiệm thời gian refresh.
>
> **Reference vs Duplicate:** Khác với Reference, **Duplicate** tạo bản sao **độc lập hoàn toàn** — không kế thừa bất kỳ thay đổi nào từ query gốc. Dùng Duplicate khi muốn **thử nghiệm** mà không ảnh hưởng query gốc; dùng Reference khi muốn **tạo pipeline** xử lý dữ liệu từ cùng một nguồn.

Dưới đây là chi tiết từng bảng:

**Fact_Sales** (Bảng dữ kiện — ở trung tâm):

| Cột | Kiểu | Mô tả |
|:----|:-----|:------|
| OrderID | Whole Number | Mã đơn hàng |
| OrderDate | Date | Ngày đặt hàng |
| ProductID | Whole Number | Mã sản phẩm (key → Dim_Product) |
| CustomerID | Whole Number | Mã khách hàng (key → Dim_Customer) |
| Quantity | Whole Number | Số lượng mua |
| UnitPrice | Currency | Đơn giá |
| Amount | Currency | Thành tiền (= Quantity × UnitPrice) |

**Dim_Product** (Bảng chiều — Sản phẩm):

| Cột | Kiểu | Mô tả |
|:----|:-----|:------|
| ProductID | Whole Number | Mã sản phẩm (khóa chính) |
| ProductName | Text | Tên sản phẩm |
| Category | Text | Danh mục (Electronics, Clothing...) |
| SubCategory | Text | Danh mục con (Laptop, Phone...) |

**Dim_Customer** (Bảng chiều — Khách hàng):

| Cột | Kiểu | Mô tả |
|:----|:-----|:------|
| CustomerID | Whole Number | Mã khách hàng (khóa chính) |
| CustomerName | Text | Tên khách hàng |
| City | Text | Thành phố |
| Region | Text | Vùng miền (Bắc, Trung, Nam) |

**Dim_Date** (Bảng chiều — Thời gian):

| Cột | Kiểu | Mô tả |
|:----|:-----|:------|
| Date | Date | Ngày (khóa chính) |
| Year | Whole Number | Năm (2023, 2024...) |
| Quarter | Text | Quý (Q1, Q2, Q3, Q4) |
| Month | Whole Number | Tháng (1-12) |
| MonthName | Text | Tên tháng (Tháng 1, Tháng 2...) |
| DayOfWeek | Text | Thứ trong tuần |

> **💡 Mẹo:** Bảng `Dim_Date` thường không có sẵn trong file Excel gốc. Có 2 cách tạo:
> - **Trong Power Query:** New Source → Blank Query → viết M code tạo danh sách ngày.
> - **Bằng DAX (đơn giản hơn cho người mới):** Tạo bảng mới bằng công thức dưới đây.

**Bước 1:** Vào **Home → New Table**, gõ:

```dax
Dim_Date = CALENDARAUTO()
```

Power BI sẽ tự tạo bảng chứa 1 cột `Date` với danh sách ngày bao phủ toàn bộ khoảng thời gian trong dataset.

**Bước 2:** Thêm các cột mô tả bằng **Calculated Columns**. Chọn bảng `Dim_Date` → **New Column** → gõ lần lượt:

```dax
Year = YEAR(Dim_Date[Date])
```

```dax
Quarter = "Q" & QUARTER(Dim_Date[Date])
```

```dax
Month = MONTH(Dim_Date[Date])
```

```dax
MonthName = FORMAT(Dim_Date[Date], "MMMM")
```

```dax
DayOfWeek = FORMAT(Dim_Date[Date], "dddd")
```

Sau 5 lần New Column, bảng `Dim_Date` đã hoàn chỉnh với đầy đủ Year, Quarter, Month, MonthName, DayOfWeek — sẵn sàng tạo relationship với `Fact_Sales[OrderDate]`.

Khi biểu diễn trong **Model View** của Power BI, sơ đồ sẽ trông như thế này:

```
                ┌─────────────┐
                │ Dim_Product  │
                │─────────────│
                │ ProductID ◄─┤
                │ ProductName  │
                │ Category     │
                │ SubCategory  │
                └──────┬──────┘
                       │ 1
                       │
                       │ ∞
┌─────────────┐  ┌─────┴───────┐  ┌─────────────┐
│ Dim_Customer│  │ Fact_Sales   │  │  Dim_Date    │
│─────────────│  │─────────────│  │─────────────│
│CustomerID ◄─┼──┤ OrderID      ├──►  Date ◄──────│
│CustomerName │  │ OrderDate    │  │  Year        │
│ City        │  │ ProductID    │  │  Quarter     │
│ Region      │  │ CustomerID   │  │  Month       │
└─────────────┘  │ Quantity     │  │  MonthName   │
        1 ──── ∞ │ UnitPrice    │  │  DayOfWeek   │
                 │ Amount       │  └─────────────┘
                 └─────────────┘     1 ──── ∞
```

*Hình 5: Star Schema cho dataset bán hàng — Fact\_Sales ở trung tâm, 3 Dimension tables bao quanh. Mũi tên chỉ hướng quan hệ 1(Dim) → ∞(Fact).*

Trong sơ đồ này, `Fact_Sales` nằm ở trung tâm và kết nối với 3 bảng Dimension qua các key columns: `ProductID`, `CustomerID`, và `OrderDate`. Mỗi Dimension table chứa **1 dòng duy nhất** cho mỗi giá trị key (1 ProductID = 1 sản phẩm), trong khi Fact table có thể có **nhiều dòng** cùng ProductID (nhiều đơn hàng chứa cùng 1 sản phẩm).

> **💡 Mẹo: Ẩn key columns trong Fact table**
>
> Sau khi tạo relationships, nên **ẩn các cột key** (ProductID, CustomerID) trong `Fact_Sales` khỏi Report View. Cách làm: chuột phải cột → **Hide in report view**. Lý do: người dùng report nên lọc bằng tên mô tả (ProductName, CustomerName) từ Dimension table, không phải bằng mã số. Ẩn key giúp report **gọn gàng hơn** và tránh nhầm lẫn.

## IV. Establishing Data Relationships

### IV.A. Relationship là gì?

Sau khi đã có các bảng Fact và Dimension, chúng ta cần nói cho Power BI biết chúng **liên quan đến nhau như thế nào**. Đây chính là bước tạo **Relationships** (quan hệ) giữa các bảng.

Mỗi relationship kết nối 2 bảng qua một **key column** chung. Ví dụ: cột `ProductID` trong `Fact_Sales` liên kết với cột `ProductID` trong `Dim_Product`. Nhờ quan hệ này, khi chúng ta lọc theo Category = "Electronics" trong `Dim_Product`, Power BI sẽ tự động chỉ hiển thị các đơn hàng liên quan trong `Fact_Sales`.

Mỗi relationship có 2 thuộc tính quan trọng:

**Cardinality** — xác định mỗi dòng bên này liên kết với bao nhiêu dòng bên kia:

| Kiểu | Ý nghĩa | Ví dụ |
|:-----|:---------|:------|
| **One-to-Many (1:∞)** | 1 dòng bên Dim → nhiều dòng bên Fact | 1 sản phẩm → nhiều đơn hàng |
| **One-to-One (1:1)** | 1 dòng ↔ 1 dòng | Ít gặp trong thực tế |
| **Many-to-Many (∞:∞)** | Nhiều ↔ nhiều | Cần cẩn thận, nên tránh nếu có thể |

Trong Star Schema, hầu hết mọi relationship đều là **One-to-Many**: 1 bên Dimension (one) → nhiều bên Fact (many). Đây là kiểu quan hệ "lý tưởng" trong Power BI.

**Cross-filter Direction** (Hướng lọc chéo) — xác định bộ lọc truyền theo hướng nào:

- **Single (Một chiều):** Bộ lọc chỉ truyền từ Dimension → Fact (bên "one" lọc bên "many"). Đây là mặc định và **nên giữ nguyên** trong hầu hết trường hợp.
- **Both (Hai chiều):** Bộ lọc truyền cả 2 hướng — Dimension lọc Fact **và** Fact cũng lọc ngược lại Dimension. Chỉ dùng trong trường hợp đặc biệt.

> **⚠️ Lưu ý: Cẩn thận với Both direction**
>
> Theo *PBI Data Analyst Certification Guide*: đặt tất cả relationships sang Both có thể gây **giảm hiệu năng**, tạo **sự mơ hồ** trong model, và thậm chí gây **circular dependency** (phụ thuộc vòng tròn) — khiến Power BI báo lỗi. Chỉ dùng Both khi thực sự cần thiết, ví dụ khi muốn biết "sản phẩm nào đã bán ở vùng nào" (cần filter từ Region → Sales → Product).

> **📖 Khái niệm: Filter Propagation (Lan truyền bộ lọc)**
>
> Khi người dùng chọn một Slicer (ví dụ: Region = "Bắc"), bộ lọc sẽ **truyền** từ `Dim_Customer` sang `Fact_Sales` qua relationship. Kết quả: chỉ có các giao dịch của khách hàng miền Bắc được hiển thị trong biểu đồ. Đây là cơ chế cốt lõi giúp các bảng "nói chuyện" với nhau.

### IV.B. Tạo Relationships trong Power BI

Power BI cung cấp 3 cách để tạo relationships. Chuyển sang **Model View** bằng cách click icon thứ 3 ở thanh bên trái (hoặc View → Model View).

**Cách 1: Autodetect**

Khi chúng ta import nhiều bảng cùng lúc, Power BI sẽ **tự động** tìm các cột có tên giống nhau và tạo relationship. Ví dụ: nếu cả `Fact_Sales` và `Dim_Product` đều có cột `ProductID`, Power BI sẽ tự tạo relationship giữa chúng.

Tuy nhiên, autodetect không phải lúc nào cũng chính xác. Luôn kiểm tra lại trong Model View. Nếu muốn chạy lại autodetect: vào **Home → Manage Relationships → Autodetect**.

**Cách 2: Drag-and-Drop trong Model View**

Đây là cách **trực quan nhất** và được khuyến khích:

1. Mở **Model View** — các bảng hiển thị dưới dạng các hộp chứa tên cột.
2. Click vào cột `ProductID` trong bảng `Fact_Sales`.
3. **Kéo** (drag) sang cột `ProductID` trong bảng `Dim_Product`.
4. Thả chuột — Power BI tự tạo relationship với đường kẻ nối 2 bảng.

Lặp lại cho các cặp:
- `Fact_Sales[CustomerID]` ↔ `Dim_Customer[CustomerID]`
- `Fact_Sales[OrderDate]` ↔ `Dim_Date[Date]`

![Hình 6: Tạo relationship bằng drag-and-drop trong Model View](images/create_relationship_drag_drop.png)

*Hình 6: Kéo cột ProductID từ Fact\_Sales sang Dim\_Product để tạo relationship. Đường kẻ nối xuất hiện khi thả chuột.*

**Cách 3: Manage Relationships Dialog**

Nếu muốn kiểm soát chi tiết hơn:

1. Vào **Home → Manage Relationships → New...**
2. Chọn bảng thứ nhất: `Fact_Sales` → chọn cột `ProductID`
3. Chọn bảng thứ hai: `Dim_Product` → chọn cột `ProductID`
4. Power BI tự nhận Cardinality (Many→One) và Cross-filter (Single)
5. Tick "Make this relationship active" → OK

Sau khi tạo đủ relationships, Model View sẽ hiển thị các bảng kết nối với nhau bằng đường kẻ — giống hệt sơ đồ Star Schema mà chúng ta đã thiết kế.

![Hình 7: Model View sau khi tạo đủ relationships — sơ đồ Star Schema hoàn chỉnh](images/model_view_complete.png)

*Hình 7: Model View hoàn chỉnh — Fact\_Sales kết nối với 3 Dimension tables. Dấu "1" và "∞" trên đường kẻ cho biết kiểu quan hệ.*

> **💡 Mẹo:** Để kiểm tra relationship hoạt động đúng, hãy chuyển về Report View, tạo nhanh một **Table visual**: kéo `ProductName` từ `Dim_Product` và `Amount` từ `Fact_Sales` vào cùng một bảng. Nếu dữ liệu hiển thị chính xác (mỗi sản phẩm kèm tổng tiền), relationship đang hoạt động tốt!

### IV.C. Active vs Inactive Relationships

Hai bảng có thể có **nhiều relationship**, nhưng chỉ **1 relationship được active** tại một thời điểm. Relationship active hiển thị bằng **đường liền** trong Model View, còn inactive hiển thị bằng **đường đứt**.

Một tình huống phổ biến: **giả sử** bảng `Fact_Sales` có thêm cột `ShipDate` (ngày giao hàng) bên cạnh `OrderDate` (ngày đặt hàng). Cả hai đều cần liên kết với `Dim_Date`, nhưng chỉ 1 relationship có thể active. Thông thường, `OrderDate` sẽ là active (đường liền), còn `ShipDate` là inactive (đường đứt).

Khi muốn tính theo `ShipDate`, chúng ta dùng hàm **USERELATIONSHIP** trong DAX:

```dax
Total Shipped = 
    CALCULATE(
        SUM(Fact_Sales[Amount]),
        USERELATIONSHIP(Dim_Date[Date], Fact_Sales[ShipDate])
    )
```

Measure trên "đánh thức" inactive relationship, cho phép `Dim_Date` lọc `Fact_Sales` theo `ShipDate` thay vì `OrderDate`. Đây chính là kỹ thuật **Role-playing Dimension** (Bảng chiều đa vai trò) — một Dimension table "đóng nhiều vai" khác nhau.

### IV.D. Xử lý Many-to-Many

Khi gặp relationship Many-to-Many (∞:∞), theo *PBI Data Analyst Certification Guide*, cách tốt nhất là tạo một **Bridge table** (bảng cầu nối) chứa các giá trị duy nhất, rồi tạo 2 relationship One-to-Many thay vì 1 relationship Many-to-Many.

Ví dụ: nếu bảng Manager và bảng Sales đều có cột Region (nhiều manager quản lý 1 region, nhiều đơn hàng thuộc 1 region), hãy tạo bảng Region riêng chứa danh sách region duy nhất, rồi liên kết:
- Region → Sales: One-to-Many
- Region → Manager: One-to-Many

Cách này giải quyết vấn đề performance và tránh kết quả sai lệch.

## V. Introduction to DAX

### V.A. DAX là gì?

**DAX** (**Data Analysis Expressions** — Biểu thức phân tích dữ liệu) là ngôn ngữ công thức trong Power BI, dùng để tạo các phép tính tùy chỉnh. Nếu bạn đã quen với Excel, DAX sẽ khá thân thuộc — nhiều hàm có tên giống nhau (SUM, AVERAGE, IF...). Nhưng DAX mạnh hơn Excel ở một điểm quan trọng: nó hiểu **Filter Context** (ngữ cảnh lọc), nghĩa là cùng một công thức có thể cho ra kết quả khác nhau tùy vào bộ lọc đang áp dụng trong report.

Trong DAX, có 2 loại phép tính chính:

| | **Measure** | **Calculated Column** |
|:--|:-----------|:---------------------|
| **Tính khi nào** | Khi visual render (động) | Khi refresh data (tĩnh) |
| **Lưu trong model** | Không (tính "trên bay") | Có (chiếm bộ nhớ) |
| **Thay đổi theo filter** | ✅ Có — giá trị thay đổi khi lọc | ❌ Không — giá trị cố định |
| **Khi nào dùng** | Tổng hợp: SUM, AVG, COUNT... | Tính toán row-level: phân loại, ghép text |
| **Ví dụ** | `Total Sales = SUM(Fact_Sales[Amount])` | `Category Label = IF(Fact_Sales[Amount] > 1000000, "High", "Low")` |

Theo *PBI Data Analyst Certification Guide*, đa số trường hợp nên **ưu tiên Measures hơn Calculated Columns**. Lý do: Calculated Columns chiếm bộ nhớ trong model (mỗi giá trị được lưu vĩnh viễn), còn Measures chỉ tính khi cần. Chỉ dùng Calculated Column khi kết quả **không thay đổi theo filter** — ví dụ, phân loại sản phẩm thành nhóm giá.

Trong bài này, chúng ta sẽ tập trung vào **Measures** — vì đây là thứ bạn dùng nhiều nhất khi xây dựng dashboard.

### V.B. Tạo Measure đầu tiên — Total Sales

Bắt đầu với measure đơn giản nhất: tính **Total Sales** (tổng doanh thu) bằng hàm SUM.

**Bước 1: Tạo New Measure**

Trong Report View hoặc Data View, chọn bảng `Fact_Sales` ở panel Fields (bên phải). Sau đó chọn **Home → New Measure** (hoặc chuột phải vào tên bảng → New Measure). Thanh formula bar sẽ xuất hiện ở phía trên.

**Bước 2: Viết công thức DAX**

Gõ vào formula bar:

```dax
Total Sales = SUM(Fact_Sales[Amount])
```

Giải thích:
- `Total Sales` — tên measure. Nên đặt tên rõ ràng, có nghĩa.
- `=` — dấu bằng bắt đầu công thức.
- `SUM(...)` — hàm DAX tính tổng tất cả giá trị trong cột.
- `Fact_Sales[Amount]` — tham chiếu đến cột `Amount` trong bảng `Fact_Sales`. Cú pháp DAX luôn là `TenBang[TenCot]`.

Nhấn **Enter** để xác nhận. Measure `Total Sales` sẽ xuất hiện trong bảng `Fact_Sales` với icon máy tính (🖩), khác với các cột thường.

**Bước 3: Dùng Measure trong visual**

Kéo `Total Sales` vào một **Card visual** để hiển thị tổng doanh thu. Card sẽ hiển thị tổng toàn bộ Amount trong dataset.

Giờ là phần thú vị: kéo thêm một **Slicer** với `Dim_Customer[Region]` lên report. Khi chúng ta chọn Region = "Bắc", giá trị Total Sales trong Card **tự động thay đổi** — chỉ tính tổng cho các khách hàng miền Bắc!

![Hình 8: Measure Total Sales trong Card visual — giá trị thay đổi khi lọc theo Region](images/total_sales_card_slicer.png)

*Hình 8: Total Sales hiển thị trong Card. Khi chọn Region = "Bắc" trên Slicer, giá trị tự động cập nhật. Đây chính là Filter Context đang hoạt động.*

> **📖 Khái niệm: Filter Context (Ngữ cảnh lọc)**
>
> **Filter Context** là tập hợp tất cả các bộ lọc đang tác động lên một measure tại thời điểm tính toán. Bộ lọc có thể đến từ Slicer, Row/Column trong visual, hoặc Page/Report level filter. Mỗi "ô" trong table visual có filter context riêng. Ví dụ: ô "Total Sales cho sản phẩm Laptop, năm 2024" có filter context = (Product = Laptop) AND (Year = 2024).

**Ví dụ thực tế: Total Sales trong Table visual**

Để thấy rõ hơn sức mạnh của measure, hãy tạo một **Table visual** và kéo:
- `Dim_Product[Category]` vào cột đầu tiên
- `Total Sales` vào cột thứ hai

Kết quả: Power BI tự động **chia nhỏ** (breakdown) Total Sales theo từng Category. Cùng một measure `SUM(Fact_Sales[Amount])`, nhưng kết quả khác nhau cho mỗi dòng — vì filter context của mỗi dòng khác nhau!

| Category | Total Sales |
|:---------|:-----------|
| Electronics | 450,000,000 ₫ |
| Clothing | 120,000,000 ₫ |
| Food | 80,000,000 ₫ |
| **Total** | **650,000,000 ₫** |

*Bảng 1: Total Sales tự động breakdown theo Category nhờ filter context.*

### V.C. Các hàm DAX cơ bản

Ngoài SUM, DAX còn nhiều hàm tổng hợp (**aggregation functions**) cơ bản mà chúng ta nên biết. Bảng dưới đây tóm tắt các hàm thường dùng nhất:

| Hàm | Cú pháp | Kết quả | Ví dụ |
|:----|:--------|:--------|:------|
| **SUM** | `SUM(Table[Column])` | Tổng tất cả giá trị | `Total Sales = SUM(Fact_Sales[Amount])` |
| **AVERAGE** | `AVERAGE(Table[Column])` | Giá trị trung bình | `Avg Price = AVERAGE(Fact_Sales[UnitPrice])` |
| **COUNT** | `COUNT(Table[Column])` | Đếm giá trị non-blank | `Price Count = COUNT(Fact_Sales[UnitPrice])` |
| **COUNTROWS** | `COUNTROWS(Table)` | Đếm tổng số dòng | `Order Lines = COUNTROWS(Fact_Sales)` |
| **MIN** | `MIN(Table[Column])` | Giá trị nhỏ nhất | `Min Price = MIN(Fact_Sales[UnitPrice])` |
| **MAX** | `MAX(Table[Column])` | Giá trị lớn nhất | `Max Price = MAX(Fact_Sales[UnitPrice])` |
| **DISTINCTCOUNT** | `DISTINCTCOUNT(Table[Column])` | Đếm giá trị không trùng | `Unique Customers = DISTINCTCOUNT(Fact_Sales[CustomerID])` |

Mỗi hàm đều tuân theo cú pháp `TenMeasure = HAM(TenBang[TenCot])`.

> **💡 Mẹo: COUNT vs COUNTROWS**
>
> Hai hàm này dễ nhầm lẫn nhưng khá khác nhau:
> - **COUNT(Fact_Sales[Amount])** — đếm số giá trị **non-blank** trong cột Amount. Nếu có dòng mà Amount bị trống, dòng đó không được tính.
> - **COUNTROWS(Fact_Sales)** — đếm **tổng số dòng** trong bảng, bất kể giá trị cột nào trống hay không. Đây thường là lựa chọn chính xác hơn khi muốn đếm "số đơn hàng".

**Ví dụ tạo thêm measures:**

Sau khi đã tạo `Total Sales`, chúng ta có thể nhanh chóng tạo thêm vài measure hữu ích:

```dax
Total Quantity = SUM(Fact_Sales[Quantity])
```

```dax
Avg Order Value = AVERAGE(Fact_Sales[Amount])
```

```dax
Number of Orders = COUNTROWS(Fact_Sales)
```

```dax
Unique Customers = DISTINCTCOUNT(Fact_Sales[CustomerID])
```

Mỗi measure trên đều hoạt động với filter context — giá trị tự động thay đổi khi chúng ta lọc theo sản phẩm, khu vực, thời gian...

### V.D. Bước tiếp theo: CALCULATE — "Chìa khóa vạn năng" của DAX

Khi đã quen với các hàm cơ bản (SUM, AVERAGE, COUNT...), bước tiếp theo trong hành trình DAX là hàm **CALCULATE** — được xem là hàm quan trọng nhất và mạnh nhất trong DAX. Theo cuốn *PBI Data Analyst Certification Guide* và *DAX Cookbook*: CALCULATE cho phép bạn **thêm, ghi đè, hoặc thay đổi filter context** trước khi tính toán.

Cú pháp:

```dax
CALCULATE(<biểu thức measure>, <bộ lọc 1>, <bộ lọc 2>, ...)
```

Tất cả các bộ lọc bên trong CALCULATE hoạt động như **AND** — một dòng phải khớp **tất cả** bộ lọc mới được tính vào kết quả.

Ví dụ: muốn tính Total Sales **chỉ cho năm 2024**, bất kể người dùng đang lọc gì trên report:

```dax
Sales 2024 = CALCULATE(SUM(Fact_Sales[Amount]), Dim_Date[Year] = 2024)
```

Hoặc tính doanh thu **chỉ cho khu vực Bắc**:

```dax
Sales North = CALCULATE(
    SUM(Fact_Sales[Amount]),
    Dim_Customer[Region] = "Bắc"
)
```

### V.E. Biến VAR — Viết DAX sạch và hiệu quả hơn

Khi công thức DAX trở nên phức tạp, chúng ta nên dùng **VAR** (variable) để chia nhỏ thành các bước logic. VAR giúp:

- **Dễ đọc hơn:** Mỗi bước có tên rõ ràng
- **Hiệu năng tốt hơn:** Giá trị của VAR chỉ tính **1 lần**, dù được dùng nhiều chỗ trong RETURN
- **Dễ debug:** Có thể thay đổi RETURN để kiểm tra từng biến trung gian

```dax
Avg Revenue Per Unit = 
    VAR TotalRevenue = SUM(Fact_Sales[Amount])
    VAR TotalQty = SUM(Fact_Sales[Quantity])
    RETURN
        DIVIDE(TotalRevenue, TotalQty, 0)
```

Công thức trên tính **doanh thu trung bình trên mỗi sản phẩm**: tổng Amount chia cho tổng Quantity. Hàm `DIVIDE` được dùng thay vì `/` để tránh lỗi chia cho 0 (tham số thứ 3 là giá trị trả về khi mẫu bằng 0).

> **💡 Mẹo viết DAX sạch** *(từ DAX Cookbook — Greg Deckler)*:
> - Dùng **Alt+Enter** hoặc **Shift+Enter** để xuống dòng, **Tab** để thụt lề
> - Luôn đặt tên bảng trong **dấu nháy đơn**: `'Fact_Sales'[Amount]`
> - Dùng comment `//` hoặc `/* ... */` để ghi chú mục đích công thức
> - Dùng `VAR` để tránh tính cùng một biểu thức nhiều lần

### V.F. Iterator Functions — Hàm lặp SUMX

Các hàm SUM, AVERAGE, COUNT chỉ nhận **1 cột** làm đầu vào. Nhưng nếu cần tính **Quantity × UnitPrice** cho từng dòng rồi cộng tổng, SUM không làm được — vì `SUM(Quantity) × SUM(UnitPrice)` cho kết quả sai!

Ví dụ cụ thể với 2 đơn hàng: (Qty=3, UnitPrice=100.000) và (Qty=2, UnitPrice=200.000):
- `SUM(Qty) × SUM(UnitPrice)` = 5 × 300.000 = **1.500.000** ❌
- Đúng phải là: 3×100.000 + 2×200.000 = 300.000 + 400.000 = **700.000** ✅

Sai gấp đôi! Đây là lý do cần dùng hàm lặp.

Đây là lúc dùng **hàm lặp (iterator/X-functions)**. Hàm phổ biến nhất là **SUMX**:

```dax
Gross Revenue = SUMX(Fact_Sales, Fact_Sales[Quantity] * Fact_Sales[UnitPrice])
```

Cách hoạt động:
1. SUMX duyệt qua **từng dòng** trong bảng `Fact_Sales`
2. Tại mỗi dòng, tính `Quantity × UnitPrice`
3. Sau đó **cộng tổng** tất cả kết quả

Các X-function khác: **AVERAGEX**, **COUNTX**, **MINX**, **MAXX** — đều hoạt động tương tự: duyệt từng dòng, tính biểu thức, rồi tổng hợp.

> **⚠️ Lưu ý:** SUMX mạnh nhưng **tốn tài nguyên hơn SUM** vì phải tính từng dòng. Chỉ dùng khi cần tính toán đa cột — nếu chỉ cộng 1 cột thì SUM đã đủ.

CALCULATE, VAR, và các X-functions sẽ được trình bày chi tiết ở các bài nâng cao. Ở đây, chúng ta chỉ cần nắm ý tưởng cơ bản — và biết rằng DAX còn rất nhiều khả năng mạnh mẽ đang chờ phía trước!

## VI. Tổng kết

Trong Lesson 2, chúng ta đã đi qua toàn bộ quy trình chuẩn bị dữ liệu trong Power BI — từ dữ liệu thô đến data model sẵn sàng cho visualization:

| Bước | Công cụ | Việc đã làm |
|:-----|:--------|:------------|
| **1. Clean** | Power Query Editor | Chuẩn hóa text, xóa dòng/cột thừa, sửa data types, data profiling, tránh bẫy lọc nguy hiểm |
| **2. Model** | Star Schema | Tách dữ liệu thành Fact table + Dimension tables, ẩn key columns |
| **3. Relate** | Model View | Tạo relationships (One-to-Many), hiểu Active/Inactive, xử lý M:N |
| **4. Calculate** | DAX | Viết measures: SUM, AVERAGE, COUNT, CALCULATE, VAR, SUMX |

**Checklist kiểm tra Data Model:**

Trước khi bắt tay vào tạo report, hãy kiểm tra:

- [ ] Tất cả các cột đã có **data type đúng**? (đã xóa step Changed Type tự động, đổi type thủ công)
- [ ] Dữ liệu text đã được **chuẩn hóa** (không còn biến thể, khoảng trắng thừa, case nhất quán)?
- [ ] Đã tách thành **Fact + Dimension tables** theo Star Schema?
- [ ] Tất cả relationships đã được tạo và hiển thị đúng trong **Model View**?
- [ ] Cardinality đều là **One-to-Many** (Dim → Fact)?
- [ ] Cross-filter direction đều là **Single** (Dim → Fact)?
- [ ] Các cột key trong Fact table đã được **ẩn** khỏi Report View?
- [ ] Đã tạo ít nhất 1 **measure** (VD: Total Sales) và test thử với filter?

Nếu checklist trên đều "checked", data model đã sẵn sàng. Ở Lesson 3, chúng ta sẽ sử dụng model này để xây dựng **report tương tác** với Slicers, Drill-down, Drill-through — biến dữ liệu khô khan thành insight có giá trị!

## VII. Tài liệu tham khảo

1. Microsoft Learn. "Understand star schema and the importance for Power BI." https://learn.microsoft.com/en-us/power-bi/guidance/star-schema
2. Microsoft Learn. "Query overview in Power BI Desktop." https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-query-overview
3. Microsoft Learn. "Create and manage relationships in Power BI Desktop." https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-create-and-manage-relationships
4. Microsoft Learn. "DAX function reference." https://learn.microsoft.com/en-us/dax/dax-function-reference
5. Ferrari, A., & Russo, M. *The Definitive Guide to DAX.* Microsoft Press.
6. Microsoft. *Collect, Combine, and Transform Data Using Power Query in Excel and Power BI.* Microsoft Press.
7. Deckler, G. *DAX Cookbook.* Packt Publishing.
8. Sewlal, K. *Microsoft Power BI Data Analyst Certification Guide.* Packt Publishing.
