# AIRDE Institute Website - Multilingual GitHub Pages Guide

Website đã hỗ trợ 4 ngôn ngữ:

- Tiếng Việt: `vi`
- English: `en`
- 中文: `zh`
- 한국어: `ko`

## 1. Cách upload lên GitHub Pages

1. Giải nén file ZIP.
2. Mở thư mục `airde_website`.
3. Upload toàn bộ file bên trong thư mục này lên repository GitHub:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `.nojekyll`
   - `assets/`
   - `DEPLOY_GUIDE.md`
   - `README.txt`
4. Bảo đảm file `index.html` nằm ngay ngoài cùng của repository.

Cấu trúc đúng:

```text
airde-website/
├── index.html
├── styles.css
├── script.js
├── .nojekyll
├── assets/
│   ├── logo-horizontal.png
│   ├── logo-icon.png
│   ├── logo-seal-blue.png
│   ├── logo-seal-color.png
│   └── brand-system.png
```

Cấu trúc sai:

```text
airde-website/
└── airde_website/
    ├── index.html
```

## 2. Bật GitHub Pages

Vào repository:

```text
Settings → Pages
```

Chọn:

```text
Source: Deploy from a branch
Branch: main
Folder: /root
```

Bấm `Save`.

Sau 2–10 phút, GitHub sẽ hiện dòng:

```text
Your site is live at https://...
```

## 3. Sửa nội dung đa ngôn ngữ

Mở file `script.js`.

Tất cả nội dung 4 ngôn ngữ nằm trong biến:

```js
const translations = {
  vi: { ... },
  en: { ... },
  zh: { ... },
  ko: { ... }
};
```

Muốn sửa câu nào thì sửa đúng key tương ứng.

Ví dụ sửa tiêu đề tiếng Việt:

```js
"hero.title":"Viện Trí tuệ Nhân tạo, Robotics và Giáo dục Số"
```

Sửa tiếng Anh:

```js
"hero.title":"Institute of Artificial Intelligence, Robotics and Digital Education"
```

## 4. Khắc phục lỗi font tiếng Việt, Trung, Hàn

Trong `index.html` đã có:

```html
<meta charset="UTF-8" />
```

Trong `styles.css` đã dùng font:

```css
font-family: "Noto Sans", "Noto Sans SC", "Noto Sans KR", Arial, sans-serif;
```

Các font này hỗ trợ tiếng Việt, tiếng Trung và tiếng Hàn.

Nếu mạng chặn Google Fonts, trình duyệt vẫn dùng font hệ thống thay thế.

## 5. Khắc phục lỗi hình ảnh khi deploy

Đã dùng đường dẫn tương đối:

```html
assets/logo-horizontal.png
assets/logo-icon.png
assets/brand-system.png
```

Không dùng đường dẫn dạng `/assets/...` để tránh lỗi khi chạy bằng GitHub Pages.

Lưu ý GitHub phân biệt chữ hoa/chữ thường. Tên file trong code phải giống 100% tên file trong thư mục `assets`.

## 6. Thêm hoặc thay logo/hình ảnh

Đưa ảnh mới vào thư mục `assets`, ví dụ:

```text
assets/banner-open-day.jpg
```

Sau đó gọi trong HTML:

```html
<img src="assets/banner-open-day.jpg" alt="AIRDE Open Day" />
```

Tên file nên dùng chữ thường, không dấu, không khoảng trắng.

Ví dụ nên dùng:

```text
logo-horizontal.png
banner-open-day.jpg
robotics-class.jpg
```

Không nên dùng:

```text
NHẬN DIỆN 1.PNG
Ảnh khai trương.jpg
```

## 7. Sửa thông tin liên hệ

Mở `index.html`, tìm:

```html
info@airde.edu.vn
www.airde.edu.vn
```

và thay bằng thông tin thật.

## 8. Lưu ý sau khi sửa trên GitHub

Sau mỗi lần sửa file, bấm:

```text
Commit changes
```

Website sẽ tự cập nhật sau khoảng 1–5 phút.
