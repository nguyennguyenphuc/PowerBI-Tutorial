# Document Reader Guide — Hướng dẫn đọc file tài liệu

> Hướng dẫn Teacher đọc đa dạng file nguồn: PDF (có hình ảnh), Word (.docx), text.
> Agent đọc file này khi cần xử lý tài liệu đầu vào.

---

## 1. Tổng quan phương pháp đọc

| Loại file | Phương pháp ưu tiên | Phương pháp fallback | Output |
|:----------|:---------------------|:---------------------|:-------|
| **PDF** | ⭐ NotebookLM MCP (upload → AI query) | pymupdf (extract text / render PNG) | AI summary + raw text |
| **Word (.docx)** | Extract text + hình bằng python-docx | — | File text + ảnh |
| **Text / Markdown** | Đọc trực tiếp | — | — |

> **Nguyên tắc chung:** Luôn đọc **toàn bộ** tài liệu. Đọc chọn lọc có thể bỏ sót ngữ cảnh quan trọng.

---

## 2. Đọc PDF qua NotebookLM MCP ⭐ (Ưu tiên)

Phương pháp **chính** khi đọc PDF — dùng MCP server của NotebookLM để upload PDF, sau đó dùng AI của Google phân tích, tóm tắt, trả lời câu hỏi.

### Yêu cầu

