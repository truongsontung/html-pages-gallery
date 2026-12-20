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

Giao diện dạng **danh mục học thuật** (nền giấy sáng, chữ serif), gọn lại còn 2 khối:

1. **Khung preview lớn** — nhúng `<iframe>` trang đang chọn, chiếm gần hết chiều cao màn hình (`calc(100vh - 300px)`). Ở góc phải khung có nút **✕ xoá trang đang xem** (chỉ chủ repo thấy).
2. **Dòng thao tác** ngay dưới khung: **Mở trang riêng ↗** (chữ to), *Tải lại*, và nút trượt `‹ ›`.
3. **Dải tab vuốt lướt ngang** — mỗi trang 1 thẻ `[n]` + tiêu đề + mô tả + ngày; kéo bằng chuột, lướt bằng ngón tay, phím `← →`.

Kèm thanh công cụ: ô tìm kiếm (**bỏ dấu**, gõ `long thanh` hay `Long Thành` đều ra), bộ đếm trang, nút **＋ Thêm trang**, nút **⚙ Token**.

- Dữ liệu lấy từ `fetch('pages.json')`; sau mỗi thao tác thêm/xoá nó gọi thẳng GitHub API để làm mới ngay (không dính cache của GitHub Pages).
- Tự thích ứng **desktop / tablet / mobile**: ô tìm kiếm full hàng, khung preview đổi chiều cao theo `vh`, dải tab lướt được bằng ngón tay.

> 🔒 **`iframe` có `sandbox="allow-scripts allow-forms allow-popups allow-modals allow-pointer-lock"`** (bỏ `allow-same-origin`): trang con thành origin độc lập nên **không đọc được token** trong `localStorage` của trang danh mục. Đã test 5/5 trang vẫn chạy WebGL/DOM bình thường, 0 lỗi mạng, 0 lỗi JS.

Muốn đổi giao diện → sửa `<style>`. Muốn đổi cách hiển thị → sửa hàm `render()`.

---

## 5. Nút Thêm / Xoá trang — chỉ CHỦ repo thấy

Vì GitHub Pages là site **tĩnh** (không có server), nút thêm/xoá gọi thẳng GitHub Contents API từ trình duyệt:

| Thành phần | Người xem là khách | Người xem là chủ repo |
|---|---|---|
| `＋ Thêm trang` | ẩn | hiện |
| `✕` góc khung preview | ẩn | hiện |
| `⚙ Token` | hiện (để đăng nhập) | hiện |

Cách xác định "chủ repo": lưu token vào `localStorage` → gọi `GET /user` → so `login` với owner repo (`truongsontung`). Nếu token fine-grained không gọi được `/user`, thử fallback `GET /repos/{repo}` và đọc `permissions` + `owner.login`. Không khớp → **fail closed**: coi như khách, ẩn hết nút quản trị. (Đây là khoá giao diện; quyền thật do GitHub API quyết định — token sai vẫn bị 404/403.)

**Bật nút quản trị — dùng Fine-grained token (khuyến nghị):**

1. <https://github.com/settings/personal-access-tokens/new> → **Repository access: Only select repositories** → chỉ chọn `html-pages-gallery`.
   *(Không chọn `Public repositories` — loại đó read-only nên không có tùy chọn Read and write.)*
2. Mục **Permissions** có **2 khối**: khối **Repository** và khối **Account**. Bấm `+` ở **khối Repository**
   *(khối Account là Block another user / Copilot / Email addresses… — Contents không nằm ở đó)* → gõ `Contents`.
3. Dòng **Contents** → dropdown `Read-only` → đổi thành **`Read and write`**. Khối Account để trống (`0`).
4. **Generate token** → mở trang danh mục → **⚙ Token** → dán → **Lưu token**.
5. Chân trang hiện `đang xem với tư cách chủ repo @truongsontung`, các nút xuất hiện.

> Token cổ điển cũng dùng được nhưng **`repo` scope quá rộng** (toàn quyền mọi repo private).
> Nếu không tìm thấy khối Repository permissions, dùng classic token chỉ tick **`public_repo`**
> (ghi được vào repo public này, không đụng repo private) — <https://github.com/settings/tokens/new>.

**Cách thêm trang:** `＋ Thêm trang` → chọn file `.html` (tự đọc `<title>` để gợi ý tên file & tiêu đề) → điền mô tả/từ khóa/ngày → *Tải lên*. Trang làm 2 commit: 1 commit file vào `pages/`, 1 commit cập nhật `pages.json`.
**Cách xoá:** `✕` ở góc khung preview → xác nhận → gỡ khỏi `pages.json` trước, rồi xoá file (tránh liên kết treo).

> ⚠️ Không thể ghi đè `index.html` (code chặn tên file này). Token chỉ nằm trong `localStorage` của máy bạn, chỉ gửi tới `api.github.com`, không nằm trong repo hay trang live. Nhược điểm còn lại: ai mở được trình duyệt của bạn vẫn đọc được token qua DevTools → đừng dán token vào máy dùng chung.

---

## 6. Xem thử trên máy

Trình duyệt chặn `fetch()` khi mở file bằng `file://`, nên phải chạy server tĩnh:

```bash
cd html-pages-gallery
python3 -m http.server 8000
# mở http://localhost:8000
```

---

## 7. Sự cố thường gặp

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
