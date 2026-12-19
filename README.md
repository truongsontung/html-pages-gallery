# html-pages-gallery

Kho lưu trữ các trang HTML **độc lập**. Trang `index.html` tự đọc `pages.json` rồi sinh liên kết — bạn chỉ việc up file HTML và thêm 1 dòng JSON, không cần sửa `index.html`.

**Xem trang:** <https://truongsontung.github.io/html-pages-gallery/>

---

## 1. Cấu trúc

```
html-pages-gallery/
├── index.html          # trang danh mục (KHÔNG cần sửa khi thêm page)
├── pages.json          # danh sách page — ĐÂY LÀ FILE BẠN HAY SỬA NHẤT
├── README.md
├── .github/workflows/
│   └── pages.yml       # tự deploy lên GitHub Pages khi push
└── pages/              # nơi bạn up các file HTML của mình
```

---

## 2. `pages.json` — cấu trúc

```json
{
  "site": {
    "title": "HTML Pages Gallery",
    "description": "Mô tả ngắn hiển thị dưới tiêu đề.",
    "author": "truongsontung"
  },
  "pages": [
    {
      "title": "Toán 9 - Đồ thị parabol",
      "file": "pages/toan-9-do-thi-parabol.html",
      "description": "Mô tả ngắn, hiển thị trên thẻ.",
      "tags": ["toán", "lớp 9"],
      "date": "2026-01-05"
    }
  ]
}
```

### Bảng trường

| Trường | Bắt buộc | Ghi chú |
|---|---|---|
| `site.title` | ❌ | Tiêu đề trang danh mục + tiêu đề tab trình duyệt |
| `site.description` | ❌ | Dòng mô tả dưới tiêu đề |
| `pages[].title` | ✅ | Tên hiển thị trên thẻ |
| `pages[].file` | ✅ | Đường dẫn **tương đối** so với `index.html`, luôn bắt đầu bằng `pages/` |
| `pages[].description` | ❌ | Mô tả ngắn |
| `pages[].tags` | ❌ | Mảng chuỗi, hiển thị thành các nhãn |
| `pages[].date` | ❌ | Dạng `YYYY-MM-DD`, hiển thị bên phải thẻ |

> ⚠️ JSON **không cho phép** dấu phẩy thừa ở cuối, nháy kép `"..."` (không dùng nháy đơn), và mọi key phải trong dấu nháy kép.

---

## 3. Thêm 1 page mới — từng bước

### Bước 1: up file HTML vào `pages/`

Cách A — qua giao diện web (không cần máy tính):

1. Mở repo → thư mục `pages/` → **Add file → Upload files**.
2. Chọn file HTML của bạn → **Commit changes**.

Cách B — qua git:

```bash
git clone https://github.com/truongsontung/html-pages-gallery.git
cd html-pages-gallery
cp /đường/dẫn/doi.html pages/doi.html   # đặt file vào pages/
```

### Bước 2: thêm 1 đối tượng vào mảng `pages` trong `pages.json`

```json
"pages": [
  {
    "title": "Đồ thị parabol",
    "file": "pages/parabol.html",
    "description": "Bài giảng đồ thị hàm số bậc hai.",
    "tags": ["toán"],
    "date": "2026-01-20"
  },
  {
    "title": "Trang thứ hai của bạn",
    "file": "pages/trang-thu-hai.html"
  }
]
```

- Đuôi `}` của mục trước ends bằng `,` khi còn mục sau; mục **cuối cùng** không có dấu phẩy.
- Chỉ `title` và `file` là tối thiểu, phần còn lại bỏ được.

### Bước 3: push

```bash
git add pages.json pages/doi.html
git commit -m "Thêm page doi.html"
git push
```

Khoảng 30–60 giây sau, GitHub Actions tự build và trang mới hiện ở `pages.json` trên GitHub Pages.
*(Chỉ thêm file HTML mà quên bước 2 thì trang sẽ không hiện trong danh mục — index không quét thư mục, nó chỉ đọc `pages.json`.)*

---

## 4. `index.html` hoạt động thế nào?

1. Khi mở trang, JS chạy `fetch('pages.json')` để tải dữ liệu.
2. Với mỗi phần tử trong mảng `pages`, nó sinh ra 1 thẻ `<a class="card" href="{file}">` gồm: tiêu đề, mô tả, tag, ngày.
3. Ô tìm kiếm lọc theo tiêu đề / mô tả / tag / đường dẫn theo thời gian thực.
4. Trang con được mở như 1 trang độc lập; link `../index.html` ở đầu trang quay lại danh mục.

Muốn đổi giao diện (màu, bố cục, thêm cột) → sửa `<style>` hoặc hàm `render()` trong `index.html`.
Muốn đổi cách hiển thị (thêm tác giả, sắp xếp theo ngày…) → sửa hàm `render()`.

---

## 5. Xem thử trên máy

Trình duyệt chặn `fetch()` khi mở file bằng `file://`, nên phải chạy server tĩnh:

```bash
cd html-pages-gallery
python3 -m http.server 8000
# mở http://localhost:8000
```

---

## 6. Sự cố thường gặp

| Triệu chứng | Nguyên nhân & cách sửa |
|---|---|
| Danh mục trống, có dòng báo lỗi màu đỏ | `pages.json` sai cú pháp JSON → kiểm tra lại dấu phẩy / nháy kép |
| Page up rồi nhưng không hiện | Chưa thêm entry vào `pages` của `pages.json`, hoặc `file` sai tên file/thư mục |
| Trang danh mục không tải khi mở bằng `file://` | Phải chạy server tĩnh (mục 5) |
| Open `pages/x.html` lỗi `../index.html` | Đặt file trong `pages/`, không đặt ở gốc repo |

---

## Quy ước

- Mỗi file trong `pages/` là trang độc lập, tự chứa CSS/JS, không phụ thuộc trang khác.
- Trang con luôn có link quay lại: `<a href="../index.html">← Quay lại danh sách</a>`.
- Tên file viết thường, không dấu, nối bằng `-`.
