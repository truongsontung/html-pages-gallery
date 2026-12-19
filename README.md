# html-pages-gallery

Kho lưu trữ các trang HTML **độ.c lập**. Trang `index.html` tự đọc `pages.json` và sinh liên kết — không cần sửa tay danh sách.

## Cấu trúc

```
html-pages-gallery/
├── index.html        # danh mục, tự sinh liên kết từ pages.json
├── pages.json        # NƠI BẠN THÊM/SỬA CÁC PAGE
└── pages/
    ├── toan-9-do-thi-parabol.html
    ├── v8-engine.html
    └── dong-hoc-chiec-la.html
```

## Thêm 1 page mới

1. Tạo file HTML độc lập trong `pages/`, ví dụ `pages/bai-1-vat-ly.html`.
2. Mở `pages.json`, thêm 1 dòng vào mảng `pages`:

```json
{
  "title": "Bài 1 - Vật lý",
  "file": "pages/bai-1-vat-ly.html",
  "description": "Mô tả ngắn.",
  "tags": ["vật lý"],
  "date": "2026-01-20"
}
```

3. Commit + push. `index.html` tự hiển thị thẻ mới, có ô tìm kiếm theo tên/mô tả/tag.

> Chỉ có `title` là bắt buộc. Các trường còn lại có thể bỏ trống.

## Xem local

Trình duyệt chặn `fetch()` khi mở bằng `file://`, nên cần server tĩnh:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

Hoặc dùng GitHub Pages (repo đã bật): `https://truongsontung.github.io/html-pages-gallery/`

## Quy ước

- Mỗi file trong `pages/` là trang độc lập, tự chứa CSS/JS của nó, không phụ thuộc trang khác.
- Trong trang con, đặt link quay lại `<a href="../index.html">`.
- Tên file nên viết thường, không dấu, nối bằng `-`.