- **MCP server `notebooklm-mcp`** phải được cài đặt và kết nối
- Nếu chưa cài, xem [Hướng dẫn setup](#28-setup-notebooklm-mcp) ở cuối section này

### Quy trình đọc PDF qua NotebookLM MCP

**Bước 1:** Tạo notebook mới cho tài liệu cần đọc:

```
Gọi MCP tool: notebook_create
  - title: "{topic} — Reading"
```

**Bước 2:** Upload PDF vào notebook:

```
Gọi MCP tool: source_add
  - notebook_id: <id từ bước 1>
  - source_type: "file"
  - file_path: "/đường/dẫn/tới/file.pdf"
  - wait: true              ← chờ xử lý xong
  - wait_timeout: 120       ← timeout 2 phút
```

> **Lưu ý:** `file_path` phải là **đường dẫn tuyệt đối** tới file PDF trên máy local.

**Bước 3:** Lấy tóm tắt tổng quan:

```
Gọi MCP tool: source_describe
  - notebook_id: <id>
  - source_id: <id từ bước 2>
→ Trả về: AI summary + keywords
```

**Bước 4:** Query nội dung chi tiết — hỏi AI về tài liệu:

```
Gọi MCP tool: notebook_query
  - notebook_id: <id>
  - query: "Liệt kê tất cả concepts chính trong tài liệu này"

Gọi MCP tool: notebook_query
  - notebook_id: <id>
  - query: "Giải thích chi tiết kiến trúc/mô hình được trình bày"

Gọi MCP tool: notebook_query
  - notebook_id: <id>
  - query: "Liệt kê tất cả công thức và phương trình"

Gọi MCP tool: notebook_query
  - notebook_id: <id>
  - query: "Tóm tắt nội dung từng phần/chapter"
```

> **Mẹo:** Hỏi nhiều câu hỏi cụ thể hơn là 1 câu hỏi chung chung. AI trả lời chính xác hơn khi câu hỏi cụ thể.

**Bước 5:** Lấy raw text (nếu cần grep chi tiết):

```
Gọi MCP tool: source_get_content
  - notebook_id: <id>
  - source_id: <id>
→ Trả về: full text content của source
```

**Bước 6:** Ghi chú kiến thức đã đọc:

```markdown
# Ghi chú đọc — {tên tài liệu}

## Tổng quan (từ source_describe)
- Loại: [Tutorial / Paper / Documentation]
- Chủ đề chính: [...]
- Keywords: [...]

## Kiến thức trọng tâm (từ notebook_query)
1. [Concept 1] — [giải thích]
2. [Concept 2] — [giải thích]

## Hình/Sơ đồ/Kiến trúc (từ notebook_query)
- [Mô tả diagram 1] — [mục đích]
- [Mô tả architecture] — [components]

## Công thức
- [Công thức 1] — [ý nghĩa]

## Code mẫu (từ source_get_content + grep)
- [Mô tả code snippet]
```

### 2.8. Setup NotebookLM MCP

Nếu chưa cài đặt NotebookLM MCP, thực hiện các bước sau:

**Bước 1: Cài đặt package**

```bash
# Dùng uv (khuyến nghị)
uv tool install notebooklm-mcp-cli

# Hoặc dùng pip
pip install notebooklm-mcp-cli
```

**Bước 2: Đăng nhập xác thực**

```bash
nlm login
```

Lệnh này sẽ mở Chrome để đăng nhập Google account. Sau khi đăng nhập, cookies sẽ được lưu tự động vào `~/.notebooklm-mcp-cli/profiles/default`.

**Bước 3: Cấu hình MCP server cho AI agent**

Thêm config vào file `~/.gemini/antigravity/mcp_config.json`:

```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "notebooklm-mcp",
      "args": []
    }
  }
}
```

**Bước 4: Kiểm tra**

```bash
nlm notebook list    # Kiểm tra kết nối thành công
```

> **Lưu ý:** NotebookLM MCP dùng internal API của Google — có thể thay đổi bất cứ lúc nào. Cần update package định kỳ: `uv tool upgrade notebooklm-mcp-cli`. Nếu auth hết hạn, chạy lại `nlm login`.

---

## 3. Đọc PDF bằng pymupdf (Fallback)

Dùng khi **NotebookLM MCP không khả dụng** (chưa cài, lỗi auth, API thay đổi).

### 3.1. PDF có hình ảnh

**Bước 1:** Extract text để có bản text tìm kiếm nhanh bằng grep:

```python
import pymupdf

doc = pymupdf.open("input.pdf")
text = ""
for page in doc:
    text += page.get_text()
with open("{topic}_extracted.txt", "w", encoding="utf-8") as f:
    f.write(text)
print(f"Extracted {len(text)} chars from {len(doc)} pages")
```

**Bước 2:** Render **tất cả** các trang ra PNG (dpi=200 cho chất lượng tốt):

```python
import pymupdf, os

doc = pymupdf.open("input.pdf")
os.makedirs("{topic}_pages", exist_ok=True)
for i, page in enumerate(doc):
    pix = page.get_pixmap(dpi=200)
    pix.save(f"{topic}_pages/page_{i+1}.png")
print(f"Rendered {len(doc)} pages to {topic}_pages/")
```

**Bước 3:** Agent gọi tool `view_file` để đọc **hết** từng trang ảnh PNG → nắm toàn bộ nội dung bao gồm sơ đồ, bảng, công thức.

**Bước 4:** Ghi chú visual notes cho hình quan trọng:

```markdown
## Visual Notes — {topic}

### Trang 1
- Hình 1: [mô tả sơ đồ/hình]
- Nội dung chính: [...]

### Trang 5
- Hình 2: Sơ đồ kiến trúc [X]
  - Input: [...]
  - Process: [...]
  - Output: [...]
```

### 3.2. Tối ưu: Chỉ render trang có hình

Nếu PDF quá dài, có thể chỉ render các trang chứa hình:

```python
import pymupdf, os

doc = pymupdf.open("input.pdf")

# A: Extract toàn bộ text
text = ""
for page in doc:
    text += page.get_text()
with open("{topic}_extracted.txt", "w", encoding="utf-8") as f:
    f.write(text)

# B: Render chỉ các trang có hình
os.makedirs("{topic}_pages", exist_ok=True)
rendered = 0
for i, page in enumerate(doc):
    blocks = page.get_text("dict")["blocks"]
    has_image = any(b["type"] == 1 for b in blocks)
    if has_image:
        pix = page.get_pixmap(dpi=200)
        pix.save(f"{topic}_pages/page_{i+1}.png")
        rendered += 1
print(f"Rendered {rendered}/{len(doc)} pages (only pages with images)")
```

> **Lưu ý:** Phương pháp này nhanh hơn nhưng có thể bỏ sót các sơ đồ được vẽ bằng vector (ví dụ TikZ trong LaTeX). Nếu nghi ngờ, render **tất cả** trang.

### 3.3. PDF toàn text

Dùng khi PDF chủ yếu là văn bản, ít/không có hình ảnh quan trọng.

```python
import pymupdf

doc = pymupdf.open("input.pdf")
text = ""
for page in doc:
    text += page.get_text()
with open("{topic}_extracted.txt", "w", encoding="utf-8") as f:
    f.write(text)
print(f"Extracted {len(text)} chars from {len(doc)} pages")
```

**Đầu ra:** `{topic}_extracted.txt`

---

## 4. Đọc Word (.docx)

### Extract text + hình ảnh

```python
import os

# Cài đặt nếu chưa có
try:
    from docx import Document
except ImportError:
    import subprocess
    subprocess.check_call(['pip3', 'install', 'python-docx', '-q'])
    from docx import Document

from docx.opc.constants import RELATIONSHIP_TYPE as RT

doc = Document("input.docx")

# --- Extract text ---
text = ""
for para in doc.paragraphs:
    text += para.text + "\n"

# Extract text từ tables
for table in doc.tables:
    for row in table.rows:
        row_text = " | ".join(cell.text.strip() for cell in row.cells)
        text += row_text + "\n"
    text += "\n"

with open("{topic}_extracted.txt", "w", encoding="utf-8") as f:
    f.write(text)

# --- Extract hình ảnh ---
os.makedirs("{topic}_images", exist_ok=True)
img_count = 0
for rel in doc.part.rels.values():
    if "image" in rel.reltype:
        img_data = rel.target_part.blob
        ext = rel.target_part.content_type.split("/")[-1]
        if ext == "jpeg":
            ext = "jpg"
        img_path = f"{topic}_images/image_{img_count + 1}.{ext}"
        with open(img_path, "wb") as f:
            f.write(img_data)
        img_count += 1

print(f"Extracted {len(text)} chars text + {img_count} images")
```

**Đầu ra:**
- `{topic}_extracted.txt` — text content
- `{topic}_images/` — extracted images

### Extract structured content (advanced)

Nếu cần giữ cấu trúc (heading, bold, italic):

```python
from docx import Document

doc = Document("input.docx")

structured = ""
for para in doc.paragraphs:
    # Detect headings
    if para.style.name.startswith("Heading"):
        level = para.style.name.replace("Heading ", "")
        structured += f"\n{'#' * int(level)} {para.text}\n\n"
    else:
        # Detect bold/italic runs
        line = ""
        for run in para.runs:
            text = run.text
            if run.bold:
                text = f"**{text}**"
            if run.italic:
                text = f"*{text}*"
            line += text
        structured += line + "\n"

with open("{topic}_structured.md", "w", encoding="utf-8") as f:
    f.write(structured)
```

---

## 5. Chiến lược đọc

### Chọn phương pháp đọc PDF

```
PDF cần đọc
    │
    ├── NotebookLM MCP khả dụng?
    │       │
    │       ├── CÓ → Dùng NotebookLM MCP (Section 2)
    │       │         1. Tạo notebook
    │       │         2. Upload PDF
    │       │         3. Query AI
    │       │         4. Lấy raw text nếu cần
    │       │
    │       └── KHÔNG → Dùng pymupdf fallback (Section 3)
    │                   1. Extract text
    │                   2. Render PNG (nếu có hình)
    │                   3. Đọc từng trang
    │
    └── Output: Kiến thức đầy đủ
```

### Đọc toàn bộ, không đọc chọn lọc

| ❌ Đọc chọn lọc | ✅ Đọc toàn bộ |
|:-----------------|:---------------|
| Chỉ đọc phần liên quan → bỏ sót bối cảnh | Đọc hết → nắm toàn cảnh |
| Grep keyword → miss context | Query AI / Render + đọc từng trang → thấy hình |
| Assume biết nội dung → hiểu sai | Đọc kỹ → hiểu đúng |

### Ghi chú khi đọc

Format ghi chú cho mỗi tài liệu:

```markdown
# Ghi chú đọc — {tên tài liệu}

## Tổng quan
- Loại: [Tutorial / Paper / Documentation]
- Số trang: [X]
- Chủ đề chính: [...]

## Kiến thức trọng tâm
1. [Concept 1] — trang [X]
2. [Concept 2] — trang [Y]

## Hình/Sơ đồ quan trọng
- Hình [X] (trang [N]): [mô tả] — dùng để [mục đích]
- Sơ đồ [Y] (trang [M]): [mô tả kiến trúc]

## Code mẫu
- Trang [X]: [mô tả code]

## Ghi chú thêm
- [...]
```

---

## 6. Xử lý lỗi thường gặp

| Lỗi | Nguyên nhân | Cách xử lý |
|:----|:------------|:-----------|
| MCP `notebooklm-mcp` không tìm thấy | Chưa cài / chưa config | Xem [Setup](#28-setup-notebooklm-mcp) |
| MCP auth hết hạn | Cookie/token expired | Chạy `nlm login` lại |
| `source_add` timeout | PDF quá lớn / mạng chậm | Tăng `wait_timeout` hoặc dùng pymupdf fallback |
| `pymupdf` chưa cài | Chưa install | `pip3 install pymupdf` |
| `python-docx` chưa cài | Chưa install | `pip3 install python-docx` |
| PDF encrypted | File bị khóa | Yêu cầu user cung cấp password hoặc file không mã hóa |
| Text extract bị lỗi font | PDF dùng font đặc biệt | Render → PNG → đọc bằng view_file |
| Word file bị corrupt | File hỏng | Thử mở bằng LibreOffice → save lại |
| Hình trong Word bị embedded | Embedded OLE | Dùng `doc.part.rels` để extract |

## 7. Bảng so sánh phương pháp

| Phương pháp | Text | Hình | AI Query | Tốc độ | Khi nào dùng |
|:------------|:----:|:----:|:--------:|:------:|:-------------|
| **NotebookLM MCP** ⭐ | ✅ | ✅ | ✅ | Trung bình | PDF (ưu tiên) |
| PDF Extract text | ✅ | ❌ | ❌ | Nhanh | Fallback — PDF toàn chữ |
| PDF Render PNG | ✅ | ✅ | ❌ | Trung bình | Fallback — PDF có hình |
| PDF Kết hợp | ✅ | ✅ | ❌ | Trung bình | Fallback — tài liệu dài |
| Word Extract | ✅ | ✅ | ❌ | Nhanh | File .docx |
| Word Structured | ✅ | ✅ | ❌ | Nhanh | Cần giữ format |
